# Exit codes and diagnostics

## Contents

- Process codes
- JSON envelope
- Diagnostic codes

## Process Codes

| Code | Meaning |
| --- | --- |
| 0 | Run succeeded; executed successful steps passed declared-output checks |
| 1–63 | Author-defined [[errors]] codes; passed through |
| 64 | Invalid invocation, supplied value, or protected-release client configuration |
| 65 | Malformed or corrupt input data or package |
| 70 | Runtime, process, or internal failure |
| 77 | Customer identity or client policy is rejected |
| 78 | Manifest is invalid |
| 79 | The release server reports no usable grant or token |
| 80 | A protected-release run lost its active server lease |
| 100–119 | Reserved for reportable input built-ins; 100–111 are assigned |
| 120 | Declared output missing after exit 0 |
| 121 | Conflicting shared-cache replacement detected; resolve the conflict and rerun |
| 124 | Step timeout |
| 126 | Engine-reserved: command found but not executable; not reportable through `die` |
| 127 | `COMMAND_NOT_FOUND`, a reportable built-in |
| 128+N | Signal termination, including signal-cancelled runs |

Codes 120–126 are engine-reserved and cannot be reported through `die`. Reportable built-ins are
included in `FLOWRS_ERROR_MAP`, need no declaration, and cannot be redeclared. Engine-reserved
names remain valid `[pipeline.hooks.on_error]` keys but are not included in `FLOWRS_ERROR_MAP`.
Code 128 is reserved as the signal base, and actual signal exits begin at 129.

The author band is 1 through 63. Keep declared codes there. A step code is passed through
verbatim, so an undeclared step exit 77 is indistinguishable from an authorization identity failure when reading only
the process code. Read status.json to identify the step.

CLI argument-parser errors exit 64. User-skipped or filtered steps receive no fresh output check.
On resume, completed uncached work is retained when it declares no outputs or all declared output
paths still exist. Run success does not prove that every step's outputs exist.

For an authoring failure, use the diagnostic `field` to locate the declaration. For a failing
run, use the step's `exit_code`, `resolved_error` when present, and its process log. A run-layer
failure may instead appear in the top-level `failure` object.
For the full path from command output to the failing unit log, see
[Troubleshooting FlowRs pipelines](troubleshooting.md).

For protected-package setup, exit 64 can indicate an invalid `FLOWRS_RELEASE_SERVER`,
`FLOWRS_RELEASE_CA`, or identity key path. The identity defaults to `~/.flowrs/identity.pem`
and `FLOWRS_IDENTITY` overrides it. A wrong endpoint or a server-response failure can produce
70. Send the publisher the error, package version, exit code, and any correlation ID. For lease
loss, include the renewal error from `status.json`.

## JSON Envelope

`compile --json` emits an envelope on stdout for success and failure. On success,
`inspect --json` emits the manifest projection and `inspect --check-environment --json` emits
the environment check results. On failure either inspection emits an envelope.
A protected failure adds inspection to the envelope with readable metadata and authorization;
unopened manifest fields are omitted. Human stderr and the process exit code are
unchanged. run has no --json.
Argument-parser errors exit 64 with usage on stderr and no JSON document. Check stdout
before parsing it.

~~~json
{
  "ok": false,
  "exit_code": 78,
  "diagnostics": [
    {
      "code": "unknown_dependency",
      "field": "steps.align.depends_on",
      "ref": "trim",
      "message": "advisory prose",
      "hint": "advisory facts",
      "fatal": true
    }
  ]
}
~~~

Match code, field, and exit_code. Treat message, hint, ref, and line as advisory. field is a dotted
manifest path when one exists. line is a 1-based TOML line when parsing preserved a span. fatal is
present only when true and means later checks may have been skipped; it is absent instead of false.
A successful envelope is {"ok":true,"exit_code":0,"diagnostics":[]}. A failure outside the
diagnostic contract can have an empty diagnostics array.

Validation collects independent structural findings in deterministic order. A TOML parse failure
usually yields one diagnostic because parsing stops before validation.

## Diagnostic Codes

**Whole-manifest and syntax**

| Code | Raised when |
| --- | --- |
| `manifest_syntax` | The file is not valid TOML, or does not deserialize into the manifest schema. |
| `manifest_unreadable` | The manifest file could not be read, or is absent from the pipeline directory. |
| `no_steps` | The manifest declares no `[steps]` at all. |

