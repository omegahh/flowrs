# Reading status.json

## Contents

- Location and schema version
- Top-level and step status
- Scattered steps
- Detector and hook records
- Failure, resume, and consumer rules

Read status.json after a run. The file is written atomically and incrementally. It is the
machine-readable run result; console prose is not a data interface. Early validation refusals can
leave no record. Check that the file belongs to this invocation before using a prior run's result.
For an ordered failure-triage procedure, see [Troubleshooting FlowRs pipelines](troubleshooting.md).

## Location And Version

- Without -t, read WORK_DIR/status.json.
- With -t ID, read WORK_DIR/ID/status.json.
- schema_version is required. The current version is 1.
- Treat an unknown schema_version as unreadable until the reader is updated.
- Optional fields are omitted rather than null. Test key presence.

## Top-Level Fields

| Field | Type | Meaning |
| --- | --- | --- |
| schema_version | integer | Meaning version of this document |
| pipeline | string | Pipeline name |
| task_id | string, absent | Supplied task id |
| status | string | running, completed, or failed for the run |
| started_at | string | RFC 3339 start time |
| finished_at | string, absent | RFC 3339 finish time |
| detectors | object, absent | Available successful detected values grouped by unit name |
| params | object, absent | Accepted parameter set: uppercase names mapped to string values |
| profile | string, absent | Selected profile category |
| slice | object, absent | Recorded `-s`/`-e` selection, with optional `start_step` and `end_step` strings |
| lifecycle_hooks | object, absent | Hook execution records |
| steps | object | Step and scattered-instance records keyed by step or step/item key |
| version_fingerprint | object, absent | engine_version and pipeline_version used for resume |
| input_fingerprint | string, absent | Stat fingerprint of the tracked inputs used for cache and resume |
| collections | object, absent | Parsed collection digests keyed by collection name |
| failure | object, absent | Run-level failure with code and message, often during setup |
| stop_cause | string, absent | Signal name such as `SIGINT`, or `LEASE_LOSS` |
| cache_bindings | object, absent | Adopted cache marker paths mapped to identity hashes |
| cache_observations | object, absent | Observed cache marker paths mapped to objects with `cache_key` and `generation` |

Read the top-level status to decide whether the run succeeded. A completed run can coexist with
failed step rows: each failure must have transferred responsibility to a direct depends_on handler
using one_failed or all_failed in the same phase. Main-DAG handlers cannot handle teardown failures,
and teardown handlers cannot handle main-DAG failures. A failed handler must itself be handled;
skipped, cached, and cancelled handlers do not count. Gather-only edges and all other trigger rules
do not handle failures. Handled teardown failures remain in the step records.

An externally cancelled run finalizes as failed and sets `stop_cause`. Lease loss also records its
renewal failure in `failure`. An internal scheduler error stops unfinished work too. Running step
rows become `cancelled`, and pending rows become `skipped` with `skip_reason: "cancelled"`; the run
is `failed` with the scheduler error in `failure`, and this path does not set `stop_cause`. Step
failure rows retain their status, exit code, and error details after handling; failure records an
error reported by the run layer, including setup failures. An unhandled main-DAG failure takes
precedence. With no such failure, the first unhandled teardown failure in step-name order supplies
the exit code. Terminal hooks follow the final run outcome; on_error still reports resolved errors
even when later handled.

An empty params object means the run accepted a parameter set with no parameters. An absent
params field means no resolved set was accepted; it cannot supply a resume baseline.

A present slice records the endpoints used to select the run. Resume applies those endpoints to the
current manifest, so new steps inside the range participate and steps outside it remain excluded.
If a recorded endpoint was removed, resume is refused. An absent slice means the run used the full
manifest.

## Step Status

Each value in steps has:

