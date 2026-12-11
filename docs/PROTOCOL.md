# Operational protocol of the implementation

Status: proof-of-concept code; results from real models not yet verified.

## Implemented choices

The task is solved in one of two ways, fixed by the `solver` key in the manifest.

With `solver = oneshot`, the model sees `repo`, `problem_statement`, and the contents, at the
base commit, of the files that the reference fix changes (the "oracle" setting), and
answers in a single call. With `solver = agent` (the default), the model sees only the
`problem_statement` and works inside the task's container (see "The `agent` solver").
In neither case does it receive the full task, hints, the reference patch, the test patch,
or test names.
The retriever receives the same view as the model (in `agent`, `repo` and `problem_statement`). The extractor receives feedback only from `warmup`
and `adapt`. The family is experimental metadata and is not given to the model.

The SWE-bench harness runs unmodified, from the pinned commit, and is the only thing that
decides whether the patch resolves the task; this code does not evaluate patches. The harness does not receive the
experimental memory. Each task's target is identified by the hash of the ID and of the
`FAIL_TO_PASS`/`PASS_TO_PASS` lists, and the evaluated task is the one frozen in the manifest. The tests
are applied by the harness inside the container, after the patch. In `oneshot`, no
agent navigates the repository or the container: the model produces the edits in a single call.

Packages have an episode, a rule, scope, exceptions, and GQM. In the current code, episode and
rule are in the same record, with provenance; the separation is logical. Lexical
retrieval is not a trained applicability classifier. The LLM receives scope/exceptions
and must judge whether they are relevant. Automatic reconciliation or conflict
invalidation policies are not implemented; the person can correct/reject new packages.

Blocks are explicit in the CSV. The incremental conditions consolidate after each block,
not after each example. This avoids divergence in the curation flow when resuming. The
seed is approved once and used as the initial memory for `static`, `automatic`,
and `curated`. `none` does not use this seed. Each condition has its own state and snapshots.

The program measures memory size in characters and records the tokens reported by the
provider in review/extraction calls. It does not use "characters" as a synonym for "tokens".
The client cannot certify the weights or the exact version of the service/model; pin
versions when available and check the returned model in the pilot's metadata.

Model and extractor calls use a fixed temperature and seed
(`review_temperature = 0` and `review_seed = 0` by default), sent with every call and
recorded in each `*.usage.json` along with the `finish_reason`. This is reproducibility
of the sampling settings, not a model certified as deterministic. For
local models, the manifest records the Ollama version and the model digest
(`runtime.ollama`), and execution is refused if the digest changes after `prepare`.

With local models, the model is unloaded before each call
(`review_unload_model = true` by default), so that each prompt is computed from
a freshly loaded model. The reason is the behavior measured below.

Verified on 2026-11-13 (Ollama 0.40.16, llamacpp runner, CPU, `qwen2.5-coder:7b`
Q4_K_M; runs `pinned-check-a` and `pinned-check-b`, prepared with the same configuration
from `manifests/swebench_smoke.csv`, before unloading existed): with
temperature 0 and seed 0, the response to the same prompt depends on what the server
processed before.

| Prompt | Server state | Response |
|---|---|---|
| Resolution, 969 tokens | first call after loading the model | one response, 5 of 5 calls |
| Resolution, 969 tokens | prompt already sent since the model was loaded | another response, 7 of 7 calls |
| Extractor, 765 tokens | first call after loading the model | one response, 2 of 2 |
| Extractor, 765 tokens | second call after loading, following the resolution prompt | another response, 2 of 2 |
| Extractor, 765 tokens | prompt already sent since the model was loaded | a third response, 1 of 1 |

Each state repeated itself, but the states differ from one another, which is consistent with
Ollama's prompt cache reuse. The two resolution responses match in the first 102
characters and diverge at a single token. Without unloading, two runs only match
if the server starts from the same state and receives the same sequence of calls, and two
conditions that send the same prompt for a case may receive different responses.

