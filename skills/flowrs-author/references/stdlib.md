# Step, detector, and hook scripts

FlowRs calls each step execution, detector, or hook a unit. Each item in a scattered step is a
separate step execution.

## Contents

- Unit environment and language loading
- Logging and errors
- Detectors and hooks
- Configuration and validation helpers
- Sequence, input health, outputs, and scatter

FlowRs runs each step, detector, or hook as a subprocess and captures its stdout and stderr.
Steps receive paths, parameters, and their thread allocation through the environment. Write an
ordinary executable in the language that suits the job. The shipped stdlib provides optional helpers.

## Unit environment

FlowRs supplies these variables to steps, detectors, and hooks:

| Variable                | Meaning                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------- |
| INPUT_DIR               | Input directory from -i                                                               |
| WORK_DIR                | Work directory from -w, shared by task IDs and the cache                              |
| OUT_DIR                 | Run output directory                                                                  |
| TMP_DIR                 | Run scratch directory                                                                 |
| LOG_DIR                 | Run log directory                                                                     |
| FLOWRS_PIPELINE_NAME    | Pipeline name from pipeline.name                                                      |
| FLOWRS_PIPELINE_VERSION | Pipeline version from pipeline.version                                                |
| FLOWRS_UNIT             | Unit name                                                                             |
| FLOWRS_UNIT_KIND        | step, hook, or detector                                                               |
| THREADS                 | Steps and detectors receive their allocation. Hooks receive 1 and do not use the run thread budget. |
| FLOWRS_VERBOSITY        | 0 through 3, corresponding to `-q`, normal, `-v`, and `-vv`                            |
| FLOWRS_ERROR_MAP        | JSON map from declared and reportable built-in names to exit codes                    |

Use FLOWRS_PIPELINE_NAME and FLOWRS_PIPELINE_VERSION for pipeline identity in reports and other
hook side effects. They preserve the manifest values, replace inherited environment values, and are
available before parameter resolution in detectors and on_start hooks too.

Before starting a unit, FlowRs sets OMP_NUM_THREADS, OMP_THREAD_LIMIT,
OPENBLAS_NUM_THREADS, MKL_NUM_THREADS, BLIS_NUM_THREADS, VECLIB_MAXIMUM_THREADS,
NUMEXPR_NUM_THREADS, NUMEXPR_MAX_THREADS, RAYON_NUM_THREADS, and POLARS_MAX_THREADS to THREADS.
It sets OMP_DYNAMIC and MKL_DYNAMIC to FALSE. These replace inherited values and apply before
library imports. They configure individual pools: divide THREADS among multiprocessing workers
and set each worker's native limits before imports. Tool flags and explicit pool settings must
also honour the grant.

These variables are present only when applicable:

| Variable               | Condition                                                                  |
| ---------------------- | -------------------------------------------------------------------------- |
| TASKID                 | -t was supplied                                                            |
| ITEM_OUT               | The step is one item of a scatter                                          |
| ITEM_TMP               | Present for a scattered step. Unique to this step and item.                |
| FLOWRS_COLLECTION      | The step scatters                                                          |
| FLOWRS_ITEM_ID         | The step scatters                                                          |
| FLOWRS_ITEM_INDEX      | Present for a scattered step. Zero-based collection order.                 |
| FLOWRS_ITEM_FILE       | Present for a scattered step. JSON item metadata.                          |
| FLOWRS_GATHER_MANIFEST | The step gathers. Path to a JSON object describing its producers and items |

Check conditional variables before use. For example, `${TASKID:-}` works with Bash `set -u`
when the runner omits `-t`. `OUT_DIR` already includes the task ID when supplied.

FlowRs-owned environment variables replace inherited values, and conditional variables are absent
when they do not apply. `PATH` and language search paths put pipeline tools and libraries first.