| Field | Type | Meaning |
| --- | --- | --- |
| status | string | pending, running, completed, failed, skipped, cancelled, or cached |
| label | string | Manifest label |
| started_at | string, absent | Process start |
| finished_at | string, absent | Process finish |
| exit_code | integer, absent | Process or synthesized code |
| error | string, absent | Failure text |
| duration_ms | integer, absent | Elapsed time across attempts, including retry delays |
| attempts | integer, absent | Final attempt number; absent for a single attempt |
| skip_reason | string, absent | user, resume, filtered, cancelled, or fail_fast |
| resolved_error | object, absent | Error definition resolved from the exit code |
| teardown | boolean, absent | Present and true for a teardown step |
| collection | string, absent | Collection for a scattered step or item |
| item_id | string, absent | Original collection item id for an item row |
| items | array, absent | Aggregate scattered-step item summaries |

cached means outputs exist and were reused. skipped means no process ran; inspect skip_reason.
`cancelled` can reflect an external cancellation or unfinished work stopped by an internal scheduler
error. `skip_reason: "cancelled"` can likewise describe pending work stopped by either cause.
The filtered, cancelled, and fail_fast reasons do not imply outputs exist. The user reason assumes
outputs are available without verifying them; resume preserves the skip decision, but does not count
that step as a retained completed result. This is not a fresh output check.
Completed uncached work is retained on resume when it declares no outputs or all declared output
paths still exist. Resume checks path existence, not output contents.

## Scattered Steps

A scattered step has one aggregate row keyed by its logical step name and one item row per item.
The aggregate row has collection and items, and no item_id. Each item row has item_id and
collection. The items array preserves collection-file order. Its optional fields include exit_code and
skip_reason (user, resume, filtered, cancelled, or fail_fast). A completed item can look like:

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
under the task's output directory. For a step name containing spaces or other characters outside
`[A-Za-z0-9._-]`, look for underscores in their place on disk. Scalar steps have one log directly
under `logs/`.

## Detector Records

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

These records are not a complete execution history. Silent and failed executions can lack records;
a later detection or resolution failure can also prevent prior answers from being recorded. Read
logs/detectors and the top-level failure for those cases. Supplied or resumed values bypass detection
for that parameter, but a shared script may still run for other parameters. Several answers from one
script share a record.

## Hook Records

lifecycle_hooks contains on_start, on_success, on_failure, and on_error maps/lists when hooks ran.
on_error is keyed by error code and records one admitted script batch per code in this invocation.
Repeated item failures remain in the item rows and do not add duplicate hook executions.
Hook status reflects the process exit code: exit 0 is `completed`, and a nonzero exit is `failed`.
FlowRs captures hook output and records the status. Each hook execution records:

| Field | Meaning |
| --- | --- |
| script | Hook filename |
| exit_code | Process code; 0 for a missing script, -1 when no process code is available |
| status | completed, failed, or skipped for a missing script |
| started_at, finished_at | Times when available |
| duration_ms | Duration when available |
| error | Hook failure text when available |

Missing scripts and preparation failures have records. Process launch failures warn without a
record. Hook failures do not change the run outcome; use logs and warnings alongside this map.

## Failure And Resume

failure can describe a setup failure:

~~~json
{"code": "missing_required_param", "message": "Parameter 'SAMPLE' has no value"}
~~~

version_fingerprint contains the version strings recorded for this invocation:

~~~json
{"engine_version": "<engine-version>", "pipeline_version": "<pipeline-version>"}
~~~

Resume compares input_fingerprint and collections to report drift. The new record describes this
invocation. A step skipped by resume can retain an output produced under earlier values.

## Consumer Rules

- Match status and skip_reason values, not human error text.
- Read the step's exit_code together with its key to distinguish a step exit 77 from an
  authorization identity failure.
- Treat absent optional fields as unavailable. Omission does not prove a detector or hook did not run.
- Use duration_ms for elapsed time; timestamps have second precision.
- Preserve unknown additive fields and reject only an unknown schema_version or a changed meaning.