**Input tracking**

| Code | Raised when |
| --- | --- |
| `invalid_input_pattern` | An input include pattern is empty or uses unsupported path syntax. |
| `input_include_no_match` | Declared input patterns matched no trackable files below the selected `-i` directory. |

**Steps**

| Code | Raised when |
| --- | --- |
| `invalid_step_name` | A step name is empty, or contains a path separator or `..`. |
| `invalid_step_exec` | A step's `exec` is empty, absolute, contains a backslash, or has an empty, dot, or traversal component. |
| `unknown_dependency` | A `depends_on` entry names a step that is not declared. |
| `teardown_dependency` | A main-DAG step has a dependency edge to a teardown step. |
| `teardown_main_dependency` | A teardown step has a dependency edge to a main-DAG step. |
| `output_collision` | Distinct scalar steps declare overlapping outputs under `${OUT_DIR}`. |
| `cycle_detected` | A cycle exists in the step-ordering graph formed by `depends_on` and `gather`. |
| `retry_limit_exceeded` | A retry count exceeds the maximum, on a step, in `[defaults]`, or on an `[[errors]]` entry. |
| `invalid_threads_weight` | A step's `threads_weight` is 0. |
| `threads_weight_on_fixed` | A step declares `threads_weight` alongside a fixed `threads = <int>`. |
| `invalid_thread_allocation` | A step's fixed `threads` allocation is 0. |
| `invalid_output_path` | An `outputs` path is empty, has traversal components, uses an invalid variable root, or does not match the step's scalar/item scope. |
| `output_in_input_dir` | A declared `outputs` path uses `${INPUT_DIR}`. |

**Collections and scatter**

| Code | Raised when |
| --- | --- |
| `invalid_collection_source` | A `[collections.<name>] source` is empty or uses variables other than a leading `${INPUT_DIR}`. |
| `collection_format_required` | A collection source has no recognized extension and its `format` is omitted. |
| `invalid_collection_name` | A collection name is empty, or contains a path separator or `..`. |
| `invalid_collection_id_column` | A `[collections.<name>] id_column` is empty. |
| `unknown_collection` | A `scatter` names a collection the manifest does not declare. |
| `unknown_gathered_step` | A `gather` entry names a step that is not declared. |
| `gather_of_unscattered_step` | A `gather` entry names a step that does not scatter. |
| `scatter_with_gather` | A step declares both `scatter` and `gather`. |
| `scatter_incompatible_step` | A step is both `teardown` and scattered. |
| `item_output_collision` | Distinct steps over the same collection declare overlapping `${ITEM_OUT}` outputs. |
| `scattered_upstream_needs_gather` | A scalar step depends on a scattered one without gathering it. |
| `cross_collection_dependency` | A scattered step names a scattered dependency over a different collection. |

**Parameters**

| Code | Raised when |
| --- | --- |
| `reserved_param_name` | A param name collides with an engine, system, or language environment variable. |
| `invalid_param_name` | A param name is not a letter or `_` followed by letters, digits, or `_`. |
| `param_name_collision` | Two param declarations differ only in case, so they name one parameter. |
| `unknown_param_group` | A param's `group` names a group that is not declared in `[groups]`. |
| `invalid_param_increment` | A parameter increment is non-positive, non-finite, used with a non-numeric type, lacks a `min` anchor, or has a fractional anchor for an integer parameter. |
| `invalid_param_bound` | A parameter bound is non-finite. |
| `param_field_not_applicable` | A numeric bound is declared on a string or boolean parameter. |
| `param_value_unexportable` | A parameter string contains NUL and cannot enter a process environment. |
| `unknown_param_field` | A key inside a `[params.<name>]` table is a scalar where a profile-override table was expected. |
| `invalid_profile_override` | A `[params.<name>.<profile>]` table does not have the shape of a profile override. |
| `bounds_violation` | A value is outside the `min`/`max`/`exclusive_min`/`exclusive_max` in force. |
| `unsatisfiable_bounds` | The effective bounds and increment admit no value, e.g. `min = 100` with `max = 10`. |
| `enum_violation` | A value is not in the param's `enum`. |
| `enum_type_mismatch` | An enum entry cannot be coerced to the parameter's declared type. |
| `enum_no_valid_value` | No enum value satisfies the effective bounds and any declared increment, or the enum is empty. |
| `param_type_mismatch` | A value is not of the param's declared `type`, and cannot be coerced to it. |
| `unknown_param` | `-p` or `-c` names a param the manifest does not declare. |
| `missing_required_param` | No supplied, resumed, detected, profile-default, or base-default value resolves a declared parameter. |
| `readonly_override` | `-p` or `-c` tries to override a `readonly` param. |
| `readonly_without_default` | A readonly parameter lacks a default in a reachable profile or base configuration. |