For a domain setting such as `[params.min_score]`, read `MIN_SCORE` in the step. FlowRs resolves
every declared parameter before steps run and records the values in `status.json.params`. Keep
defaults and accepted ranges in the manifest so the script sees what the runner inspected.
Use FlowRs-provided variables such as `INPUT_DIR` and `THREADS` directly. A declaration such as
`flowrs check` rejects `[params.threads]` because it collides with `THREADS`. See [parameter names](manifest.md#parameter-names).

Scripts start in the directory where the runner invoked FlowRs. Resolve input paths using the base
documented in the pipeline README, such as `INPUT_DIR` for a path in a sample table. Put scratch
for concurrent scalar steps in separate locations under `TMP_DIR`. Scattered steps get their own
`ITEM_TMP` per step and item.

## Language loading

- Bash: When the helper file exists, `BASH_ENV` loads `stdlib/bash/flowrs.sh` in non-interactive
  Bash. Use `bash` with `set -euo pipefail`.
- Python: `PYTHONPATH` includes `stdlib/python` and optional `lib/python`. Import `flowrs`.
- R: When the helper file exists, `R_PROFILE_USER` loads `stdlib/r/flowrs.R` unless startup options
  disable it. Use the functions directly in that setup.
- C++: Write `#include "flowrs.hpp"` and compile with C++17, `-Istdlib/cpp`,
  `-Istdlib/cpp/vendor`, and `-lz`. The scaffold Makefile supplies these flags.

The pipeline bin directory is prepended to PATH. Python and R library directories are also added
when present.

## Logging

Emit a timestamped tagged line on stderr using the standard-library helpers:

```text
YY/MM/DD HH:MM:SS [FLOWRS:INFO] message
```

Accepted levels are INFO, WARN, ERROR, DEBUG, and TRACE. INFO, WARN, and ERROR show at normal
verbosity. DEBUG requires `-v`, and TRACE requires `-vv`. `-q` suppresses tagged narration. The raw
line remains in the unit log.

Use these helpers:

| Language | Logging                                         |
| -------- | ----------------------------------------------- |
| Bash     | log_info, log_warn, log_debug, log_trace        |
| Python   | Logger().info, warn, debug, trace               |
| R        | log_info, log_warn, log_debug, log_trace        |
| C++      | flowrs::Logger methods info, warn, debug, trace |

The helpers add the required timestamp. Do not construct tagged lines manually.

Do not use a log tag as the only failure signal. Use a nonzero exit or `die` to fail the script.
FlowRs also fails a step that exits 0 without producing a declared output.

## Errors

Declare author errors in the manifest with codes in 1 through 63. Report by code:

```bash
die NO_INPUT_DATA "no reads under $INPUT_DIR"
```

The stdlib looks the first argument up in FLOWRS_ERROR_MAP. If found, it exits with the mapped
code. Otherwise the first argument is a message and the optional second argument is an integer exit
code. The default is 1.

| Language | Error call                 |
| -------- | -------------------------- |
| Bash     | die CODE MESSAGE           |
| Python   | die("CODE", "MESSAGE")     |
| R        | die("CODE", "MESSAGE")     |
| C++      | log.die("CODE", "MESSAGE") |

Use the declared code name rather than a hard-coded number. A misspelled uppercase name that is not
declared is treated as a plain message and exits 1.

## Detectors

A detector is a file under `bin/` named by a parameter's `detector` field. It receives `-i INPUT_DIR`
and `-o OUT_DIR` flags. Parse the flags instead of assuming positional arguments. It sees unit environment variables
plus validated parameters without profile overrides: explicit or resumed values, defaults without
detectors, and readonly constants from the current manifest. Use their uppercase environment names.

Missing parameters independent of detection and profile selection fail before detection starts.
Unsupplied detector-backed parameters are absent, including fallback defaults. Parameters with profile
overrides are also absent. Inherited values cannot fill them. All detectors receive the same snapshot,
even when they start at different times. Do not read another detector's answers as inputs. Final
resolution checks remaining required values and cross-parameter constraints after detection and
profile selection.

Report each answer on stderr through the standard-library helper:

```text
YY/MM/DD HH:MM:SS [FLOWRS:PARAM] PARAM_NAME=value
```

The helper supplies the timestamp. Do not print `PARAM` lines directly.
FlowRs trims whitespace around the reported value before type conversion and preserves whitespace
inside it. Detector answers are one-line values.

Use `report_param` in Bash and R, `Logger().report_param` in Python, and
`log.report_param("NAME", "value")` on a `flowrs::Logger` in C++. Stdout is not read for values.
A shared detector runs once if any of its parameters still needs a value. Report each parameter
that names the script once. FlowRs ignores answers for supplied or resumed parameters. It warns
and ignores malformed reports and answers for unrelated or undeclared parameters.
Keep the report count within the number of parameters naming the script. After eight extra
reports FlowRs warns and logs any further answers without using them.

FlowRs checks requested answers against the declared type, enum, bounds, and increment before steps start.
If a successful detector omits a requested answer, FlowRs warns and uses the base default if
available. A missing answer without a default, a duplicate or invalid requested answer, a nonzero
exit, or a timeout fails the run with exit 78. Check `logs/detectors/` for the transcript.
Set `detector_timeout` in `[pipeline]` to change the 60-second limit per script.

## Hooks

Hooks are units with FLOWRS_UNIT_KIND=hook. They receive the same paths and logging helpers.
They run asynchronously: do not use `on_start` to prepare files steps need. `on_start` runs before
detection and receives parameters independent of detection or profile selection, and detectors
receive that same settled snapshot. `on_error` follows the failure's timing: detector failures see
the settled snapshot before final resolution, while step failures see the complete resolved
parameter set. Later hooks use the complete resolved set when resolution succeeded.
If parameter preparation fails, `on_start` and `on_failure` receive no declared parameters.
Outcome variables depend on which hook runs:

| Variable     | Supplied to                                                   |
| ------------ | ------------------------------------------------------------- |
| EXIT_CODE    | `on_success` receives 0. `on_failure` receives it when known. |
| FAILED_STEP  | on_failure when a step failed                                 |
| ERROR_CODE   | on_error, with the resolved error name                        |
| CANCELLED    | on_failure as 1 when a signal or lease loss cancelled the run |
| CANCELLED_BY | on_failure with the signal number or `LEASE_LOSS`             |

These hook outcome names are reserved parameter names. Only the matching hook receives each value.
Absent fields are not inherited from the invoking environment.

Hooks do not use the run's thread budget. Use them for side effects such as notifications, audit
records, metrics, or external cleanup. Do not use a hook to prepare files another step needs. FlowRs runs each
`on_error.CODE` list once per invocation, including resumed runs, on the first terminal failure with
that code after retries, including allowed failures. Lists run one at a time. Repeated failures do not
rerun a list whose hook failed or could not launch. Hook failure does not change the run result.
Cancellation does not trigger a new `on_error`
list. Lists already queued when cancellation starts are allowed to finish before the run summary and
scratch cleanup. Each script has a five-minute timeout once it starts.
The hook owns its operation and should exit nonzero when it fails. FlowRs launches the hook,
captures its output, records exit 0 as completed and a nonzero exit as failed, and reports a warning.
A hook that catches a failure and returns 0 is recorded as completed. Missing scripts have skipped
records. Process launch failures only produce a warning. Use a regular or teardown step when the
work must produce pipeline inputs or its failure must fail the run.

## Configuration

| Language | Configuration                                                                                                                                                            |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Bash     | get_config KEY DEFAULT, has_config KEY, get_config_int, get_config_bool                                                                                                  |
| Python   | `get_config(key, default=None, cast=None)`, `has_config`, `get_config_int`, `get_config_bool`, and `Context.get_config` |
| R        | get_config, has_config, get_config_int, get_config_bool                                                                                                                  |
| C++      | Create `auto ctx = flowrs::Context::from_env()`, then use `ctx.get_config`, `ctx.has_config`, `ctx.get_config_int`, `ctx.get_config_num`, and `ctx.get_config_bool`. |

Parameter keys are case-insensitive and resolve to uppercase environment variables.
Config getters read the live environment, including `Context.get_config` and `has_config` in
Python. Context path attributes are snapshots from `from_env()`.

- Bash `get_config_bool` is a status predicate that prints nothing. Use `if get_config_bool KEY; then`.
  Do not compare its command-substitution output with true.
- All four boolean getters strip surrounding whitespace and recognize true, 1, yes, y, and on as
  true, and false, 0, no, n, and off as false, case-insensitively. Any other non-empty value is
  an error. Unset or empty uses the fallback. Bash reports it through `die`. Python raises
  `ValueError`, R raises an error, and C++ throws `std::invalid_argument`.
- Python get_config_int (or cast=int) raises ValueError for malformed strings. Bash and C++ integer
  getters accept leading integer prefixes. R uses `as.integer` and can truncate numeric strings.
  Their integer fallbacks cover failed conversion, not strict whole-string validation.
- Generic get_config treats an empty value as missing in all four languages. has_config is false
  for an unset or empty value in all four languages.

## Validation and commands

Use require_file, require_dir, require_var, require_command, and require_nonempty. R also provides
require_package.
Pass the value and a description in Bash, Python, and R. In C++, pass a Logger first:
`flowrs::require_file(log, path, "input file")`. `require_var` takes an environment variable name
and leaves its value out of logs.
The common resource helpers report `MISSING_INPUT` for missing files, directories, variables, or
empty required files. `require_command` reports `COMMAND_NOT_FOUND`. R's `require_package` uses a
plain message and exits 1.

Tool stdout and stderr already reach the unit log. Redirect stdout to a declared output when it
contains the result. Use `run` with an argument vector for ordinary tool calls. Values stay
separate arguments, including paths with spaces:

| Language | Direct command                                 |
| -------- | ---------------------------------------------- |
| Bash     | `run gzip -t "$input_path"`                    |
| Python   | `run(["gzip", "-t", str(input_path)])`         |
| R        | `run(c("gzip", "-t", input_path))`             |
| C++      | `flowrs::run(log, {"gzip", "-t", input_path})` |

Use `run_sh` when a command needs shell syntax such as a pipe or redirection. Pass values
separately and quote their positional parameters in the Bash script, for example
`run_sh 'gzip -t -- "$1"' "$input_path"`. `run_sh` runs Bash with `pipefail`.

Python, R, and C++ `run` and `run_sh` propagate the command's exit code by default. Set
`check=False` to handle it yourself. Bash helpers return the command status, so `set -euo pipefail`
in the step propagates failures. Each language supports an optional log file that receives both
streams. Bash uses `--log FILE`. Python, R, and C++ use `log_file`. A relative log path resolves
under `LOG_DIR`.

Discard output with `run --log /dev/null -- COMMAND ARG...` in Bash or `log_file="/dev/null"` in
Python, R, or C++. Tolerate a failure explicitly with `run ... || true` in Bash or `check=False`
in Python, R, or C++.

`run` and `run_sh` normally write arguments to wrapper messages, even when console verbosity hides
those messages. Use the same option on either helper when those arguments or the shell source
contain sensitive values. The wrapper then shows only the executable in its debug and failure
messages.

| Language | Omit arguments from wrapper messages                                       |
| -------- | -------------------------------------------------------------------------- |
| Bash     | `run --no-log-args -- COMMAND ARG...`                                      |
| Python   | `run(argv, log_args=False)`                                                |
| R        | `run(argv, log_args = FALSE)`                                              |
| C++      | `flowrs::run(log, argv, "", true, flowrs::CommandLogging::ExecutableOnly)` |

The arguments still reach the command. Check child output, shell tracing, and process listings
separately for exposure. Prefer environment variables, standard input, or credential files when
the tool accepts them. Keep credentials out of FlowRs parameters because `status.json` records
accepted values.

## Sequence and files

The common health and probe helpers are available in Bash, Python, R, and C++. Sequence and file
helpers differ by language, so use only the functions available to the unit's language.

| Language | Sequence and file helpers                                                                                                                                                 |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bash     | `get_fastq_prefix`, `list_r1_files`, `list_r2_files`, `count_reads`, `get_file_size`, `join_by`, `array_contains`                                                         |
| Python   | `count_fastq_reads`, `list_fastq_files` (glob pattern), `get_fastq_prefix`, `read_fastq`, `read_fasta`, `write_fasta`, `parse_fai`, `complement`, `revcomp`, `gc_content` |
| R        | `get_fastq_prefix`, `list_files` (regular-expression pattern), `load_file`, `save_file`, `save_plot`                                                                      |
| C++      | `get_fastq_prefix`, `list_fastq_files` (glob pattern)                                                                                                                     |

All four languages provide `read_head`, `looks_like_gzip`, `is_double_gzipped`,
`sniff_line_ending`, `sniff_encoding`, `looks_like_fastq`, and `looks_like_fasta`.
Python, R, and C++ also provide `read_lines`. Input-health helpers are listed below.

FlowRs streams each unit's stdout and stderr to its combined log. It reads at most the first 64 KiB
of a stderr line when looking for tags. Longer lines remain in the log and cannot supply detector
values.
`timestr` and `elapsed_time` are available everywhere. Use `benchmark` in Bash or R,
`Logger.benchmark` in Python, and `flowrs::Benchmark` in C++.

## Reportable built-ins

Health helpers return an empty result for healthy inputs and an error name for unhealthy inputs.
Absent paths return `MISSING_INPUT`. Present paths that cannot be read as regular files return
`UNREADABLE`.
The reportable names are included in `FLOWRS_ERROR_MAP` and need no `[[errors]]` declaration.

| Code | Name              | Meaning                                                             |
| ---- | ----------------- | ------------------------------------------------------------------- |
| 100  | NOT_GZIP          | Not gzip-compressed                                                 |
| 101  | DOUBLE_GZIPPED    | Gzip-compressed twice                                               |
| 102  | UTF8_BOM          | UTF-8 BOM present                                                   |
| 103  | UTF16_ENCODING    | UTF-16 input                                                        |
| 104  | CRLF_LINE_ENDINGS | Reserved. No health helper emits it                                  |
| 105  | BINARY_CONTENT    | Null bytes in text                                                  |
| 106  | BAD_FASTQ_SHAPE   | Invalid FASTQ shape                                                 |
| 107  | BAD_FASTA_SHAPE   | Invalid FASTA shape                                                 |
| 108  | UNREADABLE        | Present input cannot be read as a regular file                      |
| 109  | INCOMPLETE_GZIP   | Truncated gzip stream. Reported only by depth checks.                |
| 110  | MISSING_INPUT     | Required input is missing                                           |
| 111  | MISSING_DATABASE  | Required database is missing                                        |
| 127  | COMMAND_NOT_FOUND | A command was not found: the step's program or a command it invoked |

Use gzip_health, text_health, fastq_health, and fasta_health, then pass a returned name to die.
In Bash, capture the error name and check the helper's exit status.

```bash
err=$(fastq_health "$path") || die "$err"
```

In Python, R, and C++, check the return value.

| Language | Call                                                                     |
| -------- | ------------------------------------------------------------------------ |
| Python   | `err = fastq_health(path)` then `if err: die(err)`                        |
| R        | `err <- fastq_health(path)` then `if (!is.null(err)) die(err)`            |
| C++      | `auto err = flowrs::fastq_health(path)` then `if (!err.empty()) log.die(err)` |

Without a record count, FASTQ and FASTA checks inspect the start of the file. Pass a count to inspect
records more deeply. A file that ends before the requested count is healthy. An incomplete record
is not.

## Outputs and scatter

Give each result one producer. Write the exact path declared in `outputs` below `OUT_DIR` for a
scalar step or `ITEM_OUT` for a scattered step. FlowRs removes these paths before each execution
attempt, recursively removing declared directories. Retries repeat this cleanup, which discards
partial outputs from the prior attempt. FlowRs checks that declared paths exist after exit 0. Check
any stronger promise in the producing script, such as a required report column or a nonempty file
when zero records would be an error. A final failed attempt can leave partial files at declared
paths, so downstream steps should rely on step success rather than path existence alone. Treat
upstream outputs as read-only. Editing a hard-linked file in place changes the shared cache data.
Copy a file to a separate path before editing it, and write downstream results to their own paths.

Read each scattered item's columns from the JSON object at `FLOWRS_ITEM_FILE`. Source fields
are top-level strings, including serialized JSON text for nested values. FlowRs supplies
`id`, `index` (zero-based integer), and `key` even if the source uses those names. Use
`FLOWRS_ITEM_ID` to label results and `ITEM_OUT` to locate them.
Every step over the same item shares that directory, so give each producer a distinct result path.

For a gather, load the JSON object at `FLOWRS_GATHER_MANIFEST` and iterate its `items` array.
Each entry gives the producer `step`, item `id`, `index`, `item_out` directory, and `status_file`.
Join `item_out` with the producer's documented output name. The manifest describes expected
instances before work starts. Read the `steps[step].items` list at `status_file` and match the
item's `id` to check the recorded outcome before consuming a result. Every `status_file` points
to the current run's `status.json`. A gather counts each producer item in its trigger rule.
An `all_done` gather should handle failed items even when they produced no files.

One `items` entry has this shape:

```json
{
  "step": "measure",
  "id": "S2",
  "index": 0,
  "item_out": "/work/items/samples/S2",
  "status_file": "/work/status.json"
}
```

Treat `item_out` and `status_file` as authoritative paths. In `status_file`, find the matching item
under `steps[step].items` before reading its result. Both `completed` and `cached` items have
successful outputs that a gather can consume. For an `all_done` partial summary, skip failed items
or emit a failure row according to the README contract. A successful gather does not change the
run's failed status when a producer item failed.
