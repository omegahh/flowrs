# Exit codes

| Code          | Meaning                                                                |
| ------------- | ---------------------------------------------------------------------- |
| `0`           | Run succeeded; executed successful steps passed declared-output checks |
| `1-63`        | Author-declared errors                                                 |
| `64`          | Invalid invocation or supplied parameter                               |
| `65`          | Malformed or corrupt input/package                                     |
| `70`          | Runtime or internal failure                                            |
| `77`          | Customer identity or client MAC policy is rejected                     |
| `78`          | Invalid manifest                                                       |
| `79`          | No usable release grant or token                                       |
| `80`          | A protected-release run lost its active server lease                   |
| `100–119`     | Reserved for reportable input built-ins; 100–111 are assigned          |
| `120`         | `MISSING_OUTPUT`: a step exited 0 with a declared output missing       |
| `121`         | `CACHE_INPUT_CHANGED`: conflicting shared-cache replacement detected   |
| `124`         | `TIMEOUT`                                                              |
| `126`         | Command found but not executable                                       |
| `127`         | `COMMAND_NOT_FOUND`, a reportable built-in                              |
| `128+N`       | Signal termination, including signal-cancelled runs                    |

Codes 120–126 are engine-reserved and are not reportable through `die`. Code 127 is reportable.
Code 128 is the reserved signal base, and actual signal exits begin at 129.

