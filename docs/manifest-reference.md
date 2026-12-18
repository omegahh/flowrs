# Manifest reference

A pipeline directory contains `manifest.toml` and its scripts. The manifest tells FlowRs what to run,
which inputs and parameters it needs, and where to expect results.
Use the [JSON schema](../schema/manifest-v1.json) for editor support. Run `flowrs check DIR` to
check field types, dependencies, and manifest rules. FlowRs rejects unknown fields.

Every manifest needs `[pipeline]` and at least one `[steps.<name>]` section. Other sections are optional.

### `[pipeline]` - identity

```toml
[pipeline]
name = "rnaseq"
version = "1.2.0"
description = "RNA-seq quantification"
author = "Genomics Core"
license = "MIT"
min_threads = 4
detector_timeout = 60
```

| Field                              | Meaning                                                                 |
| ---------------------------------- | ----------------------------------------------------------------------- |
| `name`, `version`                  | Required strings; version is author-assigned                            |
| `description`, `author`, `license` | Descriptive metadata                                                    |
| `min_threads`                      | Minimum run budget; supplies the default when declared                  |
| `detector_timeout`                 | Seconds per detector execution; default 60                              |
| `hooks`, `requires`                | Lifecycle scripts and advisory environment requirements; see below      |

### `[pipeline.input]` - tracked input files

```toml
[pipeline.input]
include = ["data/**", "runs/*/result.bin", "samples.tsv"]
```

When omitted, the whole input tree contributes to the fingerprint. When present, `include` must
contain at least one pattern, and only matching files contribute. `*` matches any bytes within one
path component. `**` is a whole path component that matches zero or more components. Patterns match
relative paths using `/` and cannot contain empty, `.` or `..` path components. `?` and
regular-expression syntax are not supported. Directories are traversed but not fingerprinted, so
steps must not depend on directory existence, emptiness, or listing order.

FlowRs traverses the tree to find candidate files and skips unmatched files before adding their
metadata to the fingerprint. A run fails with `input_include_no_match` when the union matches no
trackable files. Run `flowrs inspect PIPELINE -i INPUT_DIR` to compare
the declaration with a real input tree. Add `--json` for structured fingerprint totals, per-pattern
counts, untracked files, and ignored symlinks. This reconciliation result has a separate JSON shape
from the manifest projection. Reads outside the declared set can produce stale cache hits.
Document layout and symlink assumptions in the pipeline's `README.md`, and list result-affecting
parameter values outside `-i` in the `cache_key` of every cached step whose outputs they affect.
When an uncached producer's output feeds a cached descendant, declare the relevant parameter on the
cached descendant.

The manifest requires string values for `[pipeline].name` and `[pipeline].version`. Manifest
validation does not apply path-segment rules to those metadata values. `flowrs create` and explicit
registry names have separate path-safety validation. Step and collection names must be non-empty.
They cannot be `.`, contain a path separator, or contain `..`. Step `exec` paths are relative to
`steps/`. Each `/`-separated part follows the same rule. Detector and hook paths must be bare
filenames with the same restrictions.

Put shared code and supporting assets in `lib/`, `bin/`, or `hooks/`. FlowRs supplies `stdlib/`.
Large reference datasets are usually managed separately and passed through path parameters.

<a id="stepsname--the-unit-of-work"></a>

### `[steps.<name>]` - the unit of work

```toml
[steps.align]
exec = "align.sh"
label = "Align reads"
depends_on = ["trim"]
scatter = "samples"
threads = 4
timeout = 3600
retries = 2
retry_delay = 30
trigger_rule = "all_success"
allow_failure = false
outputs = ["${ITEM_OUT}/aligned.bam"]
```