**Constraints**

| Code | Raised when |
| --- | --- |
| `invalid_constraint_expr` | A `[[constraints]]` expression is not a single supported comparison. |
| `constraint_op_unsupported` | A constraint's operator is not supported for the operand's type. |
| `constraint_unknown_param` | A constraint references a param that is not declared. |
| `constraint_failed` | A constraint's `when` held and its `require` did not. |

**Detection**

| Code | Raised when |
| --- | --- |
| `invalid_detector` | A `detector` is empty, contains a path separator, or contains `..`. |
| `missing_detector_script` | A declared `detector` is not present under `bin/`. |
| `detector_readonly` | A parameter combines detector and readonly. |
| `detector_in_profile_override` | A detector is declared inside a profile override, where detectors are unsupported. |
| `runner_name_collision` | Runner names share a log path or gather manifest, a scattered step uses the detector log namespace, or a scalar log file conflicts with a scattered log directory. |

**Profiles**

| Code | Raised when |
| --- | --- |
| `multiple_profiled_params` | More than one parameter declares profiles. |
| `profiles_without_domain` | A non-boolean profiled param has no `enum` declaring the values its profiles must partition. |
| `profile_empty` | A profile's member list is empty. |
| `profile_value_not_in_enum` | A profile member is outside the selector's domain. |
| `profile_value_duplicated` | A value is listed more than once within or across profiles. |
| `profile_value_unassigned` | A value the profiled param can take belongs to no profile. The categories must partition its whole domain, so a run could otherwise resolve no category at all. |
| `unknown_profile_override` | A profile override names an undeclared profile. |
| `profile_override_on_profiled_param` | The profile selector has a profile override of its own. |
| `profile_override_on_detected_param` | A parameter combines a detector with a profile override. |

**Errors and hooks**

| Code | Raised when |
| --- | --- |
| `invalid_error_charset` | An `[[errors]]` code uses a character outside `A-Z`, `0-9`, `_`, or is empty. |
| `duplicate_error_code` | Two `[[errors]]` entries declare the same `code`. |
| `reserved_error_code` | An `[[errors]]` code reuses an engine built-in name. |
| `exit_code_out_of_range` | An `[[errors]]` `exit_code` is outside the author band. |
| `duplicate_exit_code` | Two `[[errors]]` entries claim the same `exit_code`. |
| `unknown_hook_error_code` | A `[pipeline.hooks.on_error]` key is neither a declared `[[errors]]` code nor a built-in. |
| `invalid_hook_script` | A hook script name is empty, is an absolute path, or contains a path separator or `..`. |

**Cache**

| Code | Raised when |
| --- | --- |
| `cache_incompatible_step` | A cached step has no outputs or overlapping outputs, is teardown, or uses a trigger rule other than all_success. |
| `cache_key_unknown_param` | A `cache_key` entry names a param that is not declared. |
| `cache_key_readonly_param` | A step with `cache = true` lists a readonly parameter in `cache_key`. |

**Invocation**

| Code | Raised when |
| --- | --- |
| `config_unreadable` | A `-c` config file could not be read, or its JSON/TOML/KEY=VALUE content did not parse. |
| `config_param_collision` | A config file assigns the same parameter more than once, including keys differing only in case. |
| `invalid_param_override` | A `-p` override is not `KEY=VALUE`, or its key is empty. |
| `missing_step_executable` | Compilation found a step's declared `exec` file missing under `steps/` after the build. |
| `environment_check_failed` | `inspect --check-environment` found a required tool, package, or shared library missing. One diagnostic per missing item. |
