# Script environment

Steps, detectors, and hooks receive paths and logging helpers from FlowRs. The detailed helper
reference ships in a scaffold as `stdlib/CONTRACT.md`.

## Unit variables

| Variable | Meaning |
| --- | --- |
| `INPUT_DIR` | Input directory from `-i` |
| `WORK_DIR` | Work directory from `-w`, shared by task IDs and the cache |
| `OUT_DIR` | Run output directory, including the task id when supplied |
| `TMP_DIR` | Scratch; cleanup is attempted on handled exit unless `--keep-tmp` was supplied |
| `LOG_DIR` | Run log directory |
| `FLOWRS_PIPELINE_NAME` | Pipeline name from `[pipeline].name` |
| `FLOWRS_PIPELINE_VERSION` | Pipeline version from `[pipeline].version` |
| `FLOWRS_UNIT` | Unit name, such as `align`, `detectors/probe`, or `hooks/on_failure/notify` |
| `FLOWRS_UNIT_KIND` | `step`, `detector`, or `hook` |
| `THREADS` | Thread allocation for this execution; hooks receive `1` |
| `FLOWRS_VERBOSITY` | Console verbosity, `0` to `3` |
| `FLOWRS_ERROR_MAP` | JSON mapping declared and reportable built-in error names to exit codes |

Ordinary inherited variables pass through to child processes. FlowRs replaces its own runtime
values for the current run and unit. Conditional variables such as `TASKID` and the item variables
are absent when they do not apply. `PATH` puts the pipeline's `bin/` first and keeps the inherited
path after it. Python and R search paths similarly put pipeline libraries before inherited paths.

The pipeline name and version are available before parameter resolution, including in detectors and
`on_start` hooks. FlowRs uses the manifest values, replacing any inherited environment values. A
Bash script can include them in a report with `"${FLOWRS_PIPELINE_NAME} ${FLOWRS_PIPELINE_VERSION}"`.

FlowRs exports resolved parameters as uppercase environment variables. For example,
`[params.min_quality]` becomes `MIN_QUALITY`. Inherited variables do not supply parameter values.
FlowRs resolves them from `-p`/`-c`, resume data, detector answers, and manifest defaults. Parameter
names that collide with runtime, system, or language variables are rejected.

Before detection, FlowRs prepares a parameter snapshot. It includes parameters without profile
overrides when their values come from `-p`/`-c`, a resume baseline, or a default with no detector.
Readonly parameters use the defaults in the current manifest. FlowRs checks types, enums, bounds,
and readonly rules before exporting values. Every detector receives the same snapshot, even when
detectors start at different times.

Before detectors run, FlowRs reports together any missing parameters that do not depend on detection
or profile selection. Parameters with profile overrides are absent from the snapshot. So are
unsupplied parameters with detectors, even when they have a fallback default. FlowRs removes
inherited values for every declared parameter before applying the snapshot, so an unresolved
parameter cannot be filled by the caller's environment. Detector answers are not passed to other
detectors. Final resolution selects the profile and checks any remaining required values and
cross-parameter constraints.

`on_start` runs before detection and receives the same snapshot. Parameters that need detector
answers or profile selection are absent. `on_error` sees parameters according to when the failure
happens. A detector failure happens before final resolution, so the hook receives the snapshot. A
step failure happens after resolution, so the hook receives the complete parameter set. If parameter
preparation fails, `on_start` and `on_failure` receive no parameters.

FlowRs saves resolved parameter values in `status.json.params`.
The matching `param_origins` map records where each value came from, and `warnings` retains
non-fatal resume and cache findings for this run. A step row includes its work-directory-relative
`log` path when it ran, plus its cache key, hit status, and identity details when caching applies.
Cached and skipped rows have no process log path.

## Hook scope and outcome

Use hooks for lifecycle side effects such as notifications, audit records, metrics, or external
cleanup. Make a hook exit nonzero when its operation fails. FlowRs launches it, captures stdout and
stderr, records exit 0 as `completed` and a nonzero exit as `failed`, then reports a warning. Hook
failures do not change the pipeline result. A wrapper that catches an internal error and returns 0 is
recorded as completed. Use a regular or teardown step when work must produce pipeline inputs or its
failure must fail the run.

Pass `THREADS` to tools that support a thread option. Native pools such as OpenMP, BLAS,
NumExpr, Rayon, and Polars receive limits matching this value at startup. Multiple worker
processes must divide the allocation among themselves.

## Conditionally present

These engine variables are absent when they do not apply.

