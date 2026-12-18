# Reading status.json

## Contents

- Location and schema version
- Top-level and step status
- Scattered steps
- Detector and hook records
- Failure, resume, and consumer rules

Read `status.json` to inspect a run's machine-readable result. FlowRs writes the file atomically and
updates it as the run progresses. Console messages are for people and are not a data interface.
Early validation refusals can leave no record. Before using a file, confirm that it belongs to the
invocation you are investigating. For an ordered failure-triage procedure, see
[Troubleshooting FlowRs pipelines](troubleshooting.md).

## Location and version

- Without -t, read WORK_DIR/status.json.
- With -t ID, read WORK_DIR/ID/status.json.
- `schema_version` is required. The current version is 1.
- Treat an unknown `schema_version` as unreadable until the reader supports it.
- Optional fields are omitted rather than set to `null`. Check whether a key is present.

## Top-level fields

| Field | Type | Meaning |
| --- | --- | --- |
| schema_version | integer | Version of the document's field meanings |
| pipeline | string | Pipeline name |
| task_id | string, absent | Supplied task id |
| status | string | running, completed, or failed for the run |
| started_at | string | RFC 3339 start time |
| finished_at | string, absent | RFC 3339 finish time |
| detectors | object, absent | Available successful detected values grouped by unit name |
| params | object, absent | Accepted parameter values, stored in plain text as uppercase names mapped to strings. A [failed resume](#failure-and-resume) can retain the prior set. |
| param_origins | object, absent | Value source for each resolved parameter, keyed like `params` |
| profile | string, absent | Selected profile category |
| slice | object, absent | Recorded `-s`/`-e` selection, with optional `start_step` and `end_step` strings |
| skip_steps | array of strings, absent | Logical step names explicitly skipped with `-k` |
| lifecycle_hooks | object, absent | Hook execution records |
| steps | object | Step and scattered-instance records keyed by step or step/item key |
| version_fingerprint | object, absent | FlowRs and pipeline versions used for resume checks (`engine_version`, `pipeline_version`) |
| input_fingerprint | string, absent | Stat fingerprint of the tracked inputs used for cache and resume |
| collections | object, absent | Parsed collection digests keyed by collection name |
| failure | object, absent | Run-level failure with code and message, often during setup |
| stop_cause | string, absent | Signal name such as `SIGINT`, or `LEASE_LOSS` |
| cache_bindings | object, absent | Cache completion-record paths mapped to the identity hashes used by this run |
| cache_observations | object, absent | Cache entries checked by this run, including their cache key and recorded generation |
| warnings | array, absent | Non-fatal run findings using the diagnostic fields `code`, `field`, `ref`, `line`, `message`, `hint`, and `fatal` |

`param_origins` makes parameter resolution auditable without replaying precedence rules. Its values
use a `source` tag such as `cli`, `config`, `resume`, `detector`, `base_default`, or
`profile_default`. Config origins include the file path and key location. Detector origins name the
unit, and defaults name their manifest field. `warnings` records resume drift and cache transport
notices that are also reported during execution. Match warning `code` values and treat their prose
as advisory.

Parameter values are written in plain text to `status.json`. Treat the run output directory as
containing those values, and keep credentials out of parameters unless you protect that directory
accordingly.

Read the top-level `status` to decide whether the run succeeded. A completed run can contain
failed steps with `allow_failure: true`. These executions retain their failure details and count as
failed for downstream trigger rules. A required failure in the main DAG determines the exit code
in settlement order. Otherwise, the first failed required teardown step in step-name order
supplies the exit code. Terminal hooks follow the run outcome. Allowed failures still trigger
`on_error` for their resolved error codes.

An externally cancelled run finalizes as failed and sets `stop_cause`. Lease loss also records its
renewal failure in `failure`. If FlowRs encounters an error while coordinating a run, unfinished
work stops. Running step rows become `cancelled`, and pending rows become `skipped` with
`skip_reason: "cancelled"`. The run is `failed` with the FlowRs error in `failure`, and this path
does not set `stop_cause`. The top-level `failure` field records errors reported by FlowRs,
including setup failures.

An empty `params` object means the run accepted a parameter set with no parameters. An absent
`params` field means FlowRs accepted no resolved set, so the record cannot supply a resume baseline.

A present slice records the endpoints used to select the run. Resume applies those endpoints to the
current manifest, so new steps inside the range participate and steps outside it remain excluded.
An absent slice means there were no `-s` or `-e` bounds. Resume reapplies `skip_steps` to the whole
named step, including new scatter items. An absent `skip_steps` means there were no explicit
exclusions. Resume is refused if a recorded endpoint or excluded step was removed.

## Step status

Each value in steps has:

| Field | Type | Meaning |
| --- | --- | --- |
| status | string | pending, running, completed, failed, skipped, cancelled, or cached |
| label | string | Manifest label |
| log | string, absent | Expected unit log path relative to `WORK_DIR`, absent for cached and skipped rows |
| cache | object, absent | Cache key, hit flag, and the full identity details used to derive the key |
| started_at | string, absent | Process start |
| finished_at | string, absent | Process finish |
| exit_code | integer, absent | Process or synthesized code |
| error | string, absent | Failure text |
| duration_ms | integer, absent | Elapsed time across attempts, including retry delays |
| attempts | integer, absent | Final attempt number, absent when the step ran once |
| skip_reason | string, absent | user, resume, filtered, cancelled, or fail_fast |
| resolved_error | object, absent | Error definition resolved from the exit code |
| teardown | boolean, absent | Present and true for a teardown step |
| allow_failure | boolean, absent | Present and true when the step may fail without failing the run. Also applies to batch and item rows. |
| collection | string, absent | Collection for a scattered step or item |
| item_id | string, absent | Original collection item id for an item row |
| items | array, absent | Aggregate scattered-step item summaries |

`cached` means outputs were reused. For a `skipped` execution, inspect `skip_reason`.
If a step could not launch, its row can have `status: "failed"` and `error` without
`exit_code` or `resolved_error`. Read the error and FlowRs stderr. A failed launch has no
resolved code to trigger `on_error`.

When present, `resolved_error.retryable` tells you whether the failure can use the step's retry
budget. It can be true even when no retries are configured or none remain. Read `attempts` to see
how many times the step ran.

The `log` value is recorded when the scheduler starts an execution attempt and is relative to the
supplied `WORK_DIR`. A process that fails to launch may not create the file. Without `-t`, join
`logs/count/west.log` to that directory to locate the item row `count/west`. With `-t task001`, the value starts with
`task001/`, for example `task001/logs/count/west.log`. A cached step has `cache.hit: true` and no
new process log. A planned cache entry that was not restored has `cache.hit: false`. Its `identity`
records the pipeline and step metadata, cache-key parameter values, input fingerprint, published
output paths, and, for scattered work, collection and item identity.
`cancelled` can reflect an external cancellation or unfinished work stopped after a FlowRs error.
`skip_reason: "cancelled"` can likewise describe pending work stopped by either cause.

The `filtered`, `cancelled`, and `fail_fast` reasons do not imply outputs exist. The `user`
reason assumes the caller supplied any required files. The `resume` reason means FlowRs
retained completed work. It checks declared paths for existence without checking file contents.
See [Resume](running.md#resume) for the full eligibility rules.

## Scattered steps

A scattered step has one aggregate row keyed by its logical step name and one item row per item.
The aggregate row has collection and items, and no item_id. Each item row has item_id and
collection. The items array preserves collection-file order. Its optional fields include exit_code and
skip_reason (user, resume, filtered, cancelled, or fail_fast).

For a step skipped with `-k`, the batch row says `skipped` and omits `skip_reason`. Check
`skip_steps` for the logical step name. Each item row and its entry in `items` carry
`skip_reason: "user"`. The aggregate carries `skip_reason: "resume"` only when every item
was retained by resume.

Here is a completed item.

~~~json
{
  "id": "S1",
  "index": 0,
  "status": "completed",
  "exit_code": 0
}
~~~

Match a fixture or collection row by its original `item_id`. Its key in `steps` has the form
`<step>/<item-key>`. For example, the process log for `count/west` is `logs/count/west.log`
under the task's output directory, and the corresponding status `log` value includes the task ID
when `-t` was supplied. For a step name containing spaces or other characters outside
`[A-Za-z0-9._-]`, look for underscores in their place on disk. Scalar steps have one log directly
under `logs/`.

## Detector records

Available successful detector answers are grouped by script under its unit name:
`detectors/<script-stem>`, with the filename extension omitted.

| Field | Meaning |
| --- | --- |
| script | Filename under bin/ |
| detected | Map from parameter name to reported string value |
| status | completed for these successful answer records |
| started_at | Start time |
| finished_at | Finish time |
| duration_ms | Duration |

These records are not a complete execution history. Silent and failed executions can lack records.
A later detection or resolution failure can also prevent prior answers from being recorded. Read
logs/detectors and the top-level failure for those cases. Supplied or resumed values bypass detection
for that parameter, but a shared script may still run for other parameters. Several answers from one
script share a record.

## Hook records

lifecycle_hooks contains on_start, on_success, on_failure, and on_error maps/lists when hooks ran.
on_error is keyed by error code and records the configured scripts run for the first occurrence of
each code in this invocation. Repeated item failures remain in the item rows and do not add duplicate
hook executions.
Hook status reflects the process exit code: exit 0 is `completed`, and a nonzero exit is `failed`.
FlowRs captures hook output and records the status. Each hook execution records:

| Field | Meaning |
| --- | --- |
| script | Hook filename |
| exit_code | Process code. A missing script uses 0, and unavailable process codes use -1. |
| status | completed, failed, or skipped for a missing script |
| started_at, finished_at | Times when available |
| duration_ms | Duration when available |
| error | Hook failure text when available |

Missing scripts and preparation failures have records. Process launch failures warn without a
record. Hook failures do not change the run outcome. Use logs and warnings alongside this map.

## Failure and resume

failure can describe a setup failure:

~~~json
{"code": "missing_required_param", "message": "Parameter 'SAMPLE' has no value"}
~~~

version_fingerprint contains the FlowRs and pipeline version strings recorded for this invocation:

~~~json
{"engine_version": "<flowrs-version>", "pipeline_version": "<pipeline-version>"}
~~~

During resume setup, FlowRs copies the previous `params`, `input_fingerprint`, and
`collections` into a provisional record. An insufficient thread budget or a detector failure
can leave those values in a failed record with a new `started_at`. Check `failure` and stderr,
then repeat any intended overrides on the next resume. For example, if setup failed after
you supplied `-p mode=correct`, supply it again after fixing the setup error.

When a parameter set is accepted, `param_origins` is keyed exactly like `params`. On a failed
resume before resolution, the record may retain the prior values and origins. Read `warnings` for
resume changes that allow execution to continue and cache transport failures that disable cache
use. These entries use the diagnostic envelope's fields and include stable codes such as
`resume_warning` and `cache_disabled`.

Once execution planning succeeds, the record carries the current values. A step skipped by
resume can still retain an output produced under earlier values.

## Consumer rules

- Match status and skip_reason values, not human error text.
- Read the step's exit_code together with its key to distinguish a step exit 77 from an
  authorization identity failure.
- Treat absent optional fields as unavailable. Omission does not prove a detector or hook did not run.
- Use `param_origins` to explain resolved values, and `warnings` for non-fatal resume or cache findings.
- Join a step's `log` path to the work directory. Do not infer a log path for cached or skipped rows.
- Use `duration_ms` for elapsed time. Timestamps have second-level precision.
- Preserve unknown additive fields and reject only an unknown schema_version or a changed meaning.
