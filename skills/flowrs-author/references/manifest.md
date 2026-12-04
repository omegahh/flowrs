# Manifest Contract

Use the bundled schema for field names, required fields, and TOML value shapes. Run
`flowrs compile PIPELINE_DIR --json` to check names, paths, graph edges, and parameter rules
together. [Manifest schema](../assets/manifest-v1.json)

| Authoring decision | Sections |
| --- | --- |
| Describe the pipeline and choose which input files affect reuse | [Pipeline](#pipeline), [Tracked input files](#tracked-input-files) |
| Declare dependencies, outputs, retry policy, and per-item work | [Steps](#steps), [Defaults](#defaults), [Collections](#collections) |
| Expose runner choices and express their limits | [Parameters](#parameters), [Parameter names](#parameter-names), [Detectors](#detectors), [Profiles](#profiles), [Constraints](#constraints) |
| Name failures and react to run events | [Errors](#errors), [Hooks](#hooks) |
| Describe the execution environment or see the tables together | [Requirements and groups](#requirements-and-groups), [Complete example](#complete-example) |

Declare at least one step. Give pipelines and steps nonempty names free of path separators and
`..` sequences. A single `.` is also invalid. Step `exec` paths resolve under `steps/`, detector
filenames under `bin/`, and hook filenames under `hooks/`. Put pipeline-owned helpers in `lib/`
or `bin/` and leave the generated `stdlib/` to FlowRs.

## Pipeline

```toml
[pipeline]
name = "rnaseq"
version = "1.2.0"
description = "RNA-seq quantification"
author = "Team"
license = "internal"
min_threads = 4
detector_timeout = 60
```

- name and version are strings and are required.
- detector_timeout is a positive integer in seconds per detector and defaults to 60.
- min_threads is the minimum run budget; it is an optional non-negative integer.
- description, author, and license are metadata.
- [pipeline.requires] is advisory and does not install or check anything during run.

### Tracked input files

```toml
[pipeline.input]
include = ["samples.tsv", "data/**/*.txt"]
```

Omit this table to fingerprint the whole input tree. Use `include` when you can name the files
under `-i` that influence the result. For the example, track both the table and the data files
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
you can compare the report with the documented input contract.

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
outputs = ["${OUT_DIR}/aligned.bam"]
cache = false
cache_key = ["reference"]
teardown = false
```

- exec names a relative file under steps/. Nested paths are allowed; each /-separated segment
  must be nonempty, not ., and without backslashes or .. sequences. label is required and is
  shown in output and status.json.
- Use `depends_on` for a scalar prerequisite or to pair two scattered steps on the same item
  of one collection. A scalar consumer of scattered results uses `gather`.
- threads is "auto" or an integer of at least 1. Omit it for "auto". Fixed counts above the
  run budget are reduced to that budget; scripts must use the supplied THREADS allocation.
- threads_weight is a positive integer for an auto step; omit it for weight 1. Reject it with a
  fixed threads value.
- Set `timeout` in positive whole seconds. `retry_delay` accepts zero or more seconds and
  `retries` accepts 0 through 10. Step values override `[defaults]`.
- A one_failed or all_failed step takes responsibility for its direct depends_on failures
  when it completes or fails. A teardown one_failed or all_failed step can handle direct teardown
  dependencies in the same way. The phases cannot handle each other's failures. A failed handler
  contributes its own failure; it needs handling too. Skipped, cached, and cancelled handlers do
  not count. Other trigger rules and gather-only edges never handle failures. Keep failed step
  records when the top-level run completes.
- trigger_rule defaults to all_success. Accepted values are all_success, all_failed, all_done,
  one_success, one_failed, none_failed, none_failed_min_one_success, and none_skipped.
- outputs is optional unless cache = true, when at least one output is required. Scalar outputs
  must be below ${OUT_DIR}; scattered outputs must be below ${ITEM_OUT}. Temporary paths under
  ${TMP_DIR} or ${ITEM_TMP} cannot be declared outputs; the output root itself is not an output.
  ${INPUT_DIR} is forbidden, and a scalar step has no ${ITEM_OUT}.
  Distinct scalar steps cannot declare overlapping paths under ${OUT_DIR}; scattered steps over the
  same collection cannot overlap under ${ITEM_OUT}. One uncached step may declare overlapping paths
  of its own. A cached step cannot declare overlapping outputs because cache transport processes
  each declared path independently.
  Use a literal suffix below the root variable, free of additional variables and `.` or `..`
  components. FlowRs reserves `status.json`, `.flowrs-run`, `.flowrs-cache`, `logs`, `tmp`,
  `items`, `collections`, and `gather` as the first component below `${OUT_DIR}`.
  A declared output missing after exit 0 changes the step result to exit 120.
- teardown = true runs the step in a post-DAG phase after every main execution settles, whether
  the main phase succeeds or fails. Dependencies and trigger rules apply within the post-DAG phase.
  Cross-phase dependency edges are refused. Teardown is not allowed with cache or scatter and does
  not start after cancellation or a setup failure.
- gather is a list of scattered step names. It waits for the named scattered batches and provides
  FLOWRS_GATHER_MANIFEST. Dependency edges cannot cross the main/post-DAG boundary. Do not repeat
  a gathered step in depends_on or combine gather with scatter.
- scatter is a collection name or { collection = "NAME" }. It runs once per collection item.
- Enable `cache = true` for reusable results on an `all_success` step. A hit restores the
  declared outputs and skips the executable, including any side effects it would have performed.
  List each result-affecting parameter in the `cache_key` of the step that reads it, including an
  uncached producer feeding a cached consumer. Downstream identities incorporate upstream keys.
  Cached steps accept only mutable parameter names as keys. A path parameter keys the path
  string. For reference data outside `-i` whose contents may change in place, track a supplied
  dataset version alongside the path, or leave affected computations uncached.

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

- type is required and is one of integer, number, string, or boolean.
- default is the base fallback. Without one, a detector, profile default, or resume baseline can
  still supply the value. Require -p or -c only when no other tier supplies it; there is no
  required = true field.
- description is display text. group is UI metadata and must name an existing [groups.NAME].
- min and max are inclusive numeric bounds. exclusive_min and exclusive_max are strict numeric
  bounds. Numeric bounds are invalid on strings and booleans. Integer bounds preserve all 64 bits;
  fractional bounds admit the integers inside the interval. increment applies only to integer and number params, requires an effective min anchor,
  and values must be spaced from that min. Integer increments and anchors must be whole numbers.
  exclusive_min does not move the increment anchor. Values and bounds must be finite, and the
  effective domain must contain a representable value.
- A value constrained by increment must equal min + n * increment for a non-negative integer n
  and satisfy every inclusive and exclusive bound. Defaults follow the same rule. Every enum must
  contain at least one value within the effective bounds in every reachable profile, even without
  increment. If increment is declared, that value must also lie on its sequence. Empty enums are
  rejected.
- Number increment alignment tolerates floating-point rounding at the value and anchor's scale,
  capped at one millionth of the increment. Integer alignment is exact; inclusive and exclusive
  bounds and enum membership use no tolerance.
- Use TOML literals of the declared type for defaults and enum members. For an integer, write
  `enum = [10, 20]`. Quoted digits are strings.
- readonly = true refuses explicit -p and -c overrides. Supply a default in every reachable
  profile, either inherited from the base or declared by the profile.
- detector names one file under bin/. A detector and readonly cannot be combined. A detector
  inside a profile override is invalid.

Reject duplicate config names, including case variants and exact duplicate JSON keys. Repeated -p
assignments use the last value; -p wins over config. Preserve CLI string whitespace. NUL is invalid
in any parameter string. Check unknown names, readonly assignments, types, and decidable bounds
before detectors run, including parameters with profile overrides.

Inspect's parameter effective array contains each reachable profile's required flag, default,
interval endpoints (value and exclusive), increment, and increment_anchor. Use these compiled
views to determine requiredness and effective ranges.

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
  `R_LIBS_USER`, `R_PROFILE_USER`, `BASH_ENV`, `EXIT_CODE`, `FAILED_STEP`, `ERROR_CODE`,
  `CANCELLED`, and `CANCELLED_BY`.
- Host and language variables: `PATH`, `HOME`, `USER`, `SHELL`, `PWD`, `OLDPWD`, `TMPDIR`, `LANG`,
  `TZ`, `TERM`, `HOSTNAME`, `PYTHONHOME`, `R_LIBS`, `R_HOME`, `LD_LIBRARY_PATH`,
  `DYLD_LIBRARY_PATH`, and `LIBRARY_PATH`.
- Prefix families: every name beginning with `LC_` or `XDG_`.

Only values supplied by `-p`, `-c`, resume data, detectors, or manifest defaults enter parameter
resolution. FlowRs exports the resolved values to unit processes.

Resolve values in this order, highest first:

```text
readonly gate > -p > config > compatible resume > detected > profile default > base default > unset
```

On resume, recorded values sit below explicit overrides and above detection. Readonly parameters
refuse explicit overrides and resolve from the current manifest's defaults, ignoring the recorded
value. A readonly parameter cannot have a detector. A value at unset makes the run fail with exit 64.
Missing parameters independent of detection and profile selection are reported together before
detection; remaining missing values are checked after detection and profile selection.

### Detectors

A detector receives -i INPUT_DIR -o OUT_DIR and the unit environment with a fixed snapshot of
validated, profile-independent parameters. These come from explicit overrides, a resume baseline,
or defaults without detectors; readonly values come from current manifest defaults. Parameters
with profile overrides and unsupplied detector-backed parameters are absent, even if they have
fallback defaults. Inherited values for absent parameter names are removed. Do not depend on
another detector's answers: all detectors receive the same snapshot.
Use the standard-library `report_param` helper to emit each timestamped `[FLOWRS:PARAM] NAME=value`
line on stderr. Do not construct the tag manually. One script can answer for several parameters and
runs once for the parameters needing detection. Explicit or resumed values bypass
detection for those parameters; the script may still run for other parameters sharing it.
FlowRs trims whitespace around each reported value before type conversion and preserves whitespace
inside it. Report one-line values.

An omitted answer warns and uses the base default if one exists; otherwise resolution fails.
Nonzero exits, timeouts, duplicate answers, and invalid values fail even when a default exists.
Answers for parameters not naming the script warn and are ignored. See the
[reporting helpers](stdlib.md) and [detector records](status-json.md).

### Profiles

When profiles are needed, put them on at most one parameter. Give string and numeric selectors an
enum; a boolean selector already has the closed domain true and false.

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

Profile member values must partition the whole domain exactly once. Arrays list individual values,
including for numeric selectors: [100, 150] means those two values, not an interval. A profile
override may set only default, min, max, exclusive_min, exclusive_max, and increment.

Do not put a profile override on the parameter that selects the profile or on a parameter with a
detector. Reject members excluded by the selector's bounds or increment and profiles with no legal
members. With profiles, base tables are inheritance sources rather than another execution window.
Resolve the selector first; if missing, report it before applying dependent defaults.

## Errors

```toml
[[errors]]
code = "NO_INPUT_DATA"
exit_code = 20
category = "input"
message = "No input data found"
retryable = false
max_retries = 0
help_url = "https://example.invalid/no-input"
```

- code is non-empty and uses only A-Z, 0-9, and underscore; it must be unique and cannot be an
  engine built-in name.
- exit_code must be unique and in 1..=63.
- category is a free-form label.
- message is static text; do not add runtime placeholders.
- retryable defaults to false and stops retries for this declared error. When true, max_retries
  overrides the step retry count for this code, counting all retries already used by the step.
  Changing exit codes does not reset the count. Timeouts, signal exits, and missing declared
  outputs are not retried.
- help_url is optional.

Report an error from a script by its code, not its number. A matching on_error.CODE hook may
react to it.

## Hooks

```toml
[pipeline.hooks]
on_start = ["announce.sh"]
on_success = ["publish.sh"]
on_failure = ["notify.sh"]
on_error.NO_INPUT_DATA = ["repair-input.sh"]
```

Use bare filenames resolved under hooks/. Accepted keys are on_start, on_success, on_failure,
and on_error.CODE. Hooks are lifecycle scripts for side effects such as notifications, audit
records, metrics, or external cleanup. They do not participate in the DAG, slices, or thread budget,
and a hook failure does not fail the run. The hook owns its operation and should exit nonzero when
it fails. FlowRs launches the hook, captures its output, records exit 0 as completed and a nonzero
exit as failed, and reports a warning. A wrapper that catches an internal error and returns 0 is
recorded as completed. Use a regular or teardown step when the work must produce pipeline inputs or
its failure must fail the run. Cancellation does not trigger a new on_error hook.

Each on_error.CODE list runs once on that code's first occurrence per invocation, including a
resumed invocation. Its scripts run in list order, and error batches run one at a time outside the
step budget. Repeated failures do not retry a batch, even when a hook fails, times out, is missing,
or cannot launch. Distinct codes get separate batches; status.json still records every failed item.
The run waits for admitted batches, including those queued before cancellation. Each script gets
its five-minute timeout when it starts.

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

Use an absolute source or a path relative to INPUT_DIR. Only a leading `${INPUT_DIR}` expands;
other variables are refused during manifest validation.

Scatter a step with scatter = "samples". Item executions receive ITEM_OUT, ITEM_TMP, item index,
id, and a metadata file. ITEM_OUT is shared by steps over an item; ITEM_TMP is unique to each
step-item execution and is removed with TMP_DIR. Launch order is collection-file order. A gather step names scattered steps in
gather = ["align"] and waits for the named scattered batches.

## Constraints

```toml
[[constraints]]
when = "QUALITY > 50"
require = "MODE == paired"
message = "High quality requires paired mode"
```

Use one comparison per expression. Supported operators are ==, !=, >, <, >=, and <=. The left
side of `when` and `require` names a parameter; the right side is a literal. Strings and booleans
support only == and !=. Required and detected parameters may participate. Compilation checks each
constraint in every reachable profile and selector value, keeping declared defaults fixed and
allowing parameters without defaults to take any value in their effective domains. If no assignment
can satisfy a constraint, compilation exits 78. Fix the constraint, bounds, or conflicting defaults
named in the diagnostic; changing -p values cannot make those defaults work. Constraints that can
be satisfied are checked again against the complete run assignment.

If `when` holds and `require` fails, exit 64 applies when either referenced value came from CLI,
config, or resume. Exit 78 applies when both came from defaults or detection. Number constraint
literals preserve IEEE NaN and infinity comparisons; parameter values must still be finite.

## Requirements And Groups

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

## Complete Example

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
