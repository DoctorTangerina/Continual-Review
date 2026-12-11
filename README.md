# Experience Factory + SWE-bench: local experiment

This folder implements a proof of concept of learning through external memory for
a code model with frozen weights. It uses a **separate** installation of
[DoctorTangerina/SWE-bench](https://github.com/DoctorTangerina/SWE-bench), with the
task repository [SWE-bench/swe-bench-tasks](https://github.com/SWE-bench/swe-bench-tasks).
It does not modify that checkout, does not regenerate the benchmark automatically, and
does not install commercial tools when the package is imported.

## What is implemented

- Resolution of SWE-bench issues in one of two ways, selected by the `solver` key:
  - `agent` (default): the model works in a loop inside the task's Docker container.
    Each response sends a shell command and receives its output. It receives only the
    issue text; the changes it leaves in the repository are the patch.
  - `oneshot`: **one call per task**, through LiteLLM, with the issue and the files that
    the reference fix changes (the "oracle" setting).
- Episodic/semantic packages with Goal/Question/Metric fields, scope, and exceptions.
- Deterministic lexical retrieval with a **character** cap, top-k, and auditable IDs.
- Four conditions: `none`, `static`, `automatic`, `curated`.
- An initial warm-up memory shared by all memory conditions.
- Consolidation between blocks, snapshots, and held-out evaluation without updates.
- Editable human curation with approval, correction/rejection, reason, and measured time.
- Integration with the SWE-bench harness through a process in the external Python environment.
- Denominators independent of the edits; a valid response without a patch counts as an unresolved task.
- Resumption that reuses completed steps, a call cap, and a lock against concurrent runs.
- Several cases of a step in progress at the same time, optionally (`run --workers`); with a
  local model, on an Ollama server started with `OLLAMA_NUM_PARALLEL`.
- Descriptive reports per checkpoint/family and a form for directly annotating the edits.
- A synthetic demo and offline tests; none of them proves scientific effectiveness.

In `oneshot`, access to only the issue and the "oracle" files is an explicit scope
choice. It does not replicate the repository navigation of the agents evaluated on SWE-bench.

In `agent`, the loop is the one from [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent)
2.4.6, with the prompts from its text configuration for SWE-bench
(`swebench_backticks.yaml`). The model call, the container, and the patch collection
belong to this project (see [section 7](#7-swe-bench-specifics)). The rates are still not
reproductions of the swebench.com "Bash Only" leaderboard: the model, the step limit,
the dataset, and the way the command is sent (a text block, not a tool call) are
different.

In both, the internal comparisons between conditions keep the same access to the code.

## 1. Test that it works without an API, credentials, or Docker

Python 3.12 or later. Install the package with `python -m pip install -e .`: the only
required dependency is `mini-swe-agent==2.4.6`, used by the `agent` solver and its
tests. The demo uses `"solver": "oneshot"` and, like the tests, calls no
model, Docker, or network. Open a terminal in this folder:

```powershell
python -m unittest discover -s tests -v
python examples/run_demo.py runs/demo
python experiment.py status --run-dir runs/demo
```

The SWE-bench adapter tests (`tests/test_swebench.py`) simulate the harness and do not
need Docker or the external checkout. To run only those:

```powershell
python -m unittest tests.test_swebench -v
```

`run_demo.py` uses seven synthetic tasks in the SWE-bench format
(`examples/demo_tasks.jsonl`), with the "oracle" files already cached in
`examples/demo_cache/`. A deterministic solver proposes an edit only when
a retrieved experience mentions the task's marker, and a synthetic verdict replaces
the harness: there is no LLM, network, or Docker. It fills in decisions with the identifier
`SYNTHETIC_DEMO_SCRIPT_NOT_HUMAN`, only in this demo. These records
are neither human curation nor model results; the helper refuses real data.
The generated report shows this distinction. Rerunning the completed demo should not
repeat calls. If you change the code after `prepare`, use a different run name.

## 2. Prepare the real machine

One possible layout is:

```text
Code/
  Final-Project/Experiments/continual_review/
  SWE-bench/
    .venv/                          # created inside WSL/Linux
    swe-bench-tasks/tasks/<instance_id>/
```

The configuration uses `SWE-bench/SWE-bench_Lite`, split `test` (300 tasks from 12
repositories); the choice and its consequences are in [docs/PROTOCOL.md](docs/PROTOCOL.md).
The harness **must run on Linux** (on Windows, inside WSL; see
[Line endings](#7-swe-bench-specifics)). In WSL, in the folder that contains the project:

```bash
git clone https://github.com/DoctorTangerina/SWE-bench.git
cd SWE-bench
git checkout 02e7a74ffd0b707aab73d203fe87bdc7c76afc8e
python3 -m venv .venv
.venv/bin/pip install -e .
git clone https://github.com/SWE-bench/swe-bench-tasks.git swe-bench-tasks
git -C swe-bench-tasks checkout 3d07b464b7b311a0cbfb5ed5b2d8a3b96f84a33d
```

The code in this folder **does not install SWE-bench or edit the tasks**. `catalog` downloads
the tasks' source files from GitHub, and the harness downloads each task's Docker image
on its first evaluation.

The commits initially made compatible are:

```text
SWE-bench (harness):  02e7a74ffd0b707aab73d203fe87bdc7c76afc8e
swe-bench-tasks:      3d07b464b7b311a0cbfb5ed5b2d8a3b96f84a33d
```

The script checks these commits and changes to SWE-bench's tracked files. If another
revision is needed, first review compatibility and the data,
pin the new revision in `expected_swebench_commit`/`expected_swebench_tasks_commit`, and
prepare a new run.

Docker must be running and reachable from SWE-bench's Python (on Windows,
Docker Desktop with WSL integration). With `solver: "agent"`, the `docker` command must also
work in the environment where this project runs: it is what creates the container for
each attempt (on Linux, the user must be in the `docker` group). The harness calls no LLM and uses no credentials. The
model uses LiteLLM and its provider's credential from an environment variable. **Do not put
secrets in the configuration JSON, in the packages, or in Git.** The code does not read or copy
the contents of the credentials into the results.

Install the inference dependencies in this folder, preferably in a separate environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -e .
Copy-Item configs/swebench.example.json configs/swebench.local.json
```

On Linux, activate `.venv/bin/activate`. The following Python commands are the same.
The SWE-bench checkout keeps its own environment, set in `swebench_python`.

Edit `configs/swebench.local.json`:

- `benchmark`: optional; the only accepted value is `"swebench"` (the default).
- `solver`: `"agent"` (default) or `"oneshot"`. Every file in `configs/` declares
  its own. `agent` is refused with the `demo` backend, with `review_runner: "claude_cli"`, and without
  `review_num_ctx`; a configuration in those cases must declare `"solver": "oneshot"`.
- `agent_step_limit`: maximum model responses per attempt. Default `30`.
- `agent_command_timeout_seconds`: time limit for one command inside the container. Default `120`.
- `agent_observation_max_chars`: maximum characters of a command's output shown to the
  model. Default `4000`; beyond that, the first and last halves are kept along with a count of
  what was removed.
- `agent_oracle_paths`: `false` by default. With `true`, the agent also receives the
  **paths** (not the contents) of the files that the reference fix changes.
- `review_num_ctx`: context window. Required for local Ollama models (sent
  as `num_ctx`) and for `agent` with any provider: the loop ends the attempt before
  a prompt that would not fit in it.
- `swebench_root`: SWE-bench checkout. Alternatively, set `SWEBENCH_ROOT`.
- `swebench_tasks`: task repository; defaults to `swe-bench-tasks` inside the checkout.
- `swebench_python`: command that starts the Python where SWE-bench is installed. On
  Windows it must be the Python **inside WSL**, for example
  `["wsl.exe", "-d", "Ubuntu", "-e", "/mnt/c/.../SWE-bench/.venv/bin/python"]`.
- `swebench_dataset` and `swebench_split`: which tasks go into the catalog.
- `swebench_eval_timeout_seconds`: per-task test time limit in the harness.
- `expected_swebench_commit` and `expected_swebench_tasks_commit`: optional; pin the revisions.
- `swebench_cache`: optional; defaults to `../cache/swebench`.
- `repair_enabled`: `false` turns off the harness (targets stay unevaluated).
- `review_model`: explicit ID accepted by LiteLLM; prefer a pinned version.
- `review_reasoning`: `false` by default. Sends `enable_thinking` explicitly to the model/extractor
  (some models, such as Nemotron 3 on NVIDIA NIM, reason by default). Providers without
  a known control for this are refused. Each `*.usage.json` records `reasoning_chars`.
- `review_temperature` and `review_seed`: sampling for model/extractor calls.
  Default `0` and `0`. This pins sampling; with Ollama the same input only repeats the
  output together with `review_unload_model` (below). `null` uses the provider's default, and
  responses vary on each call. A provider that does not accept the parameter
  is refused; with `claude_cli` both must be `null`. Each `*.usage.json` records
  the values sent and the `finish_reason`.
- `review_unload_model`: `true` by default; applies only to local Ollama models.
  Unloads the model before each call, so that each prompt is computed from
  a freshly loaded model. Without this, Ollama reuses the state from the previous prompt
  and the response to the same prompt changes depending on the calls that came before, even at
  temperature 0 (measured in [docs/PROTOCOL.md](docs/PROTOCOL.md)); Ollama has no option
  to turn off this reuse. It costs one model load per call. Each `*.usage.json`
  records `model_unloaded_before_call`. In `agent` the model is unloaded **once per
  attempt**, before the first step; the following steps reuse the conversation prefix
  (`model_unloaded_before_attempt` in `review.raw.usage.json`). With `run --workers` greater
  than 1, unloading happens once per group of simultaneous calls (see
  [section 4](#4-run-and-curate)).
- `review_runner`: `litellm` (default, provider API) or `claude_cli`. With `claude_cli`, the
  model/extractor runs via `claude -p` on the host with the Claude subscription login
  (no API key; `ANTHROPIC_API_KEY` is removed from the call's environment). No
  tools, MCP, user/project settings, or CLAUDE.md; the system prompt is the
  experiment's. The CLI does not turn off reasoning or apply `max_output_tokens`, so it requires
  `review_reasoning: true`; each `*.usage.json` records `thinking_tokens` and the CLI version.
  It also does not control sampling: `review_temperature` and `review_seed` must be `null`.
  `review_model` without a prefix, for example `claude-haiku-5-5`.
- `claude_bin`: optional; path to the `claude` executable. Default: `PATH`, then the copy from
  the VS Code extension (its version changes when the extension updates; the version is recorded in the manifest).
- `api_base`: optional, for a compatible endpoint configured in LiteLLM.
- `max_calls`: cap shared by the whole run, including warm-up and conditions.
- `max_output_tokens`: cap for model/extractor calls.
- `memory_max_chars` and `memory_top_k`: character cap and number of retrieved packages.
- `source_split_policy`: `project` by default; `pr` allows studying the same project,
  but not the same task, in different roles. The choice changes the transfer claim.

Relative paths in the configuration are relative to the JSON file. `swebench_python`
uses paths of the system where that Python runs (in WSL, `/mnt/c/...`). The
`SWEBENCH_ROOT` variable, when used, should preferably be absolute. Paths on another
machine do not need to match this copy of the project; prepare the run on the machine that executes it.

The model credential can be kept in `.env` in this folder (ignored by Git), in the format
`NAME=value`; the program exports it on startup without overwriting variables that are already set.
For NVIDIA NIM: `NVIDIA_NIM_API_KEY=...` and `review_model` with the `nvidia_nim/` prefix,
for example `nvidia_nim/nvidia/nemotron-3.5-lightning-30b-a3b`.

```powershell
python experiment.py --config configs/swebench.local.json doctor
```

`doctor` checks paths, Git, Docker, the model configuration, the `solver` with the agent's
limits and the installed mini-SWE-agent version, the presence of the
credentials and, in `swebench_harness`, whether SWE-bench's Python imports `swebench`/`docker`
and uses LF line endings, without any LLM call. `dataset_exported` stays `false` until the
first `catalog`. `review_credentials` shows `temperature` and `seed`, and `sampling_pinned`
is `false` when either of them is `null`. It does not authenticate the services or prove that every image and test
runs; that has to be observed in the pilot.

## 3. Choose the cases and prepare the run

```powershell
python experiment.py --config configs/swebench.local.json catalog --output manifests/swebench_catalog.csv
```

The catalog includes the tasks of the configured dataset/split, read from the pinned commit of the
task repository. Each task has **one** target: being resolved by the harness. With
SWE-bench Lite/`test`, there are 300 tasks. The `context_chars` column helps choose tasks
that fit in the model's window in `oneshot`. With `solver: "agent"` no source file is
downloaded and the `context_files` and `context_chars` columns stay empty.
Exclusions due to source files that could not be fetched are in `swebench_catalog.excluded.json`. That
the reference patch resolves each task still needs to be reproduced in the pilot
environment. The importer neither invents nor revalidates this property on its own.

Copy the CSV to `manifests/swebench_pilot.csv` and fill in:

| Field | Value |
|---|---|
| `role` | `warmup`, `adapt`, `eval`; empty or `exclude` leaves it out |
| `block` | Integer 1, 2, ... only for `adapt`; no gaps |
| `family` | Task family defined before looking at the results; required (the `manifests/swebench_smoke.csv` trial uses `smoke`) |

Do not use the catalog order as a justified sample. Explicitly select
the instances, check for duplicates and derived cases, decide the order in the CSV, and record
the rationale. The program prevents duplicate IDs, identical tasks across roles, and
project/task overlap according to the chosen policy. It does not detect semantic clones
or related issues: auditing those relationships is still necessary.

The CSV defines three sets:

1. `warmup`: produce approved packages for the shared initial memory.
2. `adapt`: feed the incremental memory, in ordered blocks.
3. `eval`: evaluate snapshots; never produce packages or training feedback.

A pilot of six real cases is a feasibility option: two warm-up,
two adaptation, and two held out, with sources compatible with the split policy.
It is not the recommended size for demonstrating statistical generalization. Use
separate cases in the final study, sized after measuring cost and variability.

```powershell
python experiment.py --config configs/swebench.local.json prepare --assignments manifests/swebench_pilot.csv --run-dir runs/swebench-01
```

`prepare` does not call models. It pins the configuration, prompts/code, the harness
and task commits, the dataset, the identities and hashes of the frozen tasks, the cases, and the order. With
a local model, the Ollama server must be running: the manifest records its version and
the model digest (`runtime.ollama`), and `run` refuses to execute if the digest changes. It does not
reuse an existing folder. For another model, another order, another budget, or changed
code, prepare a new run. Do not edit the manifest to make an old run accept changes.

### Agent trial before preparing a run

`tools/agent_trial.py` runs the agent loop on the `warmup` cases of a CSV, without memory and
without harness evaluation, and writes the trajectories outside `runs/`. It is used to measure, before
a run, whether the model can drive the loop and how much an attempt costs: responses with
exactly one command block, how each attempt ended, whether it left a patch, steps,
tokens, and seconds. `eval` cases are never executed by it.

```powershell
python tools/agent_trial.py --config configs/swebench.local.json --output trials/agent-01
python tools/agent_trial.py --compare trials/agent-01 trials/agent-02
```

The default for `--assignments` is `manifests/swebench_catalog.csv`. `--compare` reports, per
case, the first step at which two executions diverge.

## 4. Run and curate

The four conditions run in independent folders, with an initial evaluation
and one after each block. Consolidation happens **at the end of the block**: the cases of a
block receive the same prior memory state. This detail is part of the protocol.

```powershell
python experiment.py run --run-dir runs/swebench-01 --condition none --live
```

The first execution produces the warm-up candidates and pauses at:

```text
runs/swebench-01/warmup/curation.json
```

For each item, keep `candidate_id`; fill in:

- `decision`: `approve`, `correct`, or `reject`.
- `reviewer`: identifier of the person who actually did the review.
- `reason`: rationale for the decision.
- `human_seconds`: measured human time, in seconds.
- `package`: edit the lesson, scope, exceptions, or GQM if needed. A content edit
  requires `decision=correct`; do not change the experience's provenance.

Do not use held-out results to choose the decision. In the implemented version,
the file shows the candidate package; its neighboring files contain the episode,
the adaptation feedback, and the raw output for checking. There is no automatic human
judgment and no implicit approval after a timeout.

Rerun the same command. Completed steps are reused. Then:

```powershell
python experiment.py run --run-dir runs/swebench-01 --condition static --live
python experiment.py run --run-dir runs/swebench-01 --condition automatic --live
python experiment.py run --run-dir runs/swebench-01 --condition curated --live
```

In the `curated` condition, the process pauses after each block at
`conditions/curated/adapt-N/curation.json`. Fill it in and rerun the last command.
`automatic` uses the generated packages without additional curation; `static` keeps the seed;
`none` retrieves no experience at all. The approved seed is shared by the three memory
conditions and its cost is recorded once.

### Several cases at the same time (`--workers`)

```bash
OLLAMA_NUM_PARALLEL=2 ollama serve          # in another terminal, before the run
python experiment.py run --run-dir runs/swebench-01 --condition static --live --workers 2
```

`--workers N` keeps up to N cases in progress within a step (the warm-up, an
adaptation block, or a checkpoint). The default is 1, one case after another. The cases of
a step already receive the same memory and none reads another's result, so
parallelism changes when the calls happen, not what is sent.

Cases advance in groups of N, in manifest order, and the group takes one step at a
time: the N attempts, then the N harness evaluations, then the N extractions. The
order of the results (`candidates.json`, memory) remains the manifest's.

With a local model, the N calls go to the same Ollama server, which must have been
started with `OLLAMA_NUM_PARALLEL` equal to or greater than N:

- Ollama loads the model with N windows of `review_num_ctx`, one per simultaneous call.
  The memory used by the context is multiplied by N.
- The Ollama API does not report this value, and a server with fewer slots accepts the calls
  and runs the extra ones later, in an already used slot. For this reason, with `--workers` greater
  than 1, `run` measures the server before the first case: it unloads the model, sends N
  short calls together, and refuses to execute if the server did not compute them at the same
  time. These calls do not belong to any case and do not count toward the call cap.
- With `review_unload_model = true`, the model is unloaded once per group and per step,
  and the group's calls start together, each in an empty slot of the freshly
  loaded model. Unloading before each call, as with one worker, is not possible:
  Ollama waits for in-progress calls before unloading.
- **The response to a prompt is no longer reproducible.** In the measurement in
  [docs/PROTOCOL.md](docs/PROTOCOL.md), a prompt that on its own always gave the same response
  gave three different responses when another call was being computed at the same time on the
  server. A condition run with more than one worker is not comparable case by case with
  another execution of the same prompt. `run` warns about this on startup, and each `*.usage.json`
  records in `parallel_cases` how many cases were in progress alongside the call.
- The gain measured on this machine (CPU, 7B model, two slots, prompts of up to 306 tokens)
  went from 44 s to about 31 s for two calls, and from 72 s to 50–57 s for two
  three-step conversations. Prompt processing did not get faster overall, only
  generation; for long prompts the gain should be smaller and was not measured.

With a hosted provider or `claude_cli`, up to N calls are made at the same time; choose
N within the provider's request limit, because a refused call is a
failed step.

`--workers` is an execution argument and does not go into the manifest: it can change from one
execution of the same run to another. Each execution writes a `run_started` line to `audit.jsonl` with
the condition and the number of workers. Per-call times measured with more than one worker are not
comparable with those measured with one, and a step's `elapsed_seconds` comes to include
the wait for the group's other cases before unloading.

To follow progress only, without revealing the evaluation:

```powershell
python experiment.py status --run-dir runs/swebench-01
```

The code does not expose held-out feedback to the extractor, but the files are on disk.
Whoever does the curation must respect the embargo on the `checkpoint-*` directories until
all conditions are complete. This is data-flow separation, not access control between
operating system users.

## 5. Failures, resumption, and budget

A failure stops the process. Raw output, intermediate files, and the audit log
remain in the run. There is no automatic retry of a failed call and no silent discarding
of a case.

A malformed model response (invalid JSON, missing `edits` list, cut off at the
output limit) is not a run failure: the case is recorded as unresolved, with
`reason = invalid_model_output`, without running the harness. The call is not repeated:
repeating until a valid format is obtained would be choosing among samples, which is not part
of the protocol. A malformed extractor response leaves the case without a package. The counts appear in `report.md` and `summary.json`. Transport errors,
timeouts, prompts larger than `review_num_ctx`, and harness failures still stop
the run.

In `agent`, what the model did is always a recorded result, never a run failure.
The attempt ends in one of these ways (`agent.exit` in `review.json`, `agent_exit` in
`case.json`), and in all of them the evaluated patch is the container's `git diff` at that moment:

| Exit | Cause |
|---|---|
| `Submitted` | the model ran the submit command |
| `LimitsExceeded` | it used `agent_step_limit` responses |
| `ContextExhausted` | the next prompt would not fit in `review_num_ctx` |
| `RepeatedFormatError` | 3 consecutive responses without exactly one command block |
| `RepeatedCommands` | the last commands are the same block of 1 to 5 commands repeated `agent_repeat_limit` times in a row (default 3; 0 turns it off); the command that would complete the repetition is not executed |

An empty diff is recorded as `no_patch_proposed`, without calling the harness. A command that
fails or exceeds the time limit is reported to the model and the loop continues. These stop the
run: a container that does not start, an image that cannot be pulled, a `docker exec` that does not
execute the command, a provider error or timeout. A new attempt (`--retry-failed`)
starts over from step 1 in a new container; the failed attempt's trajectory is kept in
`attempt_history/`.

With `--workers` greater than 1, a failure does not stop the group's other cases: they
finish the step in progress and are saved, the group does not advance to the next step,
no new group starts, and the process stops with the error of the first failed case in
manifest order (the message says how many others failed). Each failure has its own
`*.failed.json` and its own line in the audit log. The same applies to the call cap being reached
in the middle of a group: the cap is not exceeded. The first Ctrl+C waits for the cases in
progress; the second abandons the process, and up to N steps may be left with a
reserved call and no result, and up to N containers may remain. Ctrl+C also reaches
the Docker and harness processes in progress, whose steps are recorded as
failures.

After examining the cause of a failure, a new attempt requires:

```powershell
python experiment.py run --run-dir runs/swebench-01 --condition curated --live --retry-failed
```

This reuses successful steps and repeats only those still failed/incomplete. Each
resolution, extraction, or harness evaluation attempt reserves a call from the cap.
Before an explicit retry, the failed attempt's artifacts (including
`swebench_eval/`) are preserved in `attempt_history/` inside the event's folder.
An interruption between reserving the call and saving it may leave that reservation consumed;
this conservative count avoids repeating without recording. A call that reached the
provider but was not saved can only be repeated deliberately by the operator.

The call cap **is not a monetary cap**: it counts calls, not tokens, and includes the
harness evaluations, which use no LLM but consume time, disk, and Docker. Their time
limits are separate (`review_timeout_seconds`, `swebench_eval_timeout_seconds`).
The program does not top up credit, increase the budget, or buy GPUs.
Measure the pilot's cost before preparing a larger study.

The run folder has a write lock. If a process is interrupted externally,
confirm that it has ended before removing `.run.lock`. Do not run two processes on
the same run. Each evaluation uses its own `run_id` (`ef-...`) in the container name, and the
adapter tries to remove the container on timeout; check Docker for any
resources left over from an external interruption.

## 6. Reports and direct evaluation

Only after completing all four conditions:

```powershell
python experiment.py report --run-dir runs/swebench-01
```

The following are generated:

- `reports/checkpoints.csv`: counts and rates per condition/checkpoint.
- `reports/family_matrix.json`: per-family matrix for retention and transfer.
- `reports/summary.json`: provenance, counts, recorded usage, and curation.
- `reports/report.md`: descriptive reading. With `agent`, it includes per checkpoint the loop
  exits, the median number of steps, and the tokens summed over all steps.
- `reports/annotations.template.json`: answer keys and edits for post-experiment annotation.

The denominator is the frozen set of tasks. A valid response without edits, with
some edit that cannot be located, or a malformed one (`invalid_model_output`), counts
as an unresolved task and **keeps the task in the denominator**. A patch that does not apply and a test timeout are also negatives,
as in SWE-bench scoring. Technical failures (infrastructure failure or absence of a
harness verdict) stop the condition and remain in the audit log, instead of becoming
valid results or opportunistic exclusions.

In the files and reports, `findings` are the proposed edits and `repair_target_rate` is the
rate of tasks resolved by the harness. With one target per task, `macro_pr_rate` matches
it. The report does not infer significance, productivity, absence of software
regressions, or clinical/industrial effectiveness.

Manual annotation is not required for the main metric. To evaluate the edits beyond
the verdict, copy the template and annotate each item with `status=done`, evaluator,
rationale, and indices of the valid/invalid edits. Indices start at zero. Do the
annotation independently/blind to the condition under a sampling and adjudication protocol; the
template contains administrative metadata and does not by itself implement blinding between evaluators.

```powershell
python experiment.py report --run-dir runs/swebench-01 --annotations runs/swebench-01/reports/annotations.json
```

The implementation does not claim that a resolved task demonstrates a defect-free fix,
nor that resolving an already known task demonstrates transfer to an unseen program.

## 7. SWE-bench specifics

- **Model input (`oneshot`).** It receives the repository, the issue text, the full
  contents of the files that the reference fix changes (SWE-bench's "oracle"
  setting), and the retrieved experiences. It does not receive hints, the reference patch, the
  test patch, or test names.
- **Output (`oneshot`).** The response is `search`/`replace` edits, which the program converts
  into a patch. If any edit cannot be located (text missing or repeated in the
  file), the whole attempt is negative and the harness is not called.
- **Model input (`agent`).** The issue text, inside the mini-SWE-agent prompt, and
  the retrieved experiences, in a block of their own that declares them untrusted data. Without
  experiences, the prompt is mini-SWE-agent's original text. The model receives no files,
  paths, hints, reference patch, test patch, or test names. Experiences
  are retrieved once, before the first step.
- **Container (`agent`).** One per attempt, from the same image the harness evaluates in, without
  network (`--network none`) and without a mounted host folder. The repository is in `/testbed`. The
  tests that evaluate the fix are not in the container. Each command runs in a new login
  shell (`testbed` environment), with standard input closed and a time limit applied
  inside the container; directory and variable changes do not persist.
- **Output (`agent`).** The patch is always the container's `git diff` against the commit at which the
  attempt started, including when the model submits. The text the model prints when
  submitting stays in the trajectory and is not evaluated. New untracked files (reproduction
  scripts, `patch.txt`) are not included in the patch.
- **Files of an attempt (`agent`).** `review.trajectory.json` (the whole conversation,
  in mini-SWE-agent format, with the usage record of each call), `review.raw.txt`
  (the patch), and `review.raw.usage.json` (totals: steps, summed tokens, largest prompt, seconds).
- **Verdict.** Each task is positive only when the harness reports `resolved`
  (all `FAIL_TO_PASS` and `PASS_TO_PASS` tests pass).
- **Extractor.** Only in `warmup` and `adapt`; it receives the issue, the edits, the edit errors,
  the verdict, and the task's reference patch. In `agent`, instead of the edits it receives the
  final patch, the loop exit, the number of steps, and the commands without their output,
  truncated to fixed sizes.
- **Line endings.** The harness writes the patch and the test script with the platform's
  line endings. Run by Windows Python, it fails even the reference
  patch. `doctor` shows `linesep_lf` and execution refuses a CRLF environment.
- **Tasks read from Git.** Tasks come from the task repository's commit, not from the
  files on disk: a Windows checkout with `autocrlf` has CRLF in those files.
- **Cache.** `catalog` exports the tasks, loads them with SWE-bench's loader, and downloads
  the source files at the base commit from GitHub, all into `cache/swebench/` (ignored by Git).
- **Images.** Each task's first evaluation pulls its Docker image (a few GB); in
  `agent`, the first attempt does. Each attempt records in `agent.image` how many of the image's commits
  are dated after the base commit and how many Git remotes it has (the expected value is
  zero for both; `tools/run_stats.py` warns when it is not).
- **Limitations to declare.** In `oneshot`, the "oracle" files tell the model where
  the defect is, which is easier than the real task. In `agent`, command output
  is not identical across executions, so two executions of the same case may diverge (see
  [docs/PROTOCOL.md](docs/PROTOCOL.md)). Lite and Verified cover only 12 repositories,
  which restricts per-project splits.

c-CRAB (diff review evaluated by a grading agent) was taken out of scope and its code
was removed. Configurations with `"benchmark": "ccrab"` are refused, and runs prepared
with it cannot be resumed or reported by this version.

## Structure

```text
configs/             configuration examples and limits
examples/            synthetic demo in SWE-bench format; do not mix with real data
src/ef_review/       import, memory, controller, adapters, and reports
tests/               offline contract and isolation tests
tools/               agent trial, run statistics, and fitting the catalog to the window
trials/              agent trial trajectories (ignored by Git)
docs/                operational protocol and integration reference
manifests/           local manual selection (ignored by Git)
cache/swebench/      exported tasks and downloaded source files (ignored by Git)
runs/                local states, curation, and results (ignored by Git)
```

The protocol and its limitations are in [docs/PROTOCOL.md](docs/PROTOCOL.md).
The detailed theory is in
[Notes/Experiments/Prova de conceito](../../Notes/Experiments/Prova%20de%20conceito%20-%20Experience%20Factory%20e%20Lifelong%20Learning%20com%20c-CRAB.md)
(in Portuguese), written for the earlier design with c-CRAB; the parts about the benchmark no longer apply.