CLI argument-parser errors exit 64. User-skipped or filtered steps get no fresh output check.
A successful run does not guarantee that every step's outputs exist. See
[Resume](running.md#resume) for the full rules on retaining completed work.

Missing or invalid client settings for a protected release exit 64. This includes the server URL,
CA certificate, and customer identity file. Customer identity or machine-policy refusals exit 77.
A missing, expired, or unavailable grant or token exits 79. A wrong endpoint, server failure, or
invalid server response exits 70. Internal server errors include a correlation ID. Give the ID and
request details to the server operator.

If a protected-release run loses its active server lease, FlowRs stops the run and exits 80 unless
an earlier required step failure determines the result. `status.json` records
`stop_cause: "LEASE_LOSS"` and the renewal failure details.

For a protected release, send access failures to its publisher with the package version and exact
error. For a code 65 package-integrity failure, download the package again from its publisher.
Contact the publisher if the error continues.

When a step's process exit determines the run outcome, FlowRs passes its code through unchanged,
even outside the author band. A step that exits 77 can look like a customer authorization failure.
Check the step row in `status.json`. With `allow_failure = true`, the row records the process exit
code and the run can still succeed.

If the operating system refuses to start a step, FlowRs records `failed` with an `error` message.
There is no process `exit_code` or `resolved_error`, and no `on_error` hook fires for that failure.
Read the row's `error` and FlowRs stderr. For example, a direct program without execute permission
can cause the run to exit 70. With `allow_failure = true`, the same launch failure can appear in
a run that exits 0.

## Reportable built-in codes

These names can be passed to `die` without an `[[errors]]` declaration. They are included in
`FLOWRS_ERROR_MAP` and cannot be redeclared.

| Code | Name                | Meaning                                         |
| ---- | ------------------- | ----------------------------------------------- |
| 100  | `NOT_GZIP`          | Not gzip-compressed                             |
| 101  | `DOUBLE_GZIPPED`    | Compressed twice                                |
| 102  | `UTF8_BOM`          | UTF-8 byte-order mark                           |
| 103  | `UTF16_ENCODING`    | UTF-16 input                                    |
| 104  | `CRLF_LINE_ENDINGS` | Reserved; health helpers do not emit it         |
| 105  | `BINARY_CONTENT`    | Null bytes in text                              |
| 106  | `BAD_FASTQ_SHAPE`   | Invalid FASTQ shape                             |
| 107  | `BAD_FASTA_SHAPE`   | Invalid FASTA shape                             |
| 108  | `UNREADABLE`        | Present input cannot be read as a regular file  |
| 109  | `INCOMPLETE_GZIP`   | Truncated gzip encountered during a depth check |
| 110  | `MISSING_INPUT`     | A required input is missing                     |
| 111  | `MISSING_DATABASE`  | A required database is missing                  |
| 127  | `COMMAND_NOT_FOUND` | A command was not found: the step's program or a command it invoked |

`gzip_health` and `text_health` return `MISSING_INPUT` for absent paths and `UNREADABLE` for
present paths that cannot be read as regular files. FASTQ and FASTA health checks return the same
names through `text_health`.

Engine-reserved outcomes such as `TIMEOUT`, `MISSING_OUTPUT`, `NOT_EXECUTABLE`, and signal names
can be matched by `on_error` hooks, but are not available through `die` or included in
`FLOWRS_ERROR_MAP`.

See the [standard library guide](stdlib.md#check-input-files) for checks and their inspection limits.

## Machine-readable diagnostics

Run `flowrs check DIR --json` to write a diagnostic envelope to stdout:

```json
{
  "ok": false,
  "exit_code": 78,
  "diagnostics": [
    {
      "code": "unknown_dependency",
      "field": "steps.analyze.depends_on",
      "ref": "prepare",
      "fatal": true,
      "message": "Dependency is not declared"
    }
  ]
}
```

Both `flowrs check DIR --json` and `flowrs check DIR --compile FILE.flowpkg --json` emit one
envelope. A clean check returns `{"ok":true,"exit_code":0,"diagnostics":[]}`. An optional
`warnings` array carries nonfatal findings in the same format as `diagnostics`. These describe
the initial source check, even if the build later succeeds or fails. A build or I/O failure
can leave `diagnostics` empty. Read stderr for details.

`inspect --json` returns the manifest projection on success and the diagnostic envelope on failure.
The projection contains the same top-level manifest fields for each source type, including input
patterns, collection declarations, and required tools, along with its type, source, and any package
or authorization details. `inspect -i DIR --json` instead returns the input reconciliation with
fingerprint totals, per-pattern counts, untracked files, and ignored symlinks. If FlowRs cannot open
a protected manifest, the failure envelope includes readable source metadata and the authorization
result under `inspection`. It omits the unopened manifest fields and writes one JSON document.

Human progress goes to stderr. `run` has no `--json` option, so use `status.json` for run results.
Argument-parser errors exit 64, print usage to stderr, and produce no JSON document.

| Field                            | Contract                                                |
| -------------------------------- | ------------------------------------------------------- |
| `ok`, `exit_code`, `diagnostics` | Envelope fields; exit_code matches the process result   |
| `warnings`                       | Initial check warnings, omitted when empty              |
| `code`                           | Stable diagnostic identifier                            |
| `field`                          | Stable dotted manifest path when present                |
| `fatal`                          | Present as true when dependent checks could not run     |
| `ref`, `line`                    | Advisory offending value and one-based parse-error line |
| `message`, `hint`                | Advisory prose; do not parse or match wording           |

Validation can report multiple findings. A parse failure reports one; a fatal finding can hide
dependent findings. Fix the reported problems and validate again.

## Diagnostic codes

<!-- BEGIN DIAGNOSTIC CODES -->

**Whole-manifest and syntax**

| Code                  | Raised when                                                                    |
| --------------------- | ------------------------------------------------------------------------------ |
| `manifest_syntax`     | The file is not valid TOML, or does not deserialize into the manifest schema.  |
| `manifest_unreadable` | The manifest file could not be read, or is absent from the pipeline directory. |
| `no_steps`            | The manifest declares no `[steps]` at all.                                     |

**Input tracking**

| Code                       | Raised when                                                                    |
| -------------------------- | ------------------------------------------------------------------------------ |
| `invalid_input_pattern`    | An input include pattern is empty or uses unsupported path syntax.              |
| `input_include_no_match`   | Declared input patterns matched no trackable files below the selected `-i` directory. |

**Steps**

| Code                      | Raised when                                                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `invalid_step_name`       | A step name is empty, or contains a path separator or `..`.                                                                          |
| `invalid_step_exec`       | A step's `exec` is empty, absolute, contains a backslash, or has an empty, dot, or traversal component.                              |
| `unknown_dependency`      | A `depends_on` entry names a step that is not declared.                                                                              |
| `teardown_dependency`     | A main-DAG step has a dependency edge to a teardown step.                                                                            |
| `teardown_main_dependency` | A teardown step has a dependency edge to a main-DAG step.                                                                           |
| `output_collision`        | Two steps declare overlapping outputs under the same run-owned root.                                                                 |
| `cycle_detected`          | A cycle exists in the step-ordering graph formed by `depends_on` and `gather`.                                                       |
| `retry_limit_exceeded`    | The `retries` value on a step or in `[defaults]` exceeds 10.                                                                          |
| `invalid_threads_weight`  | A step's `threads_weight` is 0.                                                                                                      |
| `threads_weight_on_fixed` | A step declares `threads_weight` alongside a fixed `threads = <int>`.                                                                |
| `invalid_thread_allocation` | A step's fixed `threads` allocation is 0.                                                                                            |
| `invalid_output_path`     | An `outputs` path is empty, has traversal components, uses an invalid variable root, or does not match the step's scalar/item scope. |
| `output_in_input_dir`     | A declared `outputs` path uses `${INPUT_DIR}`.                                                                                       |

**Collections and scatter**

| Code                              | Raised when                                                                                     |
| --------------------------------- | ----------------------------------------------------------------------------------------------- |
| `invalid_collection_source`       | A `[collections.<name>] source` is empty or uses variables other than a leading `${INPUT_DIR}`. |
| `collection_format_required`      | A collection source has no recognized extension and its `format` is omitted.                 |
| `invalid_collection_name`         | A collection name is empty, or contains a path separator or `..`.                               |
| `invalid_collection_id_column`    | A `[collections.<name>] id_column` is empty.                                                    |
| `unknown_collection`              | A `scatter` names a collection the manifest does not declare.                                   |
| `unknown_gathered_step`           | A `gather` entry names a step that is not declared.                                             |
| `duplicate_gathered_step`         | A step lists the same producer more than once in `gather`.                                     |
| `gather_of_unscattered_step`      | A `gather` entry names a step that does not scatter.                                            |
| `scatter_with_gather`             | A step declares both `scatter` and `gather`.                                                    |
| `scatter_incompatible_step`       | A step is both `teardown` and scattered.                                                        |
| `item_output_collision`           | Two steps over one collection declare overlapping `${ITEM_OUT}` outputs.                        |
| `scattered_upstream_needs_gather` | A scalar step depends on a scattered one without gathering it.                                  |
| `cross_collection_dependency`     | Two steps over different collections depend on each other, which is a Cartesian product.        |

**Parameters**

| Code                         | Raised when                                                                                                                                                 |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `reserved_param_name`        | A param name collides with an engine, system, or language environment variable.                                                                             |
| `invalid_param_name`         | A param name is not a letter or `_` followed by letters, digits, or `_`.                                                                                    |
| `param_name_collision`       | Two param declarations differ only in case, so they name one parameter.                                                                                     |
| `unknown_param_group`        | A param's `group` names a group that is not declared in `[groups]`.                                                                                         |
| `invalid_param_increment`    | A parameter increment is non-positive, non-finite, used with a non-numeric type, lacks a `min` anchor, or has a fractional anchor for an integer parameter. |
| `invalid_param_bound`        | A parameter bound is non-finite.                                                                                                                            |
| `param_field_not_applicable` | A numeric bound is declared on a string or boolean parameter.                                                                                               |
| `param_value_unexportable`   | A parameter string contains NUL and cannot enter a process environment.                                                                                     |
| `unknown_param_field`        | A key inside a `[params.<name>]` table is a scalar where a profile-override table was expected.                                                             |
| `invalid_profile_override`   | A `[params.<name>.<profile>]` table does not have the shape of a profile override.                                                                          |
| `bounds_violation`           | A value is outside the `min`/`max`/`exclusive_min`/`exclusive_max` in force.                                                                                |
| `unsatisfiable_bounds`       | The effective bounds and increment admit no value, e.g. `min = 100` with `max = 10`.                                                                        |
| `enum_violation`             | A value is not in the param's `enum`.                                                                                                                       |
| `enum_type_mismatch`         | An enum entry cannot be coerced to the parameter's declared type.                                                                                           |
| `enum_no_valid_value`        | No enum value satisfies the effective bounds and any declared increment, or the enum is empty.                                                              |
| `param_type_mismatch`        | A value is not of the param's declared `type`, and cannot be coerced to it.                                                                                 |
| `unknown_param`              | `-p` or `-c` names a param the manifest does not declare.                                                                                                   |
| `missing_required_param`     | No supplied, resumed, detected, profile-default, or base-default value resolves a declared parameter.                                                       |
| `readonly_override`          | `-p` or `-c` tries to override a `readonly` param.                                                                                                          |
| `readonly_without_default`   | A readonly parameter lacks a default in a reachable profile or base configuration.                                                                          |

**Constraints**

| Code                            | Raised when                                                                                |
| ------------------------------- | ------------------------------------------------------------------------------------------ |
| `invalid_constraint_expr`       | A `[[constraints]]` expression is not a single supported comparison.                       |
| `constraint_op_unsupported`     | A constraint's operator is not supported for the operand's type.                           |
| `constraint_unknown_param`      | A constraint references a param that is not declared.                                      |
| `constraint_failed`             | A constraint fails for resolved values or cannot be satisfied with its declared fallbacks. |
| `unsatisfiable_constraints`     | No assignment within the closed parameter domains satisfies the constraint set.            |

**Detection**

| Code                           | Raised when                                                                                                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `invalid_detector`             | A `detector` is empty, contains a path separator, or contains `..`.                                                                                                |
| `missing_detector_script`      | A declared `detector` is not present under `bin/`.                                                                                                                 |
| `detector_readonly`            | A parameter combines detector and readonly.                                                                                                                        |
| `detector_in_profile_override` | A detector is declared inside a profile override, where detectors are unsupported.                                                                                 |
| `runner_name_collision`        | Runner names share a log path or gather manifest, a scattered step uses the detector log namespace, or a scalar log file conflicts with a scattered log directory. |

**Profiles**

| Code                                 | Raised when                                                                                                                                                     |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `multiple_profiled_params`           | More than one parameter declares profiles.                                                                                                                      |
| `profiles_without_domain`            | A non-boolean profiled param has no `enum` declaring the values its profiles must partition.                                                                    |
| `reserved_profile_name`              | A profile name matches a parameter field such as `default`.                                                                                                     |
| `profile_empty`                      | A profile's member list is empty.                                                                                                                               |
| `profile_value_not_in_enum`          | A profile member is outside the selector's domain.                                                                                                              |
| `profile_value_duplicated`           | A value is listed more than once within or across profiles.                                                                                                     |
| `profile_value_unassigned`           | A value the profiled param can take belongs to no profile. The categories must partition its whole domain, so a run could otherwise resolve no category at all. |
| `unknown_profile_override`           | A profile override names an undeclared profile.                                                                                                                 |
| `profile_override_on_profiled_param` | The profile selector has a profile override of its own.                                                                                                         |
| `profile_override_on_detected_param` | A parameter combines a detector with a profile override.                                                                                                        |

**Errors and hooks**

| Code                                | Raised when                                                                               |
| ----------------------------------- | ----------------------------------------------------------------------------------------- |
| `invalid_error_charset`             | An `[[errors]]` code uses a character outside `A-Z`, `0-9`, `_`, or is empty.             |
| `duplicate_error_code`              | Two `[[errors]]` entries declare the same `code`.                                         |
| `reserved_error_code`               | An `[[errors]]` code reuses an engine built-in name.                                      |
| `exit_code_out_of_range`            | An `[[errors]]` `exit_code` is outside the author band.                                   |
| `duplicate_exit_code`               | Two `[[errors]]` entries claim the same `exit_code`.                                      |
| `unknown_hook_error_code`            | A `[pipeline.hooks.on_error]` key is neither a declared `[[errors]]` code nor a built-in. |
| `invalid_hook_script`                | A hook script name is empty, is an absolute path, or contains a path separator or `..`.   |

**Cache**

| Code                       | Raised when                                                                                    |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| `cache_incompatible_step`  | A cached step is teardown, has a non-all_success trigger, lacks outputs, or declares overlapping outputs. |
| `cache_key_on_uncached_step` | A step declares `cache_key` while `cache = false`.                                         |
| `cache_key_unknown_param`  | A `cache_key` entry names a param that is not declared.                                        |

**Invocation**

| Code                       | Raised when                                                                                                               |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `config_unreadable` | The `-c` file could not be read as a flat `.toml` table of scalar parameters. |
| `config_param_collision`   | A config file assigns the same parameter more than once, including keys differing only in case.                           |
| `invalid_param_override`   | A `-p` override is not `KEY=VALUE`, or its key is empty.                                                                  |
| `buildable_program` | Warning. A declared direct program is missing and a Makefile may build it. |
| `missing_inputs_section` | Warning. The pipeline declares tracked inputs but the README lacks a literal `## Inputs` section. |
| `missing_bash_stdlib` | Warning. A present Bash unit has no `stdlib/bash/flowrs.sh`, so FlowRs helper functions are unavailable. |
| `resume_warning` | A non-fatal resume change or retained-result finding recorded in `status.json.warnings`. |
| `cache_disabled` | Cache transport was disabled after a filesystem failure; recorded in `status.json.warnings`. |
| `missing_hook_script` | A declared hook file is missing from `hooks/`. |
| `missing_step_executable` | A declared step program is missing from `steps/`. |
| `environment_check_failed` | `inspect --check-environment` found a required tool, package, or shared library missing. One diagnostic per missing item. |

<!-- END DIAGNOSTIC CODES -->
