# Dependencies and parallelism

## The DAG

FlowRs runs pipeline steps as a directed acyclic graph, or DAG. Each `depends_on` entry names a
step that must finish before its dependent step can start. Independent steps can run together when
the thread budget allows.

```toml
[steps.prepare]
exec = "prepare.sh"
label = "Prepare inputs"

[steps.analyze]
exec = "analyze.sh"
label = "Analyze"
depends_on = ["prepare"]

[steps.report_a]
exec = "report_a.sh"
label = "Report A"
depends_on = ["analyze"]

[steps.report_b]
exec = "report_b.sh"
label = "Report B"
depends_on = ["analyze"]

[steps.summary]
exec = "summary.sh"
label = "Summary"
depends_on = ["report_a", "report_b"]
```

The two reports can run together. `summary` waits for both. Run `flowrs inspect PIPELINE` to see the
graph. FlowRs refuses cycles and dependencies on unknown steps.

## Trigger rules

Once a step's upstream work finishes, its `trigger_rule` decides whether it runs. A successful
cached result counts as success.

| Rule | Runs when |
| --- | --- |
| `all_success` (default) | The upstream steps succeeded |
| `all_failed` | The upstream steps failed |
| `all_done` | The upstream steps finished, including failure or skip |
| `one_success` | At least one upstream step succeeded |
| `one_failed` | At least one upstream step failed |
| `none_failed` | No upstream step failed, and skipped steps are allowed |
| `none_failed_min_one_success` | No upstream step failed and at least one succeeded |
| `none_skipped` | No upstream step was skipped, and failures are allowed |

Use `all_done` for a failure-reporting step that inspects `status.json` for failed branches. Trigger
rules do not bypass cancellation. A step with no upstream steps is allowed to run under every rule.

### Handling failures

A step using `one_failed` or `all_failed` can handle failures from its direct `depends_on`
predecessors. The handler must run and finish as `completed` or `failed` to count as an attempt.
One attempted handler is enough to take responsibility for the upstream failures.

If the handler completes, it resolves those failures. If it fails, its own failure replaces them
and another direct handler can handle it. Every failed handler must itself be handled for the run to
succeed.

For example, A exits 43 and its `one_failed` handler C completes. The run can then succeed. If C
exits 7, the run fails with 7 unless another direct handler handles C's failure. If `-k` skips C,
A remains unhandled and the run exits 43. A handler whose trigger rule is not satisfied also leaves
the failure unhandled. Skipped and cancelled handlers do not count as attempts. FlowRs cannot cache
failure handlers, so it evaluates them again on resume.

Rules such as `all_done` and `none_failed` do not handle failures. An `all_done` summary can finish
while the run still fails. Only direct `depends_on` edges transfer responsibility. A `gather` entry
alone does not.

For paired scattered steps, a handler applies to the matching item execution. Completing the
handler for one item does not handle another item's failure. Failure handling also stays within its
phase. A main-DAG handler cannot handle a teardown failure, and a teardown handler cannot handle a
main-DAG failure.

