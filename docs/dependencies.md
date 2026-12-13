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

FlowRs evaluates `trigger_rule` once all upstream executions settle. Even `one_success` and
`one_failed` wait for the last result. A gather counts each item separately. A step with no
upstream executions is eligible under every rule.

| Rule | Runs when |
| --- | --- |
| `all_success` (default) | Every upstream execution succeeded |
| `all_done` | All upstream executions finished, including failures and skips |
| `one_success` | At least one upstream execution succeeded |
| `one_failed` | At least one upstream execution failed |
| `all_failed` | Every upstream execution failed |

Cache hits, results kept by resume, and steps skipped with `-k` count as successes. A step
skipped because its trigger rule did not match counts as neither a success nor a failure.
Cancellation prevents pending work from starting under every rule.

### Allowing a step to fail

By default a failed step fails the run, even if a downstream step reports the failure
successfully. Set `allow_failure = true` on a step whose result is optional. For example,
a missing preview can be acceptable if the pipeline still delivers the main report.

```toml
[steps.preview]
exec = "preview.sh"
label = "Make preview"
allow_failure = true

[steps.explain]
exec = "explain.sh"
label = "Explain missing preview"
depends_on = ["preview"]
trigger_rule = "one_failed"
```

If `preview` exits 43 and `explain` succeeds, the run succeeds. The preview row still shows
`failed` and exit 43, and a configured error hook for that code still runs. An `all_success`
consumer of the preview would be skipped. If `explain` exits 7, the run fails with 7.
Removing `allow_failure` from `preview` makes its exit 43 decisive in both cases.

The setting applies to every item of a scattered step and can also be used on teardown steps.
An allowed failure leaves independent work eligible. A required step's failure can stop new
main work once that step's items finish and no unfinished step has a non-default trigger.
See [run outcome and exit code](running.md#run-outcome-and-exit-code).

## Threads and the budget

Set the run's total budget with `-@`:

```bash
flowrs run ./demo -i input -w work -@ 8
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

Each `status_file` points to the current run's `status.json`. Look up the producer under
`steps` and match the item by `id` in its `items` list. The gather's trigger rule counts each item.
A failed item blocks `all_success`. An `all_done` gather can inspect the failure even if the
producer wrote no output.

Select every producer named in `gather` whenever you select the gather step. In this example,
`-e merge` includes `align`, while `-s merge` alone exits 64. If you already prepared all the
alignments, use `-s align -e merge -k align` in the same task directory. FlowRs treats those
items as ready and records the user skip for each one.

Limit memory or I/O pressure with an item cap:

```bash
flowrs run ./demo -i input -w work -@ 16 --max-in-flight 6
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
dependent step after failure. Use `all_done` to run a dependent after any outcome. Set
`allow_failure = true` on an optional teardown step to keep its failure from failing the run.

A failed required regular step takes precedence over teardown failures. Otherwise, the first
failed required teardown step in step-name order determines the exit code.

| Work | Where to put it |
| --- | --- |
| Archive or publish work required for a successful delivery | Teardown step |
| Summarize regular steps before teardown     | Normal step with dependencies and `all_done` |
| Author-defined side effect whose failure should not fail the run | Lifecycle hook |

Hooks are described in the [manifest reference](manifest-reference.md#pipelinehooks--lifecycle-scripts).
FlowRs attempts scratch cleanup on handled exit unless `--keep-tmp` was supplied.
