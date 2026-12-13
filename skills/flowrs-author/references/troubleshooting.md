# Troubleshooting FlowRs pipelines

Use the command result, `status.json`, and the log for the unit that failed. Console text helps locate
the problem, while the status record identifies which work ran and the logs contain its output.

## Capture the failure

Keep the exact command, FlowRs version, pipeline source, input directory, task ID, process exit code,
stdout, and stderr. For `check` and `inspect`, use `--json` where the command supports it. JSON goes to
stdout and human progress or warnings go to stderr. `run` has no `--json` option. An argument-parser
error exits 64 and prints usage without a JSON document.

For a run without `-t`, the record is `WORK_DIR/status.json`. With `-t ID`, it is
`WORK_DIR/ID/status.json`. Logs are under that run output directory. A refusal before a run record is
established can leave no `status.json` or leave the previous record in place. Retain the
command's exit code and stderr and check that `started_at` belongs to this invocation.

## Locate the failing layer

Read the top-level `status` first, then follow the matching row below.

| Observation | Evidence to inspect | What it tells you |
| --- | --- | --- |
| `status` is `running` | The run process and latest `steps` records | The run may still be active. If its process has ended, it may have stopped before finalization. Do not treat pending rows as completed work. |
| No `status.json` exists | Command exit code, stderr, and source inspection | The command may have been refused before run setup. Resolve the reported invocation, source, or access problem first. |
| `status` is `failed` and `failure` is present | `failure.code`, `failure.message`, step rows, detector records, and `logs/detectors/` | This is a run-level failure, which can happen during setup or after step execution. A failed detector can have no detector record, so check its log and the top-level failure. |
| A step process exited with an error | Its `exit_code`, `error`, `resolved_error`, `attempts`, and unit log | The log contains the unit's captured stdout and stderr. |
| A scalar or item row is `failed` without an `exit_code` | Its `error` and FlowRs stderr | A launch failure can leave no process output or `resolved_error`. No `on_error` hook fires for that launch failure. Check the program path, permissions, and interpreter. |
| A scattered step has failed items | Its aggregate `items` array, then each failed item row and item log | Match the original collection record with `item_id`. The row key uses the item key, which can differ from that ID. |
| The run is `completed` and a step row is `failed` | The failed row's `allow_failure`, error details, and log | A step with `allow_failure = true` can fail without failing the run. Treat its outputs as potentially partial and check which consumers ran. |
| A row is `cached` or `skipped` | `skip_reason`, cache records, and the current invocation options | No process ran for that row in this invocation. `cached` means outputs were reused. A skipped row's reason can be `user`, `resume`, `filtered`, `cancelled`, or `fail_fast`. The user skip reason assumes outputs are available without checking them. |
| A hook appears to have failed | `lifecycle_hooks`, hook log, and console warning | Hook failures warn and do not change the run result. A process launch failure can warn without a hook record. |

For scalar step `align`, inspect `logs/align.log`. A scattered item log uses
`logs/align/<item-key>.log`. Detector and hook logs are under `logs/detectors/` and `logs/hooks/`.
See [Reading status.json](status-json.md) for field meanings and item-key details.
Wait for the FlowRs process to exit before treating hook records as final. Terminal step and
run outcomes can be visible while the hooks finish.

## Interpret the code with its context

Use the command's exit code to identify the process result, then use `status.json` to identify its
source. When a step's process exit determines the run outcome, its code passes through unchanged.
Use the step's `resolved_error` and log when present. A step that exits 77 can
resemble an identity or client-policy refusal. Check for a failed step row before treating 77 as an
authorization failure.

For `check` and `inspect` diagnostics, match the stable `code` and `field`. Treat `message`, `hint`,
`ref`, and `line` as guidance. If the diagnostic points to a manifest field, correct that declaration
and run `flowrs check DIR` again. A parse error can prevent later validation, so resolve it
before expecting other findings. On exit 64 from `check`, look for a missing step, detector, or
hook file. A `buildable_program` warning applies only to the initial source check. If the build
left a program missing, check the Makefile target and the declared path.

Common distinctions:

- Exit 64 points to an invocation or supplied-value problem. Exit 78 points to a manifest problem.
- Exit 65 indicates malformed or corrupt input data or a package. Exit 70 indicates a runtime,
  process, or FlowRs failure.
- Exit 77 and 79 concern customer identity or access. Exit 80 records loss of a protected-release
  run lease. Follow the package-access guidance in [Running FlowRs](running.md#package-access).
- FlowRs reports 120 when a step returned success without producing a declared output. Check the
  output path, script write behavior, item scope, and row's `resolved_error`.
- Exit 121 means a consumed cache entry changed during the run. Inspect the cache-related
  failure and rerun after resolving the conflicting cache entry.
- A FlowRs timeout uses 124. Compare the step's work with its configured timeout and inspect its
  `error`, `resolved_error`, and last log output.
- A shell or wrapper can return 126 when it found a command it could not execute. If the
  operating system refuses to start a step, FlowRs can report 70 on stderr. With
  `allow_failure = true`, that step still has a failed row even if the run exits 0.
- `COMMAND_NOT_FOUND` uses 127. Check the command name, `PATH`, and declared host requirements with
  `flowrs inspect PIPELINE --check-environment`.
- Codes 100–111 name reportable input failures. Read `resolved_error` and the unit log to find the
  input path or requirement involved.
- A signal exit uses `128 + signal number`. Check the run's `stop_cause` and the affected step rows
  to distinguish cancellation from a program that exited with a signal code.

See [Exit codes and diagnostics](exit-codes.md) for the full code bands and diagnostic table.

## Reproduce the cause

Use the same pipeline, input, parameters, and selection as the failed invocation. Keep the work
directory outside the input tree. Check the [resume rules](running.md#resume) before relying on
completed work. A new task ID in the same work directory still shares its cache.

To exercise the pipeline from a clean run state, use a fresh work directory outside the input tree.
This gives the run an empty work-directory cache. Add `-v` for debug output or `-vv` for trace
output. Add `--keep-tmp` when scratch files will help explain the failure. Preserve the exact
options that matter to the failing step, and compare the resulting step or item row with the first
run.

Inspect the declared environment with `flowrs inspect PIPELINE --check-environment`. Python
and R probes use the host interpreter and search paths and can run package initialization.
The pipeline can supply different executables and library paths at runtime. FlowRs chooses
`bash` for `.sh` and `.bash`, `python3` for `.py`, and `Rscript` for `.R` and `.r`, all via
the unit's `PATH`. Those extensions override the script's shebang. Other programs must be
directly executable. Use a fixture run to check launch, including undeclared tools, data files,
services, and environment values the script needs.

## Explain the result

Report the failing step or item, its exit code and resolved error when present, the relevant log
path, and the input or parameter that triggered the behavior. For a pipeline defect, describe the
expected output and the observed output. For protected-package access, include the exact refusal,
package version, exit code, and correlation ID when present, then contact the publisher or its
support contact.