| Field            | Meaning                                                                    |
| ---------------- | -------------------------------------------------------------------------- |
| `exec`, `label`  | Required executable path relative to `steps/` and human-readable label     |
| `depends_on`     | Prerequisite step names                                                    |
| `scatter`        | Collection name; run once per item                                         |
| `gather`         | Scattered step names whose batches must finish. List each name once.        |
| `threads`        | Positive fixed count, limited to the run budget, or `"auto"` (default)     |
| `threads_weight` | Positive relative share for auto allocations; default 1                    |
| `timeout`        | Seconds before termination with `TIMEOUT` (124); unset means no timeout    |
| `retries`        | Additional attempts after failure; default 0, maximum 10                   |
| `retry_delay`    | Seconds between attempts; default 0                                        |
| `trigger_rule`   | [Upstream outcome condition](dependencies.md#trigger-rules), default `all_success` |
| `allow_failure`  | Allow this step to fail while the run succeeds. Defaults to false. |
| `teardown`       | Run after regular steps finish; default false                  |
| `outputs`        | Paths checked for existence after exit 0                                   |
| `cache`          | Reuse declared results across runs. Defaults to false. Requires a main step with `all_success` and declared outputs. |
| `cache_key`      | Names of declared parameters whose resolved values affect this step's results. Requires `cache = true` |

Use `depends_on` for scalar prerequisites or dependencies paired within one collection. A scalar step
that consumes a scattered step lists it in `gather`, not in `depends_on`. Dependencies cannot cross
between regular work and the teardown phase. Teardown steps may depend on other teardown steps, and
their trigger rules apply within that phase. Teardown steps cannot cache or scatter. A step cannot
both scatter and gather.

```toml
[steps.summarize]
exec = "summarize.sh"
label = "Summarize alignments"
gather = ["align"]
outputs = ["${OUT_DIR}/summary.tsv"]
```

Declare the files or directories FlowRs should check after a step succeeds. A declared path must be
below `${OUT_DIR}` for a scalar step or below `${ITEM_OUT}` for a scattered step. The root itself is
not an output. Temporary paths under `${TMP_DIR}` or `${ITEM_TMP}` cannot be declared outputs.
Before every execution attempt, FlowRs removes each declared output path. A declared directory is
removed recursively. Retries repeat the cleanup, so partial outputs from the preceding attempt are
discarded. A final failed attempt can leave partial files at declared paths. Files outside declared
paths remain unless they are inside a declared output directory.

FlowRs rejects `${INPUT_DIR}`, unknown or additional variables, reserved first path segments under
`${OUT_DIR}`, and `.` or `..` components. Distinct scalar steps cannot declare overlapping paths
under `${OUT_DIR}`. All steps over one item share `${ITEM_OUT}`, so distinct steps over the same
collection cannot declare overlapping item paths. One uncached step may declare overlapping paths
of its own. A cached step cannot declare overlapping outputs because cache transport processes each
declared path independently. Every cached step must declare at least one output so FlowRs knows what
to restore on a cache hit.

See [Dependencies and parallelism](dependencies.md) for trigger rules, thread allocations,
scatter/gather, and teardown, and [Caching](running.md#caching) for reuse limits.

### `[collections.<name>]` - items for scatter

```toml
[collections.samples]
source = "${INPUT_DIR}/samples.tsv"
id_column = "sample_id"
format = "tsv"
```

Set both `source` and `id_column`. `source` can be an absolute path or a path relative to the input
directory. If it uses `${INPUT_DIR}`, that variable must come first. `id_column` names the TSV column
or JSON key that holds each item id. `format` is optional. Set it to `"tsv"` or `"json"`, or let
FlowRs select TSV for `.tsv`, `.txt`, and `.tab` extensions or JSON for `.json`. Set `format`
explicitly when the source has another or no extension.

TSV files need a header and the same number of columns in every row. JSON files need an array of
objects. Each item id must be present, non-empty, and unique, and the collection must contain at
least one item. Treat ids as data, not path names. Use `ITEM_OUT` to write item results and read
source fields from `FLOWRS_ITEM_FILE`.

### `[defaults]` - step fallbacks

```toml
[defaults]
timeout = 7200
retries = 1
retry_delay = 30
```

These are the three supported fields. A step's own value overrides its fallback.

### `[params.<name>]` - run configuration

```toml
[params.min_quality]
type = "integer"
default = 20
description = "Minimum base quality"
min = 0
max = 60
increment = 5
group = "quality"
readonly = false
enum = [10, 20, 30]
```

| Field                            | Meaning                                                        |
| -------------------------------- | -------------------------------------------------------------- |
| `type`                           | Required: `string`, `integer`, `number`, or `boolean`          |
| `default`                        | Base fallback value                                            |
| `description`                    | Text shown by inspect                                          |
| `min`, `max`                     | Inclusive numeric bounds                                       |
| `exclusive_min`, `exclusive_max` | Strict numeric bounds                                          |
| `increment`                      | Numeric spacing from `min`; requires an effective `min` anchor |
| `enum`                           | Typed list of permitted values                                 |
| `group`                          | Name of a declared parameter group                             |
| `readonly`                       | Refuse explicit `-p`/`-c` overrides; default false             |
| `detector`                       | Filename under `bin/` that computes a default                  |
| `profiles`                       | Categories selected by this parameter's value                  |
| Profile sub-tables               | Category-specific default and numeric bounds                   |

Numeric bounds apply only to `integer` and `number` parameters. Integer bounds retain all 64 bits,
and fractional bounds admit the integers inside their interval. Values and bounds must be finite.
An open interval must contain at least one representable value. `min` remains the increment anchor,
even when `exclusive_min` sets a higher lower bound.

Bounds, increments, and enums apply together. An increment requires `min`. For integer parameters,
both the increment and its `min` anchor must be whole numbers. A value with an increment must equal
`min + n * increment` for a non-negative integer `n`. Defaults follow the same rules. Every enum
must be nonempty, and every member must satisfy the effective constraints in each reachable
profile.

Number increment alignment allows floating-point rounding based on the value and anchor, up to one
millionth of the increment. Integer alignment is exact. This tolerance never relaxes bounds or enum
membership.

#### Parameter names

Names must match `[A-Za-z_][A-Za-z0-9_]*`: start with an ASCII letter or underscore, then use only
ASCII letters, digits, or underscores. Names are case-insensitive and scripts receive them in
uppercase. FlowRs rejects these names after converting them to uppercase:

- Runtime and hook variables: `INPUT_DIR`, `OUT_DIR`, `TMP_DIR`, `LOG_DIR`, `WORK_DIR`, `TASKID`,
  `FLOWRS_PIPELINE_NAME`, `FLOWRS_PIPELINE_VERSION`, `FLOWRS_UNIT`, `FLOWRS_UNIT_KIND`,
  `FLOWRS_VERBOSITY`, `FLOWRS_ERROR_MAP`, `THREADS`, `OMP_NUM_THREADS`, `OMP_THREAD_LIMIT`,
  `OPENBLAS_NUM_THREADS`, `MKL_NUM_THREADS`, `BLIS_NUM_THREADS`, `VECLIB_MAXIMUM_THREADS`,
  `NUMEXPR_NUM_THREADS`, `NUMEXPR_MAX_THREADS`, `RAYON_NUM_THREADS`, `POLARS_MAX_THREADS`,
  `OMP_DYNAMIC`, `MKL_DYNAMIC`, `FLOWRS_COLLECTION`, `FLOWRS_ITEM_ID`, `FLOWRS_ITEM_INDEX`,
  `FLOWRS_ITEM_FILE`, `ITEM_OUT`, `ITEM_TMP`, `FLOWRS_GATHER_MANIFEST`, `PYTHONPATH`,
  `R_LIBS_USER`, `R_PROFILE_USER`, `BASH_ENV`, `FLOWRS_STDLIB_VERSION`, `EXIT_CODE`, `FAILED_STEP`, `ERROR_CODE`,
  `CANCELLED`, and `CANCELLED_BY`.
- Host and language variables: `PATH`, `HOME`, `USER`, `SHELL`, `PWD`, `OLDPWD`, `TMPDIR`, `LANG`,
  `TZ`, `TERM`, `HOSTNAME`, `PYTHONHOME`, `R_LIBS`, `R_HOME`, `LD_LIBRARY_PATH`,
  `DYLD_LIBRARY_PATH`, and `LIBRARY_PATH`.
- Prefix families: every name beginning with `LC_` or `XDG_`.

Only values supplied by `-p`, `-c`, resume data, detectors, or manifest defaults enter parameter
resolution. FlowRs exports the resolved values to unit processes.

For writable parameters, the first available source wins in this order.

```text
-p > -c > saved value on --resume > detector > profile default > base default > unset
```

On `--resume`, FlowRs reuses the saved value of each still-declared writable parameter, even
when a detector or default originally supplied it. FlowRs checks the winning value against
the current type and the selected profile's rules. An invalid saved value causes exit 64
unless you replace it with `-p` or `-c`. FlowRs does not fall back to a new default in that case.
Readonly parameters reject explicit overrides, ignore saved values, and use the current
manifest's defaults, including profile overrides. They cannot have detectors.

<a id="required-parameters"></a>

Every declared parameter needs a value before steps start. If no default, detector, profile default,
or resume baseline can provide one, pass it with `-p KEY=VALUE` or `-c FILE`.

FlowRs checks for missing values in two passes. Before detectors run, it reports all missing values
that do not depend on detection or profile selection. After detection and profile selection, it
reports any remaining missing values. Both checks exit 64. A missing profile selector is reported
before FlowRs uses any defaults that depend on it.

FlowRs also rejects unknown names, readonly overrides, invalid types, and domain violations it can
check without detector results before running detectors. There is no `required = true` field.

Use `-c settings.toml` for flat, top-level assignments. Use the lowercase `.toml` extension.
Each value must be a string, integer, finite number, or boolean. For example, a pipeline
declaring these three parameters can read this file directly.

```toml
min_quality = 20
label = "first pass"
verbose_output = false
```

Omit table headers such as `[params]`. Nested values, arrays, dates, duplicate names (including
case variants such as `X` and `x`), and invalid file extensions fail with exit 64.
Repeated `-p` assignments use the last value and override the file. FlowRs preserves whitespace
in CLI strings. Parameter strings cannot contain NUL.

<a id="detector--a-computed-default"></a>

Use `flowrs inspect` to review the manifest without re-reading TOML. Its JSON projection includes
`input.include`, the declared `collections` with their `source`, `id_column`, and optional `format`,
and nonempty `requires` lists for tools and Python or R packages. The `parameters` entries show
whether a value is required and which values it accepts. Each parameter's `effective` array
contains one entry for each reachable profile, or one entry without `profile` when there are no
profiles. Each entry can include `required`, `default`, `lower` and `upper` endpoints with
`exclusive` flags, and an increment with its anchor. Optional fields are omitted when they do not
apply. `flowrs inspect PIPELINE -i INPUT_DIR --json` returns the separate input reconciliation
result rather than this manifest projection.

Each step includes `cache: true` when result reuse is enabled. A nonempty `cache_key` is valid only
when `cache = true`.

### `detector` - a computed default

```toml
[params.read_length]
type = "integer"
detector = "probe_reads.sh"
default = 150
```

FlowRs runs the detector with `-i INPUT_DIR -o OUT_DIR` and the unit environment. The parameter
snapshot includes supplied or resumed values for parameters without profile overrides, plus defaults
for parameters that have no detector or profile override. Parameters with profile overrides are
absent, as are unsupplied values that have detectors.

Every detector receives the same parameter snapshot. A value reported by one detector is not passed
to another. See the [script environment](runtime-contract.md#unit-variables) for more about the
snapshot.

Use your script language's standard-library `report_param` helper to report a value to stderr. It
adds the required timestamp. Do not construct the tagged line manually. In Bash:

```bash
report_param READ_LENGTH 250
# emits a timestamped [FLOWRS:PARAM] READ_LENGTH=250 line
```

FlowRs trims whitespace around a detector's reported value before type conversion and preserves
whitespace inside it. Detector values must fit on one line because the report protocol is
line-oriented.

FlowRs skips detection for a parameter that already has a supplied or resumed value. If other
parameters still need the same script, FlowRs runs it once and ignores any answers for those
already supplied or resumed. Report each parameter that names the script once. FlowRs warns and
ignores malformed reports and answers for unrelated or undeclared parameters.
FlowRs retains one report per parameter naming the script plus eight extra reports in emission
order. If a script exceeds this total, FlowRs warns and only logs subsequent reports.

If the script exits successfully without a requested answer, FlowRs warns and uses the parameter's
base default if one exists. Without a default, resolution fails. A duplicate or invalid answer for a
requested parameter, a nonzero exit, or a timeout fails the run even with a default. Set
`detector_timeout` in `[pipeline]` to change the per-script limit (60 seconds by default).

Detector logs are under `logs/detectors/`. `status.json.detectors` groups successful detected values
by script, but it is not a full execution history. A silent or failed detector may have no entry, so
check its log and the run failure. Final resolved values are in `status.json.params`.

### `profiles` - category-specific defaults

At most one parameter can select profiles. A string or numeric selector needs an enum to define its
categories. A boolean selector has two categories, `true` and `false`. Every category member must
satisfy the selector's bounds and increment, and every profile must contain a legal member. The
mapping must include each legal selector value exactly once.

Profile names share a table with parameter fields. FlowRs reserves the case-sensitive names
`default`, `description`, `detector`, `enum`, `exclusive_max`, `exclusive_min`, `group`, `increment`,
`max`, `min`, `profiles`, `readonly`, and `type` even when no overrides are present.
For example, use `standard` for a profile name and keep `default` for the value it supplies.

Profile values inherit fields from the base declaration. When profiles exist, the base declaration
is not an additional profile. Defaults must satisfy the constraints of every profile where they can
apply. FlowRs checks a default's literal type even when a profile override replaces it.

```toml
[params.read_type]
type = "string"
enum = ["single", "paired"]
default = "single"

[params.read_type.profiles]
single = ["single"]
paired = ["paired"]

[params.min_len]
type = "integer"
default = 50

[params.min_len.single]
default = 35

[params.min_len.paired]
default = 75
```

Suppose a run used `read_type=single` and saved the default `min_len=35`. Resuming with
`-p read_type=paired` alone keeps `35`. If the paired profile also sets `min = 50`, that
resume exits 64. To use `75` for unfinished or newly added work, override both values.

```bash
flowrs run ./demo -i input -w work --resume -p read_type=paired -p min_len=75
```

If the change should also affect completed work, start a [fresh run](running.md#resume).

List individual values in each selector category, including for numeric selectors. Profile
overrides may set `default`, `min`, `max`, `exclusive_min`, `exclusive_max`, or `increment`.
Do not put profile overrides on the selector or on a parameter with a detector. Readonly parameters
may have profile overrides.

<a id="errors--failures-the-pipeline-can-name"></a>

### `[[errors]]` - named failures

```toml
[[errors]]
code = "NO_INPUT_DATA"
exit_code = 20
category = "input"
message = "No input data found"
retryable = false
help_url = "https://example.org/help/no-input"
```

Set `code`, `exit_code`, `category`, and `message` on every error. Codes use uppercase ASCII
letters, digits, and underscores. Codes and exit codes must be unique, and declared exit codes must
be from 1 to 63. Do not reuse a FlowRs-reserved name. Reportable built-ins can be passed to `die`
without a declaration, while engine-reserved names are not available through `die`. `category`
and `message` describe the error. The message does not support placeholders.

Report a named failure with `die NO_INPUT_DATA "details"`. FlowRs records the error definition
and the process exit code in the step row. That code becomes the run's exit code if this failure
determines the [run outcome](running.md#run-outcome-and-exit-code). A process can also exit
with an undeclared code. Check the step record to distinguish that from an engine failure.

For an error declared in `[[errors]]`, `retryable` defaults to `false` and the step stops immediately.
Set it to `true` to use the step's `retries` budget. Reportable built-ins and undeclared process
exits also use that budget. Timeouts (124), signal exits (129–192), and missing declared outputs
after exit 0 stop the step immediately. A process returning 120 directly uses the retry budget.
Changing exit codes does not reset the count. `help_url` is optional. See [Exit codes](exit-codes.md).

In `status.json`, `resolved_error.retryable` describes whether the failure can use the retry
budget. It stays true even when the budget is zero or exhausted. Check `attempts` to see how many
times the step actually ran. FlowRs omits this field for a single attempt.

<a id="pipelinehooks--lifecycle-scripts"></a>

### `[pipeline.hooks]` - lifecycle scripts

```toml
[pipeline.hooks]
on_start = ["start.sh"]
on_success = ["success.sh"]
on_failure = ["failure.sh"]
on_error.NO_INPUT_DATA = ["no-input.sh"]
```

Hook names resolve under `hooks/`. As with steps, a file extension selects the interpreter. Use
hooks for side effects such as notifications, audit records, metrics, or external cleanup. Hooks run
outside the DAG. Steps do not wait for a hook, and hook output cannot be a step dependency. Use a
regular or teardown step when the work must produce pipeline inputs or its failure must fail the run.

Make each hook exit nonzero when its operation fails. FlowRs launches the hook, captures its output,
records exit 0 as `completed` and a nonzero exit as `failed`, and reports a warning. Hook failures do
not change the run outcome. A wrapper that catches an internal error and returns 0 is recorded as
completed.

| Hook            | When it starts                                                                                     |
| --------------- | -------------------------------------------------------------------------------------------------- |
| `on_start`      | After pipeline loading, before detection                                                           |
| `on_success`    | When the run succeeds, including runs with allowed failures                                                            |
| `on_failure`    | After failure or handled cancellation, once the lifecycle has started                              |
| `on_error.CODE` | Once per run on the first terminal step or detector failure with that code, excluding cancellation |

Hooks run asynchronously, so do not use `on_start` to prepare files that steps need. FlowRs waits
for started hooks before reporting the final result. Each script has a five-minute timeout. Early
refusals before `on_start`, such as a package-access failure, do not fire hooks.

Each `on_error.CODE` list runs at most once per invocation, including a resumed invocation. Its
scripts run in list order. Batches for different error codes run one at a time, outside the step
thread budget. A repeated failure with the same code does not launch another batch, even if a hook
fails, times out, is missing, or cannot launch. Each distinct code gets its own batch. All instance
failures remain in `status.json`. Allowed failures with a resolved code still trigger
`on_error.CODE` after retries. If the operating system refuses to launch a step, its row
has an `error` message and no resolved code, so no `on_error` hook fires for that failure.
Only a failed run triggers `on_failure`. The run waits for admitted batches, including batches
queued before cancellation. A script's timeout starts when it begins to run.

Hooks receive the engine path variables. Their parameters and outcome variables depend on when they run.

- `on_start` and detectors receive the pre-detection parameter snapshot. Values that depend on
  detector answers or profile selection are absent.
- `on_success` receives the complete resolved parameters and `EXIT_CODE=0`.
- `on_error` runs when a failure occurs. A detector failure happens before final resolution, so its
  hook receives the pre-detection snapshot. A step failure happens after resolution, so its hook
  receives the complete parameter set. `on_error` also receives `ERROR_CODE`.
- `on_failure` receives `EXIT_CODE` when known and `FAILED_STEP` when applicable. Cancellation adds
  `CANCELLED=1` and `CANCELLED_BY`, which is a signal number or `LEASE_LOSS`.

Outcome variables from other phases are absent.

`on_error` can name declared errors, reportable built-ins such as `MISSING_INPUT` and
`COMMAND_NOT_FOUND`, or engine-reserved outcomes such as `TIMEOUT`, `MISSING_OUTPUT`,
`NOT_EXECUTABLE`, `UNKNOWN_ERROR`, and signal errors. Hooks receive
`THREADS=1`; keep them lightweight. Logs are under `logs/hooks/`; outcomes appear in
`status.json.lifecycle_hooks`. Process launch failures warn without a record; a missing script
is recorded as skipped. A hook's side effect is not guaranteed.

Use a regular step to gate the run or a [teardown step](dependencies.md#teardown-steps) for
side-effect work whose failure must fail the run.

### `[pipeline.requires]` - environment notes

```toml
[pipeline.requires]
tools = ["samtools", "bwa"]
python = ["numpy", "pysam"]
r = ["ggplot2"]
```

These entries only describe the environment. They do not install packages, and `flowrs run` does
not check them. On the execution machine, run `flowrs inspect PIPELINE --check-environment` to check
the listed requirements. Python entries are import names, not distribution names, and FlowRs checks
them with `python3`.

For pipeline directories, checking ELF dependencies requires `readelf` and `ldconfig` on `PATH`.
These checks find direct and transitive libraries, but do not check symbols or versions. FlowRs
supports `$ORIGIN` paths. It does not expand `$LIB` or `$PLATFORM`.

### `[[constraints]]` - rules across parameters

```toml
[[constraints]]
when = "QUALITY > 50"
require = "MODE == paired"
message = "High quality requires paired mode"
```

Write each expression with a parameter on the left and a literal on the right. The supported
operators are `==`, `!=`, `>`, `<`, `>=`, and `<=`. Strings and booleans support only `==` and `!=`.
Required and detected parameters may appear in constraints.

During manifest validation, FlowRs checks each rule in every reachable profile and for every legal
selector value. It holds declared defaults fixed and lets parameters without defaults range over
their allowed values. For example, if `X` is restricted to 1–2, the rule `X > 0` requiring `Y < 5`
cannot work with a default of 10 for `Y`. A rule that cannot be satisfied fails `flowrs check` with
exit 78.

FlowRs checks whether all rules can be satisfied together when every referenced parameter has a
boolean or enum domain and there are at most 4,096 combinations. This search allows writable
parameters to vary and keeps readonly parameters at their effective defaults. It skips open
domains, including integers and numbers defined by bounds without an enum. A search that finds
no satisfying assignment fails `flowrs check` with exit 78 and names the conflicting rules.
Outside this limit, a successful check guarantees only that each rule passed its own check.

At run time, FlowRs checks all rules against the complete parameter assignment. When `when` is
true and `require` is false, the diagnostic lists the violations and other applicable rules
connected through shared parameters. A runtime violation describes the resolved assignment.
Other legal assignments may still work.

Exit 64 applies when a value referenced by a failed rule came from the CLI, config, or resume.
Exit 78 applies when the failed rules involve only values from defaults or detection. Numeric
comparison literals follow IEEE semantics for `NaN` and infinity. Parameter values must be finite.

### `[groups.<name>]` - parameter grouping

```toml
[groups.quality]
description = "Quality filtering"
order = 1
```

`description` is required; `order` defaults to 0. Groups are presentation metadata.
