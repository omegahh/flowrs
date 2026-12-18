# Manifest contract

Use the bundled schema for field names, required fields, and TOML value shapes. Run
`flowrs check PIPELINE_DIR --json` to check names, paths, graph edges, and parameter rules
together. [Manifest schema](../assets/manifest-v1.json)

| Authoring decision                                              | Sections                                                                                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Describe the pipeline and choose which input files affect reuse | [Pipeline](#pipeline), [Tracked input files](#tracked-input-files)                                                                          |
| Declare dependencies, outputs, retry policy, and per-item work  | [Steps](#steps), [Defaults](#defaults), [Collections](#collections)                                                                         |
| Expose runner choices and express their limits                  | [Parameters](#parameters), [Parameter names](#parameter-names), [Detectors](#detectors), [Profiles](#profiles), [Constraints](#constraints) |
| Name failures and react to run events                           | [Errors](#errors), [Hooks](#hooks)                                                                                                          |
| Describe the execution environment or see the tables together   | [Requirements and groups](#requirements-and-groups), [Complete example](#complete-example)                                                  |

Declare at least one step. Pipeline and step names must be nonempty and cannot contain path
separators or `..`. A name cannot be `.` either. Step `exec` paths resolve under `steps/`, detector
filenames under `bin/`, and hook filenames under `hooks/`. Put pipeline-owned helpers in `lib/`
or `bin/`. Leave the generated `stdlib/` directory to FlowRs.

## Pipeline

```toml
[pipeline]
name = "rnaseq"
version = "1.2.0"
description = "RNA-seq quantification"
author = "Team"
min_threads = 4
detector_timeout = 60
```

- `name` and `version` are required strings.
- `detector_timeout` is the per-detector timeout in seconds. It defaults to 60 and must be positive.
- `min_threads` is the minimum run budget. It is an optional non-negative integer.
- `description`, `author`, and `license` are metadata.
- `[pipeline.requires]` is advisory. FlowRs does not install or check dependencies during a run.

### Tracked input files

```toml
[pipeline.input]
include = ["samples.tsv", "data/**/*.txt"]
```

Omit this table to fingerprint the whole input tree. Use `include` when you can name the files
under `-i` that influence the result. In this example, track both the table and the data files
its rows reference. Changing a file outside the selected set can leave a cached result looking
current. If a computation depends on whether a directory exists or is empty, keep whole-tree
tracking.

Use a nonempty list of patterns relative to the input directory. Patterns cannot contain empty,
`.` or `..` path components. `*` matches within one path component and a whole `**` component
matches zero or more components. The matcher treats `?`, brackets, and `${INPUT_DIR}` literally.
FlowRs fingerprints matching files using their paths, sizes, and modification times. A
regular-file symlink also contributes its target spelling and resolved file metadata.

A run reports `input_include_no_match` if the combined patterns select zero trackable files.
Matching `samples.tsv` alone can satisfy that check even when all referenced data files are
missing. Describe required files, their formats and relationships in the pipeline README's
`## Inputs` section. Have the consuming step check those assumptions before using the data.
`flowrs inspect PIPELINE_DIR -i INPUT_DIR` counts each file under its first matching pattern so
you can compare the report with the documented input contract. Add `--json` for machine-readable
fingerprint totals, per-pattern counts, untracked files, and ignored symlinks.

## Steps

```toml
[steps.align]
exec = "align.sh"
label = "Align reads"
depends_on = ["trim"]
threads = "auto"
threads_weight = 2
timeout = 3600
retries = 2
retry_delay = 30
trigger_rule = "all_success"
allow_failure = false
outputs = ["${OUT_DIR}/aligned.bam"]
cache = true
cache_key = ["reference"]
teardown = false
```

- `exec` names a relative file under `steps/`. Nested paths are allowed. Each slash-separated
  segment must be nonempty, cannot be `.`, and cannot contain `..` or a backslash. `label` is
  required and appears in command output and `status.json`.
- Use `depends_on` for a scalar prerequisite or to pair two scattered steps on the same item
  of one collection. A scalar consumer of scattered results uses `gather`.
- `threads` is `"auto"` or an integer of at least 1. Omit it for `"auto"`. Fixed counts above the
  run budget are reduced to that budget. Scripts must use the supplied `THREADS` allocation.
- `threads_weight` is a positive integer for an auto step. Omit it for weight 1. It cannot be used
  with a fixed `threads` value.
- Set `timeout` in positive whole seconds. `retry_delay` accepts zero or more seconds, and
  `retries` accepts 0 through 10. Step-level values override `[defaults]`.
- Choose `trigger_rule` for the conditions under which a step can run. Set `allow_failure = true`
  on the step itself when its failure is acceptable. See [Trigger rules and optional work](#trigger-rules-and-optional-work).
- `outputs` is optional unless `cache = true`, which requires at least one output. Scalar outputs
  must be below `${OUT_DIR}`. Scattered outputs must be below `${ITEM_OUT}`. Paths under
  `${TMP_DIR}` or `${ITEM_TMP}` cannot be declared outputs, and an output root cannot itself be an
  output. `${INPUT_DIR}` is forbidden, and scalar steps do not have `${ITEM_OUT}`.
- Distinct scalar steps cannot declare overlapping paths under `${OUT_DIR}`. Scattered steps over
  the same collection cannot declare overlapping paths under `${ITEM_OUT}`. One uncached step may
  declare overlapping paths of its own. A cached step cannot declare overlapping outputs because
  the cache processes each declared path independently.
- Use a literal suffix below the root variable, with no additional variables or `.` or `..`
  components. FlowRs reserves `status.json`, `.flowrs-run`, `.flowrs-cache`, `logs`, `tmp`,
  `items`, `collections`, and `gather` as the first component below `${OUT_DIR}`.
- Before each execution attempt, FlowRs removes every declared output path. It removes a declared
  directory recursively, including its contents. This clears prior results at those paths when a
  step runs again, and each retry clears partial results from the preceding attempt. Paths outside
  the declarations remain unless they are inside a declared directory. A final failed attempt can
  leave partial files at declared paths. A declared output missing after exit 0 changes the step
  result to exit 120.
- `teardown = true` runs the step after every non-teardown execution settles, whether those steps
  succeed or fail. Dependencies and trigger rules apply among teardown steps. Dependencies cannot
  connect teardown and non-teardown steps. Teardown is not allowed with cache or scatter and does
  not start after cancellation or a setup failure.
- `gather` lists each scattered step name once. It waits for the named scattered batches and provides
  `FLOWRS_GATHER_MANIFEST`. Keep the gather and its producers in the main DAG, and select every
  producer when selecting the gather. Do not repeat a gathered step in depends_on or combine
  gather with scatter.
- `scatter` is a collection name or `{ collection = "NAME" }`. The step runs once per collection item.
- Enable `cache = true` for reusable results on an `all_success` step. A cache hit restores the
  declared outputs and skips the executable, including any side effects it would have performed.
  List each result-affecting parameter in the `cache_key` of every cached step whose outputs it
  affects. When an uncached producer feeds a cached consumer, declare relevant parameters on the
  cached consumer. Cache keys accept any declared parameter and use its resolved value. A path
  parameter contributes its path string. For reference data outside `-i` whose
  contents may change in place, track a supplied dataset version alongside the path, or leave
  affected computations uncached.

### Trigger rules and optional work

A step waits for all upstream executions to settle. A gather counts each item individually. Roots
can run under every rule. A cache hit, a resume skip, and a `-k` skip each count as success. A
step filtered out by its own trigger counts as neither success nor failure.

| `trigger_rule`          | Condition                                                       |
| ----------------------- | --------------------------------------------------------------- |
| `all_success` (default) | Every upstream execution succeeded                              |
| `all_done`              | Every upstream execution finished, including failures and skips |
| `one_success`           | At least one upstream execution succeeded                       |
| `one_failed`            | At least one upstream execution failed                          |
| `all_failed`            | Every upstream execution failed                                 |

`allow_failure` defaults to false. A required step's failure fails the run even if a
`one_failed` step completes successfully. Set `allow_failure = true` on an optional step, including a
teardown step or a step with scattered items. Each failed execution still counts as a failure
for dependents, can trigger `on_error`, and keeps its failed row. Independent work can continue.
Check failed rows before reading any partial outputs. Cancellation still stops the run.

## Defaults

```toml
[defaults]
retries = 1
retry_delay = 5
timeout = 600
```

Apply these to steps that do not set the corresponding value. No other default field is
valid.

## Parameters

```toml
[params.quality]
type = "integer"
default = 20
description = "Minimum base quality"
min = 0
max = 60
exclusive_min = 0
exclusive_max = 100
increment = 5
group = "quality"
readonly = false
enum = [10, 20, 30]
detector = "detect_quality.sh"
```

- `type` is required and must be `integer`, `number`, `string`, or `boolean`.
- `default` is the base fallback. A detector, profile default, or resume baseline can also supply
  the value. Use `-p` or `-c` only when no other tier supplies it. There is no `required = true`
  field.
- `description` is display text. `group` is UI metadata and must name an existing `[groups.NAME]`.
- `min` and `max` are inclusive numeric bounds. `exclusive_min` and `exclusive_max` are strict
  numeric bounds. Numeric bounds are invalid on strings and booleans. Integer bounds preserve all
  64 bits, and fractional bounds admit the integers inside the interval. `increment` applies only
  to integer and number parameters. It requires an effective `min` anchor, and values must be
  spaced from that minimum. Integer increments and anchors must be whole numbers. `exclusive_min`
  does not change the increment anchor. Values and bounds must be finite, and the effective domain
  must contain a representable value.
- A value constrained by `increment` must equal `min + n * increment` for a non-negative integer
  `n`, and satisfy every inclusive and exclusive bound. Defaults follow the same rule. Every enum
  must contain at least one value within the effective bounds in every reachable profile, even when
  no increment is declared. If `increment` is declared, that value must also lie on its sequence.
  Empty enums are rejected.
- Number increment alignment tolerates floating-point rounding at the scale of the value and
  anchor, capped at one millionth of the increment. Integer alignment is exact. Inclusive and
  exclusive bounds and enum membership use no tolerance.
- Use TOML literals of the declared type for defaults and enum members. For an integer, write
  `enum = [10, 20]`. Quoted digits are strings.
- `readonly = true` refuses explicit `-p` and `-c` overrides. Supply a default in every reachable
  profile, either inherited from the base or declared by the profile.
- `detector` names a script under `bin/`. A detector cannot be combined with `readonly` or declared
  inside a profile override.

Supply a flat `.toml` file with `-c`. Put each string, integer, finite number, or boolean directly
at the top level. Omit `[params]`, arrays, and nested tables. Use each name once, including
case variants. Repeated `-p` assignments use the last value and override the file. Preserve
whitespace in CLI string values. NUL is invalid in any parameter string. Check unknown names,
readonly assignments, types, and decidable bounds
before detectors run, including parameters with profile overrides.

In inspect JSON, each parameter's `effective` array lists its required flag, default, interval
endpoints (including whether they are exclusive), increment, and `increment_anchor` for every
reachable profile. Use these compiled views to determine requiredness and effective ranges.

The inspect JSON manifest projection also includes `input.include`, collection declarations with
their `source`, `id_column`, and optional `format`, and nonempty `requires` lists for tools and
Python or R packages. `inspect -i INPUT_DIR --json` returns input reconciliation instead of this
manifest projection.

### Parameter names

Declare a parameter for a choice the pipeline owns, such as `[params.min_quality]`. Give its
type and any meaningful default or bounds in the manifest. Scripts share the resolved
`MIN_QUALITY` value.
Supply input and work directories with `-i` and `-w`, the task id with `-t`, and the run thread
budget with `-@`. In scripts read `INPUT_DIR`, `OUT_DIR`, and the unit's granted `THREADS`
directly. Declarations such as `[params.input_dir]` and `[params.threads]` collide with those
names even in lowercase.

Names must match `[A-Za-z_][A-Za-z0-9_]*`. FlowRs compares names case-insensitively, exports
them in uppercase, and reserves the following names and prefixes.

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
resolution. Steps receive all resolved parameters as uppercase environment variables.
Detectors and `on_start` hooks share a snapshot of values settled before detection and
independent of profile selection. See [Detectors](#detectors) and [Hooks](stdlib.md#hooks)
for parameter availability at each phase.

For writable parameters, use the first available source in this order.

```text
-p > -c > saved value on --resume > detector > profile default > base default > unset
```

On `--resume`, check saved values for still-declared writable parameters against the current
type and selected profile. Values originally supplied by detectors or defaults also carry over.
Replace an invalid saved value with `-p` or `-c`. Otherwise FlowRs exits 64 without falling back
to a detector or default. Readonly parameters reject explicit overrides, ignore saved values,
and use current manifest defaults, including profile overrides. They cannot have detectors.

An unset parameter makes the run fail with exit 64.
Missing parameters independent of detection and profile selection are reported together before
detection. FlowRs checks any remaining missing values after detection and profile selection.

### Detectors

A detector receives -i INPUT_DIR -o OUT_DIR and the unit environment with a fixed snapshot of
validated, profile-independent parameters. These come from explicit overrides, a resume baseline,
or defaults without detectors. Readonly values come from current manifest defaults. Parameters
with profile overrides and unsupplied detector-backed parameters are absent, even if they have
fallback defaults. Inherited values for absent parameter names are removed. Do not depend on
another detector's answers: all detectors receive the same snapshot.
Use the standard-library `report_param` helper to emit each timestamped `[FLOWRS:PARAM] NAME=value`
line on stderr. Do not construct the tag manually. One script can answer for several parameters and
runs once for the parameters needing detection. Explicit or resumed values bypass
detection for those parameters. The script may still run for other parameters that share it.
FlowRs trims whitespace around each reported value before type conversion and preserves whitespace
inside it. Report one-line values.

An omitted answer warns and uses the base default if one exists. Without a default, resolution fails.
Nonzero exits, timeouts, and duplicate or invalid answers for requested parameters fail even when
a default exists. FlowRs ignores answers for supplied or resumed parameters. Malformed reports
and answers for parameters not naming the script warn and are ignored. See the
[reporting helpers](stdlib.md) and [detector records](status-json.md).

### Profiles

When profiles are needed, put them on at most one parameter. Give string and numeric selectors an
enum. A boolean selector already has the closed domain `true` and `false`.

Avoid the reserved parameter field names `default`, `description`, `detector`, `enum`, `exclusive_max`,
`exclusive_min`, `group`, `increment`, `max`, `min`, `profiles`, `readonly`, and `type` when naming
profiles. Matching is case-sensitive. For `reserved_profile_name`, rename the profile in the
selector and all override tables. Keep the selector values unchanged.

```toml
[params.read_type]
type = "string"
enum = ["single", "paired"]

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

If the prior run used `read_type=single` and saved `min_len=35`, changing only the selector
to `paired` on resume keeps `35`. Adding `min = 50` to the paired profile would make that
resume exit 64. To apply `75` to unfinished or new work, pass both values.

```bash
flowrs run ./demo -i input -w work --resume -p read_type=paired -p min_len=75
```

Start a [fresh run](running.md#resume) if the change should also affect completed work.

Profile member values must partition the whole domain exactly once. Arrays list individual values,
including for numeric selectors: [100, 150] means those two values, not an interval. A profile
override may set only default, min, max, exclusive_min, exclusive_max, and increment.

Do not put a profile override on the parameter that selects the profile or on a parameter with a
detector. Reject members excluded by the selector's bounds or increment and profiles with no legal
members. With profiles, base tables are inheritance sources rather than another execution window.
Resolve the selector first. If it is missing, report it before applying dependent defaults.

## Errors

```toml
[[errors]]
code = "NO_INPUT_DATA"
exit_code = 20
category = "input"
message = "No input data found"
retryable = false
```

- `code` must be nonempty, use only `A-Z`, `0-9`, and underscore, and be unique. It cannot match a
  FlowRs built-in error name.
- exit_code must be unique and in 1..=63.
- category is a free-form label.
- `message` is static text. Do not add runtime placeholders.
- For a declared error, `retryable` defaults to false. Set it to true to use the step’s `retries`
  budget. Reportable built-ins and undeclared process exits also use this budget. Changing exit
  codes does not reset the count. Timeouts (124), signal exits (129–192), and missing declared
  outputs after exit 0 stop immediately. A direct process exit 120 uses the retry budget.
- help_url is optional.

Report an error from a script by its code, not its number. A matching on_error.CODE hook may
react to it.

## Hooks

```toml
[pipeline.hooks]
on_start = ["announce.sh"]
on_success = ["publish.sh"]
on_failure = ["notify.sh"]
on_error.NO_INPUT_DATA = ["notify-missing-input.sh"]
```

Use bare filenames resolved under `hooks/`. Accepted keys are `on_start`, `on_success`,
`on_failure`, and `on_error.CODE`. Timing and outcome variables per phase are defined in
[Hooks](stdlib.md#hooks). `on_start` runs before detection. `on_success` runs after a successful run,
including runs with allowed failures. `on_failure` runs after a failed or cancelled run, and
`on_error.CODE` runs on the first terminal failure with that code after its retries finish. Hooks run
side effects such as notifications, audit records, metrics, or external cleanup. They do not
participate in step dependencies, slices, or the thread budget, and a hook failure does not fail
the run. The hook should exit nonzero when its operation fails. FlowRs captures its output,
records exit 0 as completed and a nonzero exit as failed, and reports a warning. A hook that
catches a failure and returns 0 is recorded as completed. Use a regular or teardown step when
the work must produce pipeline inputs or its failure must fail the run. Cancellation does not start
a new `on_error` hook.

Each `on_error.CODE` list runs once on that code's first occurrence per invocation, including a
resumed invocation. A step that fails to launch has no resolved code and triggers no error hook.
For a resolved step failure, the hook is queued after retries finish. Use it to report the
terminal failure. Its scripts run in list order, and lists run one at a time outside the step
budget. Repeated failures do not rerun a list, even when a hook fails, times out, is missing, or
cannot launch. Each error code has its own list, and `status.json` still records every failed item.
FlowRs finishes hook lists already queued when cancellation starts. Each script gets a five-minute
timeout when it starts.

## Collections

```toml
[collections.samples]
source = "${INPUT_DIR}/samples.tsv"
id_column = "sample_id"
format = "tsv"
```

Provide the collection file before the run starts. Set `format` to `tsv` or `json`, or omit it
to infer it from a `.tsv`, `.txt`, `.tab`, or `.json` extension. Set it explicitly for other or
extensionless sources. TSV needs unique nonempty headers and rows of matching width.
JSON needs an array of objects with unique keys at every nesting level. Supply at least one item.
`id_column` selects its id, which must be nonempty, unique within the collection, and free of NUL.
Give the collection a valid single path component. Use the item id as data and `ITEM_OUT` as the
item's filesystem location.

Use an absolute source or a path relative to `INPUT_DIR`. Only a leading `${INPUT_DIR}` expands.
Other variables are rejected during manifest validation.

Scatter a step with `scatter = "samples"`. Item executions receive `ITEM_OUT`, `ITEM_TMP`, the item
index and id, and a metadata file. Steps over the same item share `ITEM_OUT`. Each step-item
execution has its own `ITEM_TMP`, which is removed with `TMP_DIR`. Items launch in collection-file
order. A gather step names scattered steps in `gather = ["align"]` and waits for those batches.
An item failure does not stop other items from running. Unless the run is cancelled, item executions
report their own outcomes.

## Constraints

```toml
[[constraints]]
when = "QUALITY > 50"
require = "MODE == paired"
message = "High quality requires paired mode"
```

Use one comparison per expression with a parameter on the left and a literal on the right.
Use `==`, `!=`, `>`, `<`, `>=`, or `<=`. Strings and booleans support only `==` and `!=`.
Required and detected parameters may participate. Write numbers in decimal without digit
separators, such as `1000` or `0.5`. Use `true` or `false` for booleans. Strings may be bare
or quoted. For a string containing spaces, use opposite quote styles for the expression and
the literal, as in `when = 'REPORT_TITLE == "Final Draft"'`.

Run `flowrs check` to validate rules for each reachable profile and legal selector value. FlowRs
holds declared defaults fixed and checks whether each rule can be satisfied. It also checks
all rules together when every referenced parameter has a boolean or enum domain with at most
4,096 combinations in total. The joint search allows writable parameters to vary and keeps
readonly parameters at their effective defaults. Open domains, including numeric ranges
without an enum, skip that search. Exit 78 identifies rules that cannot be satisfied. Review
their domains and defaults.

During a run, FlowRs checks the complete parameter assignment. Use the reported violations and
related rules to diagnose these values. A failed assignment can have alternatives even when
several rules are involved. Exit 64 applies when a value referenced by a failed rule came from
the CLI, config, or resume. Exit 78 applies when the failed rules involve only defaults or
detection. Number comparison literals preserve IEEE semantics for `NaN` and infinity. Parameter
values must be finite.

## Requirements and groups

```toml
[pipeline.requires]
tools = ["samtools", "bwa"]
python = ["numpy", "pysam"]
r = ["ggplot2"]

[groups.quality]
description = "Quality filtering"
order = 1
```

List tool executables and the Python import or R package names the scripts use. For example, the
Python import name for the Biopython distribution is `Bio`. Use `flowrs inspect PIPELINE
--check-environment` to check availability. The runner provides the software. Record any required
versions and setup instructions in the pipeline README. Groups organize parameters for display,
and `order` defaults to 0.

## Complete example

```toml
[pipeline]
name = "sample-qc"
version = "1.0.0"
description = "Check and summarize sample files"
min_threads = 2

[pipeline.hooks]
on_failure = ["notify.sh"]

[pipeline.requires]
tools = ["samtools"]

[collections.samples]
source = "${INPUT_DIR}/samples.tsv"
id_column = "sample"
format = "tsv"

[params.min_quality]
type = "integer"
default = 20
min = 0
max = 60

[[errors]]
code = "NO_READS"
exit_code = 20
category = "input"
message = "No reads found"

[steps.align]
exec = "align.sh"
label = "Align samples"
scatter = "samples"
threads = "auto"
outputs = ["${ITEM_OUT}/aligned.bam"]

[steps.summarize]
exec = "summarize.sh"
label = "Summarize alignments"
gather = ["align"]
threads = 1
outputs = ["${OUT_DIR}/summary.tsv"]
```