| Variable | Present when |
| --- | --- |
| `TASKID` | `-t` was supplied |
| `ITEM_OUT` | This is an item execution of a scattered step; shared by steps over that item |
| `ITEM_TMP` | This is an item execution of a scattered step; scratch unique to this step and item |
| `FLOWRS_COLLECTION` | This step scatters; identifies the collection |
| `FLOWRS_ITEM_ID` | This step scatters; holds the original item id |
| `FLOWRS_ITEM_INDEX` | This step scatters; holds its zero-based collection position |
| `FLOWRS_ITEM_FILE` | This step scatters; points to JSON item metadata |
| `FLOWRS_GATHER_MANIFEST` | This step gathers; points to the JSON manifest of gathered instances |

Use `${TASKID:-}` in Bash when the task id is optional. Read item data from
`FLOWRS_ITEM_FILE`, and build item output paths from `ITEM_OUT` rather than the item id. FlowRs
creates `ITEM_OUT` and `ITEM_TMP` before each scattered step-item execution. Use `ITEM_TMP` for
scratch unique to that step and item. It is inside `TMP_DIR` and follows the same cleanup policy.

## Paths and language setup

Scripts start in the directory from which `flowrs` was launched. Use the supplied directories for
input, output, and scratch paths instead of relying on the current working directory.

For `.sh` and `.bash`, FlowRs runs `bash`. For `.py`, it runs `python3`. For `.R` and `.r`,
it runs `Rscript`. These names resolve through the unit's `PATH`. Options in an interpreted
file's shebang are ignored. Other files are launched directly and need executable permission.
An executable script launched directly also needs a working shebang. `flowrs check` checks
file presence and may report missing direct programs as buildable when a `Makefile` exists.
Verify permissions, interpreter availability, and actual launch with a fixture run.

In the manifest, declare scalar outputs below `${OUT_DIR}` and scattered outputs below `${ITEM_OUT}`.
The directory itself is not an output. `TMP_DIR` and `ITEM_TMP` hold temporary files, so they cannot
be declared outputs. Before each execution attempt, FlowRs removes declared output paths and
recursively removes declared directories. Retries clear outputs from the prior attempt. A final
failed attempt can leave partial files at declared paths. Every cached step must declare at least
one output. FlowRs rejects unknown or additional variables,
reserved first path segments under `OUT_DIR`, and `.` or `..` path components. Distinct scalar steps
cannot overlap under `${OUT_DIR}`; distinct scattered steps over the same collection cannot overlap
under `${ITEM_OUT}`. One uncached step may declare overlapping paths of its own, but a cached step's
outputs must not overlap because cache transport processes each declaration independently.
See the [step reference](manifest-reference.md#stepsname--the-unit-of-work).

The pipeline's `bin/` precedes the existing `PATH`. Python's module path includes
`stdlib/python/` and non-empty `lib/python/`; R's library path includes the corresponding
R directories. Existing search paths are preserved.

Bash loads the shipped helpers through `BASH_ENV` when the file exists. R startup loads them
through `R_PROFILE_USER` when present, unless startup options disable it. Python scripts import
`flowrs`; C++ steps include `flowrs.hpp` at build time. See the [standard library guide](stdlib.md).

## Logs

Log paths vary by unit.

- Scalar steps write to `logs/<step>.log`.
- Scattered steps write to `logs/<step>/<item-key>.log`.
- Detectors write to `logs/detectors/<script-stem>.log`.
- Hooks write to `logs/hooks/<phase>/<script-stem>.log`.

Log filenames omit script extensions. Logs capture stdout and stderr, including stdlib debug and
trace messages that may be hidden from the console. Use `-v` to show debug messages or `-vv` to show
trace messages there.

These paths show the usual spelling. In admitted names, FlowRs maps characters outside ASCII
letters, digits, `.`, `_`, and `-` to underscores in log path components. Item IDs are mapped to
safe item keys before they appear in scattered log paths. Manifest validation rejects declarations
that collide after the mapping.

Step rows in `status.json` carry their log paths relative to the supplied `WORK_DIR`, so readers can
locate the corresponding files without reconstructing the path from the step name. A named task's
path includes its task ID, such as `task001/logs/count/west.log`; without `-t`, it begins with
`logs/`. A row gets a `log` field when execution starts. Cached and skipped rows omit it.

Stdout and stderr can interleave, so use one stream when diagnostic order matters. FlowRs writes
both streams to the unit log and scans at most the first 64 KiB of each stderr line for tags and
failure excerpts. The complete line remains in the log, but an oversized line is not interpreted as
a detector claim. If FlowRs cannot write or flush a unit log, the unit fails with an engine I/O error
after its child process is drained.

See [Read the result](getting-started.md#read-the-result) for the run files.