Ollama has no option to turn off this reuse. It runs llama.cpp's `llama-server`
with one slot; the variables `LLAMA_ARG_CACHE_RAM=0` and `LLAMA_ARG_CACHE_PROMPT=0`
in the server's environment turn off the RAM cache of previous prompts, but the slot still
reuses the prefix shared with the previous call (968 and 3 tokens in the log), and a reuse
of 3 tokens already changed the resolution response.

With `review_unload_model = true`, in the same environment:

- The sequence resolution, resolution, extractor, resolution, extractor, resolution always gave
  the same response per prompt (resolution 4 of 4, extractor 2 of 2).
- Runs `pinned-check-c` and `pinned-check-d`, prepared with the same configuration,
  have `review.raw.txt` and `package.raw.txt` with the same SHA-256.

The cost is one model load per call, and no call benefits from the previous one's
prefix. The test used prompts of up to 969 tokens and the 7B model. It does not cover long
prompts, the 14B model, GPU, a different number of threads, other Ollama versions, or
hosted providers, where nothing is unloaded.

### Several cases at the same time (`run --workers`)

`run --workers N` keeps up to N cases of a step in progress. It is not a configuration
key and does not go into the manifest; each execution records the value in `audit.jsonl`
(`run_started`). The cases of a step receive the same memory and none reads another's
result, so what is sent in each call does not change. Cases advance in groups of
N, in manifest order, and the group takes one step at a time (attempts, evaluations,
extractions).

With a local model, the simultaneous calls go to a single Ollama server started with
`OLLAMA_NUM_PARALLEL` equal to or greater than N. The rule "each call starts from a freshly
loaded model" becomes: the model is unloaded once per group and per step, and the
group's calls start together, each in an empty slot. In `agent`,
unloading happens once per group of attempts, before the first step of all of them.

**With more than one worker and a local model, the response to a prompt is no longer
reproducible.** In the measurement below, a prompt that always gave the same response on its own gave
three different responses when another call was being computed at the same time on the same
server. Empty slots at the start are not enough: the response depends on what the server computes
alongside it. Consequences: a condition run with `--workers` greater than 1 is not comparable
case by case with another execution of the same prompt, and the disagreement between checkpoints of
`none` comes to include this variation. Each local-model `*.usage.json` records
`parallel_cases` (cases in progress alongside the call; 1 = alone).

Verified on 2026-11-16 (Linux, Ollama 0.40.16, llamacpp runner, CPU,
`qwen2.5-coder:7b` Q4_K_M, a dedicated server on another port, 4,096-token window,
temperature 0 and seed 0):

- With `OLLAMA_NUM_PARALLEL=2`, Ollama starts `llama-server` with `-c 8192 -np 2`: two
  slots of 4,096 tokens. Context memory is the window times the number of slots.
  `/api/ps` reports the window and not the number of slots.
- An unload requested during a call does not interrupt it: the model is only
  unloaded when the call ends. That is why there is no unloading before each call
  with more than one worker.
- A call sent after another had finished, without unloading, received the
  already used slot (chosen by the shared prefix, 15 of 37 tokens), even though the other slot was
  empty. Two calls sent together to a freshly loaded model each received
  an empty slot (server log, 3 of 3 pairs).
- Responses that matched: two prompts of 36 and 37 tokens (48 output tokens) gave,
  when sent together, the same response as alone, in 3 of 3 pairs. Through the
  experiment's code (`call_model` with the resolution prompt, 223 and 207 prompt tokens, 70 and
  62 output tokens), two calls in a group gave the same SHA-256 as one at a time, in
  2 of 2 groups.
- Responses that did not match: two prompts in the `agent` format (free text, 97 and 86
  tokens, up to 60 output tokens), called A and B. Alone, A gave the same response in 4 of 4
  calls and B in 2 of 2. Sent together to a freshly loaded model, in 4 groups, B
  always gave its solo response and A gave three different responses (its solo one in 1
  of the 4). A sent twice in the same group, in 2 groups, gave different responses between
  the two copies in both groups (4 calls, 4 different responses, one of them A's
  solo response). In three-step conversations, A's conversation diverged from the solo execution in
  3 of 3 groups, already at the first step, and B's in 1 of 3, at the third step.