`status.json` keeps the original step's failure status and exit code. The console names the failed
step, its exit code, and the handler that took responsibility. See
[run outcome and exit code](running.md#run-outcome-and-exit-code) for the final run decision.

## Threads and the budget

Set the run's total budget with `-@`:

```bash
flowrs run demo -i input -w work -@ 8
```

Without `-@`, FlowRs uses `pipeline.min_threads` when declared, or the machine's available CPU count
when it is not. FlowRs refuses a supplied budget below the declared minimum.

A step can request a positive fixed thread count or `"auto"` (the default). FlowRs reduces a fixed
request above the run budget to the budget. It first admits at least one execution for each ready
logical step whose request fits, then admits additional fixed-cost items. Auto steps share the
remaining capacity by weight. For example, under `-@ 8`, a fixed request of two and one auto step
receive two and six threads.

Every admitted execution receives at least one thread, and the total never exceeds the budget.
Requests that do not fit wait. Smaller requests can start while a larger one waits. An execution
keeps its allocation until it finishes, then FlowRs makes those threads available to other work.

Use `threads_weight` with auto allocations to give heavier work a larger relative share:

```toml
[steps.align]
exec = "align.sh"
label = "Align"
threads = "auto"
threads_weight = 3

[steps.index]
exec = "index.sh"
label = "Index"
threads = "auto"
```

When both steps are ready with eight threads available, they receive six and two. Fractional shares
are rounded with a minimum of one thread, then leftover threads go to the largest remainders.
Weights are positive ratios, not thread counts, and cannot be used with a fixed `threads` value.
For a single-threaded tool, set `threads = 1`.

Scripts receive their allocation as `THREADS`. Pass it to the tool's thread option.

## Scattering a step

Define a collection to run a step once for each item:

```toml
[collections.samples]
source = "${INPUT_DIR}/samples.tsv"
id_column = "sample_id"

[steps.align]
exec = "align.sh"
label = "Align samples"
scatter = "samples"
outputs = ["${ITEM_OUT}/aligned.bam"]

[steps.merge]
exec = "merge.sh"
label = "Summarize alignments"
gather = ["align"]
outputs = ["${OUT_DIR}/summary.tsv"]
```

Collections use a TSV file with a header or a JSON array of objects. The source path can be absolute
or relative to the input directory. A leading `${INPUT_DIR}` is the only supported variable.
FlowRs refuses missing or duplicate ids, TSV rows with inconsistent widths, and empty collections.

Each item execution receives `FLOWRS_ITEM_ID`, `FLOWRS_ITEM_INDEX`, `FLOWRS_ITEM_FILE`, `ITEM_OUT`,
and `ITEM_TMP`. Read fields such as input filenames from `FLOWRS_ITEM_FILE`. Steps over a collection
share an item's `ITEM_OUT`, so each step must declare distinct output paths. Every step-item
execution gets its own scratch directory under the run's `TMP_DIR`.

Scattered steps over one collection pair by item when the downstream step declares a
`depends_on` edge. For example:

```toml
[steps.quantify]
exec = "quantify.sh"
label = "Quantify samples"
scatter = "samples"
depends_on = ["align"]
outputs = ["${ITEM_OUT}/quantification.tsv"]
```

With that edge, `align/S1` finishes before `quantify/S1` starts. Without it, the two executions are
independent. A scalar step uses `gather` to wait for a scattered batch. FlowRs refuses a direct
dependency between steps over different collections. Use a gather step to combine them.

A gather execution reads `FLOWRS_GATHER_MANIFEST` for the item list:

```json
{
  "step": "merge",
  "gathers": ["align"],
  "items": [
    {"id": "S1", "index": 0, "step": "align", "item_out": "/work/run/items/samples/S1", "status_file": "/work/run/status.json"}
  ]
}
```

The `status_file` path points to the run's `status.json`, which records item outcomes under the
scattered step. The gather step's trigger rule counts each item as one upstream. `all_success`
requires every item to succeed, `one_success` requires one or more, `all_failed` requires every
item to fail, and `all_done` allows any outcome.

Limit memory or I/O pressure with an item cap:

```bash
flowrs run demo -i input -w work -@ 16 --max-in-flight 6
```

The cap limits each scattered step separately and works alongside the total thread budget. An auto
step divides its allocation among eligible items. A fixed thread count applies to each item, up to
the run budget. Use the supplied `THREADS` value in each script.

FlowRs identifies a collection by its parsed format, id column, item order, ids, and fields. A
formatting change that leaves these unchanged can preserve the identity. When the identity changes,
cached items get new keys. Resume warns about the change and retains eligible uncached item results
when they declare no outputs or all their declared outputs still exist.

<a id="teardown-steps"></a>

## Teardown steps

A teardown step runs after all regular steps settle. This includes steps skipped by trigger rules or
fail-fast, and runs that had a main-step failure:

```toml
[steps.archive]
exec = "archive.sh"
label = "Archive results"
teardown = true
```

Teardown does not start after cancellation or setup failure. Teardown steps are outside `-s`/`-e`
slices and run again on resume, except when the user skipped them previously. They use the thread
budget and check declared outputs. Teardown steps cannot use caching or scatter.

Dependencies and trigger rules order teardown steps within the teardown phase. A teardown step can
depend only on other teardown steps. FlowRs refuses `depends_on` or `gather` edges across phases.
Independent teardown steps can run together, and each completion frees capacity for pending work.
A failure does not stop independent teardown steps. The default `all_success` rule skips a
dependent step after failure. `one_failed` and `all_failed` can handle failures within the phase.
`all_done` runs after a failure but does not handle it.

Unhandled failures in regular steps take precedence over teardown failures. If no regular step has
unhandled failures, the first unhandled teardown failure in step-name order determines the exit
code. Handled failures remain in `status.json`.

| Work | Where to put it |
| --- | --- |
| Archive or publish work required for a successful delivery | Teardown step |
| Summarize regular steps before teardown     | Normal step with dependencies and `all_done` |
| Author-defined side effect whose failure should not fail the run | Lifecycle hook |

Hooks are described in the [manifest reference](manifest-reference.md#pipelinehooks--lifecycle-scripts).
FlowRs attempts scratch cleanup on handled exit unless `--keep-tmp` was supplied.