- Two separate servers, each with one slot (an alternative design considered for
  parallel workers): A on one server while B or
  another copy of A ran on the other gave A's solo response in 6 of 6 groups. Each
  call took 32 to 39 s, versus 17.5 s alone: on this machine two servers
  preserved the response and did not reduce the time.
- Time with two slots: the two calls of 223 and 207 tokens took 44 s one at a time
  (two model loads) and 30 to 32 s together (one load). Each call, alone, took 19
  to 21 s; together, 29 to 32 s. The three-step conversations took 72 s one at a time and 50
  to 57 s together. According to the server log, prompt processing did not get faster
  overall (33 to 35 tokens per second alone, 15 to 17 in each of the two slots);
  generation did (7.3 tokens per second alone, 5.6 to 5.7 in each slot). The gain comes from
  generation and from one model load per group instead of one per call, and should be
  smaller for long prompts, which were not measured.
- Server check: `run` sends N short calls together to a freshly
  loaded model and compares the periods during which the server computed each one (call end
  minus `prompt_eval_duration + eval_duration`). With enough slots the
  periods overlapped; with fewer slots, at least one started when another ended. The
  server with 1 slot was refused for 2 and 3 workers, and the one with 2 slots was accepted for 2
  and refused for 3.

This covers prompts of up to 306 tokens, outputs of up to 120 tokens, two slots, and a window
of 4,096 tokens. It does not cover long prompts, the 32,768-token window with two slots
(memory), more than two slots, the 14B model, GPU, or other Ollama versions. The
cause of the variation was not investigated; the server log shows both slots computed
in the same process. No real `agent` attempt (with a container) was run
with more than one worker. Per-call times measured with more than one worker are not
comparable with those measured with one.

### The `agent` solver

The loop is mini-SWE-agent 2.4.6's `DefaultAgent` (the version is recorded in
`runtime.mini_swe_agent` in the manifest and `run` refuses any other). The four prompt texts
(system, task, observation, and format error) are those of that package's
`swebench_backticks.yaml` configuration, unchanged, with two declared exceptions: a
block for the retrieved experiences, inserted between the issue and the instructions, and truncation
of command output at `agent_observation_max_chars` (4,000 instead of 10,000). Without
experiences, the first prompt is the original text. The hash of these texts is in the
manifest and is checked on every execution.

- **What the model sees.** The issue text and, in the memory conditions, the experiences
  retrieved once, before the first step. The repository name is not given in the
  prompt (the original prompt does not include it); the repository is in `/testbed`.
- **How it acts.** Each response has exactly one ```` ```mswea_bash_command ```` block.
  The command runs in a new login shell, with standard input closed and
  `agent_command_timeout_seconds` applied by `timeout` inside the container.
- **Container.** One per attempt, from the image the harness evaluates the task in, with
  `--network none` and no host folder. The model cannot download the published fix.
  The tests that evaluate the fix are not in the container: the model can run code,
  but cannot check its fix against them.
- **What is evaluated.** `git diff` against the commit at which the attempt started, however
  the loop ended: submission, step limit, exhausted context window, or
  three consecutive responses out of format. The text the model prints when submitting is not
  evaluated. The rule is the same in all four conditions.
- **Context window.** Old messages are never shortened. Before each call
  after the first, the attempt ends (`ContextExhausted`) if the last call's
  `prompt_tokens + completion_tokens`, plus the new characters
  divided by 3, plus `max_output_tokens`, exceeds `review_num_ctx`. The experiences
  take up part of the window; if the memory conditions exhaust the window more often than
  `none`, that is a result to report.
- **Repetition.** At temperature 0, a model that repeats the same command tends to repeat it
  up to the step limit (measured with `qwen2.5-coder:7b` in the warm-up of `swebench-01`:
  10 of the 12 attempts looped on the same command or a cycle of 2 to 4 commands until step
  30). The attempt ends (`RepeatedCommands`) when the last commands form a block
  of 1 to 5 commands, compared with leading and trailing whitespace stripped, repeated `agent_repeat_limit`
  times in a row (default 3; 0 turns it off). The response that would complete the repetition stays in the
  trajectory, marked `not_executed`, and its command is not executed. The evaluated patch is the
  `git diff` at that moment, as with the other exits. The rule compares only the commands, not
  their outputs: a command repeated after another one that changed the repository also counts.
  Runs prepared before this rule do not use it (the different code prevents resuming them).

- **Unloading.** The local model is unloaded once per attempt, before the
  first step, and not before each call. The following steps reuse the conversation prefix
  on the server; each call sends a `keep_alive` longer than a command's
  time limit, so Ollama does not unload the model between two steps. Without this reuse each
  step would reread the whole conversation. Within an attempt, the server state before
  each step is fixed by the attempt's own previous steps; the extractor call,
  after it, still unloads the model.
- **Image.** Each attempt records how many of the image's commits are dated after the task's
  base commit and how many Git remotes it has (`agent.image` in `review.json`).
  In the `sympy__sympy-20590` image there are 58 commits outside `HEAD`'s history (tags of
  old versions), none after the base commit, and no remotes.

Verified on 2026-11-16 (Linux, Ollama 0.40.16, CPU, `qwen2.5-coder:7b` Q4_K_M, runs
`agent-smoke-a` and `agent-smoke-b`, prepared with the same configuration from
`manifests/swebench_smoke.csv`, warm-up only, case `sympy__sympy-20590`):

- The two trajectories are identical: 14 messages, 6 model responses, the same
  prompt tokens at each step (1,530, 2,622, 2,809, 2,909, 3,018, 3,101), and
  `package.raw.txt` with the same SHA-256. Ollama reports the whole prompt at each step,
  not just the new part, so the context window rule uses the right count.
- All 6 responses had exactly one command block. The model submitted without editing any
  file: empty diff, `no_patch_proposed`, harness not called.
- The prefix reuse shows in the timings: the steps took 59, 46, 16, 12, 13, and 9 s. On this
  machine the model reads about 22 prompt tokens per second; rereading the 2,809 tokens of
  step 3 would take about 2 minutes, and it took 16 s. The Ollama log was not
  inspected (the server was running in a user terminal).
- Without a model: this task's reference patch, applied in the container and read back
  with the attempt's `git diff`, was evaluated by the harness as `resolved` (1 of 1
  `FAIL_TO_PASS`, 21 of 21 `PASS_TO_PASS`). The container's diff is a patch the harness accepts.

This covers one case, 6 steps, and short outputs. It does not cover long attempts, commands that
print durations or memory addresses, the 14B model, GPU, or hosted providers.

## Population: SWE-bench Lite

The study uses `SWE-bench/SWE-bench_Lite`, split `test`: 300 tasks from 12 Python
repositories. Since 2026-11-12, 18 of them are excluded because the prompt does not fit in the
local model's 32,768-token window (`tools/context_fit.py`,
`manifests/swebench_catalog.excluded.json`); 282 remain. The tasks come from the
`swe-bench-tasks` repository at commit `3d07b464b7b311a0cbfb5ed5b2d8a3b96f84a33d` and are evaluated
by the SWE-bench fork's harness at commit `02e7a74ffd0b707aab73d203fe87bdc7c76afc8e`
(`expected_swebench_tasks_commit` and `expected_swebench_commit`). The frozen export
is in `cache/swebench/` and each selected task has its hash in the manifest.

Each task has one target: positive only when the harness reports `resolved`, that is,
when all `FAIL_TO_PASS` and `PASS_TO_PASS` tests pass with the model's patch.

Consequences:

- In `oneshot`, the "oracle" files tell the model where the defect is; the task becomes
  easier than the original and the rates are not comparable to the SWE-bench leaderboard.
  In `agent` the model has to find the file, as in the original task; the rates
  are still not reproductions of the leaderboard (different model, step limit, and dataset).
- The exclusion of the 18 tasks comes from the `oneshot` prompt. `agent` receives no files and
  they would fit, but the catalog is kept at the same 282 cases so that the two solvers
  can be compared case by case.
- With 12 repositories, `source_split_policy = project` greatly restricts the splits;
  declare the chosen policy and its effect on the transfer claim.
- That the reference patch resolves each task in the local environment still needs to be
  reproduced in the pilot.
- With a fixed temperature and seed, each case is a single sample: the run does not measure
  sampling variance, and a task may fail even with a relevant experience.
  Repeatability of the response for the same prompt depends on unloading the model before
  each call and was verified only in the environment described in "Implemented choices". A malformed model response counts as an unresolved
  task (`invalid_model_output`) and is reported separately.

c-CRAB, used in the previous design (diff review evaluated by a grading agent),
was taken out of scope and its code was removed; its A/B/C families do not apply to SWE-bench.
Task families must be defined and recorded before looking at the results.

## Hypotheses and limits

The comparisons investigate acquisition, transfer, and retention of the memory system,
with the same model and the same access to the code ("oracle" context or container, depending on the `solver`). No advantage of the EF is assumed. Regressions may be
interference, inadequate retrieval, an out-of-scope rule, or an edit that cannot be located, and not
automatically forgetting in the parameters.

In `agent`, command output goes into the next prompt and is not identical across
executions: test durations, object addresses, temporary paths, and dates change.
One different character changes the prompt and can change the rest of the attempt. A difference
between `none` and a memory condition on a case therefore cannot be attributed solely
to the experiences. A concrete case appeared in the first trial: `ls -la` in `/testbed`
printed, on the `..` line, the time at which the container was created. The container's root
folder now gets `/testbed`'s date, and after that two executions of the same case matched
(measurement above, one case). The size of this variation in the study is measured by the `none` condition,
which evaluates the same cases with the same input at every checkpoint: the disagreement
between its checkpoints is this variation.

A new family should not be chosen after looking at the results. The
`family_matrix.json` matrix provides the data needed to study performance before/after
and after other families. The initial/final gain summary does not replace this analysis.

The protocol requires a separate warm-up set. The previous proposal considered
warm-up optional; in this implementation that choice was closed to avoid calling
an empty memory a static baseline. The sizes of the sets remain a decision
for the researcher, conditioned on cost, variability, and the question.

The final test must be analyzed only after adaptation and curation are finished
for all conditions. The `report` command enforces this logical lock; the file
system does not prevent the operator from opening results early. Record and declare
any protocol deviations, without deleting data.

## Evaluations that are still human

The main metric is the harness verdict. Evaluating the quality of the edits beyond
that verdict requires annotation. Re-explanation/knowledge
debt and contextual contradiction (Q3/Q4 of the base paper) do not receive automatic
scores in this version. Curation time is declared by the evaluator at the moment
of the decision; it is not inferred from the interval between two executions of the program.

There is no grader between the model and the tests, so the no-comments grader control
does not apply. The `none` condition, with the same model and context, is the no-memory reference.

## Technical references inspected

- [SWE-bench fork](https://github.com/DoctorTangerina/SWE-bench/tree/02e7a74ffd0b707aab73d203fe87bdc7c76afc8e).
- [swe-bench-tasks](https://github.com/SWE-bench/swe-bench-tasks/tree/3d07b464b7b311a0cbfb5ed5b2d8a3b96f84a33d).
- `swebench.task.repo.load_task_repo`: loading the tasks from the pinned commit.
- `swebench.harness.run_evaluation`: applying the patch, tests, and `report.json` with `resolved`.
- [LiteLLM input parameters](https://docs.litellm.ai/docs/completion/input): message
  contract, output limit, and timeout; final compatibility depends on the chosen model.

No paid experiment was run in this preparation. The harness with Docker ran
only in the local smoke trials (`runs/swebench-smoke*`).
