# Running a pipeline

```bash
flowrs run <PIPELINE> -i <INPUT_DIR> -w <WORK_DIR> [-t <TASK_ID>] [options]
```

`<PIPELINE>` can be a registered name, a pipeline directory, or a `.flowpkg` file. The input
directory must exist and allow read and search access.

For a local pipeline, use an explicit path such as `./demo`. A bare name such as `demo` checks
the registry before the current directory. Arguments with the `.flowpkg` extension always
select a filesystem path. The same rules apply to `inspect`.

For a single run, use the work directory directly. FlowRs writes outputs, records and logs there.
If `-w` names a new directory, its parent must already exist and be writable. For example,
create `results/` before using `-w results/trial`.

```bash
flowrs run ./demo -i input -w work
```

To compare settings, give each run its own `-t` under a shared work directory. Use a non-empty ID of
up to 64 characters, using ASCII letters, digits, underscores or hyphens. The names `logs`, `tmp`,
`items`, `collections`, and `gather` are reserved task IDs.
For a pipeline declaring `min_quality`, these runs write to `comparison/low` and
`comparison/high` and can reuse matching entries in `comparison/.flowrs-cache`.

```bash
flowrs run ./demo -i input -w comparison -t low  -p min_quality=10
flowrs run ./demo -i input -w comparison -t high -p min_quality=30
```

Keep a standalone run separate from the root used by named tasks. A declared output directory
at the root can replace a task directory. Keep work and scratch outside the input tree so
their writes stay out of the input fingerprint.

Start with the console summary, then use `status.json` and the logs for details.
[Getting started](getting-started.md#read-the-result) explains these files. Use `status.json`
for automation because `run` has no `--json` option.

## Run outcome and exit code

A successful run exits 0 and records `completed` at the top level of `status.json`. A step is
required by default. When a step declares `allow_failure = true`, its failure stays visible in
its row with `status: "failed"` and `allow_failure: true`. The run can still succeed. Downstream
[trigger rules](dependencies.md#trigger-rules) see the actual failure. The step may have left
partial files, so check the row before using its outputs.

The first failed required main execution observed by the scheduler decides the exit code. If
none failed, the first failed required teardown step in step-name order decides it. An invalid
manifest, an unresolvable parameter, a detector failure, or cancellation can still fail the run
independently of step settings.

`on_success` and `on_failure` follow the final run outcome. Each configured `on_error.CODE`
list fires once per distinct resolved error code after retries, including failures allowed by
the manifest. A hook's own failure does not change the outcome.

## Check a pipeline before running

Text inspect shows pipeline identity, steps and dependencies, collection declarations, parameters,
constraints, errors, and hooks. The JSON manifest projection also exposes input patterns and
declared host requirements. Neither mode runs pipeline units.

```bash
flowrs inspect ./demo
flowrs inspect ./demo -i input
flowrs inspect ./demo --check-environment
```

For a source directory, `flowrs check ./demo --json` validates the manifest and declared
program files without executing code or writing files. Review any `buildable_program` warnings
and build those programs before running. A `missing_bash_stdlib` warning means FlowRs helper
functions are unavailable to Bash units. Plain Bash scripts can still run without those helpers.
See [Share a pipeline](distributing.md) for packaging.

Plain `inspect` reads the manifest without launching pipeline units. The `-i` variant reports
fingerprint coverage. It can report zero matches where a run would refuse the inputs, and it
does not parse collections or validate files named in collection rows. Use `--json` with `-i`
for structured fingerprint totals, per-pattern counts, untracked files, and ignored symlinks.
Input reconciliation remains separate from `--check-environment`, so those options cannot be
combined.

## Plan before running

Use `plan` to review the work a run would select, its resolved and detector-dependent parameters,
the input fingerprint, and cache predictions before execution.

```bash
flowrs plan ./demo -i input -w work --json
flowrs plan ./demo -i input -w work -s analyze -e report -p mode=fast
flowrs plan ./demo -i input -w work --resume --json
```

`plan` reviews the selected graph and collection items, parameter values available without detectors,
input reconciliation, and cache state. It creates no work directory or run claim, writes no
`status.json`, and starts no detectors, hooks, or steps. Detector-dependent values and cache predictions
affected by them are shown as unknown. Cache predictions reflect the entries visible while planning.
Protected packages use the same release authorization path as a run.

Teardown has its own instances and layers. It starts after the main graph settles, including
when a main step fails. In JSON, `selection.instances` and `selection.layers` describe the main
graph. `selection.teardown` contains the corresponding arrays when teardown is selected.

With `--resume`, the plan starts from the recorded parameter baseline, selection, and skips, and
identifies eligible completed uncached results for retention. A warning identifies an interrupted
run, and unfinished work is planned according to current cache state. Success emits a plan projection.
A refusal uses the shared diagnostic envelope.

`--check-environment` checks declared tools, language packages, and compiled library
dependencies. Its Python and R probes use the invoking host's interpreters and search paths.
A run adds the pipeline's own executables and language directories. The probes import or
load the named packages, which can execute their initialization code. The report marks
bundled tool and binary checks unavailable when the protected runtime tree is unavailable.
Confirm actual launch and library resolution with a fixture run. Plain inspect, input
reconciliation, and environment inspection support `--json`, each with its own result shape.

A protected package also reports your authorization: whether this machine is allowed, the grant
scope, and when it expires. If access is denied, add `-v` to see the details and contact the
publisher. [Exit codes](exit-codes.md) explains how those failures are classified.

## Choose run options

| Option                     | Effect                                                         |
| -------------------------- | -------------------------------------------------------------- |
| `-i, --input-dir DIR`      | Existing input directory (required)                            |
| `-w, --work-dir DIR`       | Work directory for results and the cache (required)            |
| `-t, --task-id ID`         | Isolate this run's records and logs in `WORK_DIR/ID`           |
| `-c, --config FILE`        | Read flat scalar parameters from a `.toml` file                |
| `-p, --param KEY=VALUE`    | Set a parameter, repeat as needed, overriding `-c` values      |
| `-@, --threads N`          | Set the total thread budget                                    |
| `--max-in-flight N`        | Limit concurrent items for each scattered step                 |
| `-s, --start-step STEP`    | Select this step and its descendants                           |
| `-e, --end-step STEP`      | Select this step and its ancestors                             |
| `-k, --skip-steps STEP...` | Treat the listed steps as prepared                             |
| `--resume`                 | Continue work or run new downstream steps                      |
| `--tmp-dir PATH`           | Put temporary files under PATH instead of `OUT_DIR/tmp`        |
| `--keep-tmp`               | Keep temporary files after the run, otherwise they are removed |
| `-q`, `-v`, `-vv`          | Quiet, debug, or trace messages. `-q` wins                     |

Without `-@`, FlowRs uses the pipeline's `min_threads`, or the available CPU count if no minimum is
declared. A supplied budget below `min_threads` is refused. See
[Dependencies and parallelism](dependencies.md#threads-and-the-budget) for how concurrent steps
and scattered items share that budget.

## Run part of a pipeline

`-s` selects a step and its downstream dependents. `-e` selects a step and its upstream
dependencies. With both, FlowRs selects the steps on paths connecting the endpoints, including
the endpoints themselves. Teardown steps remain selected independently of this range.

```bash
flowrs run ./demo -i input -w work -t slice -s analyze -e report
```

FlowRs loads every collection declared in the manifest, even if only steps outside the slice
use it. A missing, unreadable, or invalid collection file causes exit 65 before any step runs.

For ordinary `depends_on` edges, supply any required results from outside the selected range in
the same task directory. A [gather](dependencies.md#scattering-a-step) must include every
producer it names in the selection. Omitting one exits 64 before hooks, detectors, or status
writes, even if the producer's outputs already exist.

Use `-k` to skip a leaf or teardown, or to supply prepared outputs for an internal step.
The step stays in the graph and downstream triggers count it as successful. Each scalar or
item row records `skipped` with reason `user`. A scattered step's aggregate row says `skipped`
without a reason. Check `skip_steps` for the selected names or `items[].skip_reason` for each item.
FlowRs leaves the skipped step's files alone, even if a cache entry exists.
You are responsible for any inputs its consumers need. Check them before skipping the producer.
Consumers with caching enabled can still restore their own matching results. FlowRs needs
the upstream program files to compute those consumers' cache keys, even for skipped steps.

An unknown name in `-s`, `-e`, or `-k`, or a range that selects no main step, causes exit 64
before FlowRs creates scratch space, runs hooks or detectors, or replaces `status.json`.

## Step outputs

Before every execution attempt, FlowRs removes the step's declared output paths. It recursively
removes declared directories, including their contents. When a step runs again, this removes prior
results at those paths. Each retry clears partial outputs from the preceding attempt before starting.
Files outside declared paths remain unless they are inside a declared output directory.

A cache hit restores outputs without running the step. A step retained by resume or skipped by the
selected run plan does not enter an execution attempt, so this cleanup does not run for it. After a
process exits 0, every declared output must exist or the step fails with exit 120. A final failed
attempt can leave partial files at declared paths, so use the step status to decide whether they are
valid results. The existence check does not validate file contents or other domain-specific
requirements.

## Caching

FlowRs caches results so work can be reused across runs and pipelines. Before a cached step runs,
FlowRs looks for a matching result in `WORK_DIR/.flowrs-cache`. On a hit, it restores the cached
outputs to their declared paths. Regular files use hard links, symlinks are recreated, and directory
outputs are mirrored recursively. On a miss, the step runs and can publish its outputs for later
reuse.

Publication requires every upstream execution in the full dependency chain to complete uncached,
restore a cache entry, or publish a cache entry in this run. A step can still run with upstream
results left in place by a slice, `-k`, or `--resume`. On a miss, its own outputs stay local if
any upstream result lacks that current-run evidence. A matching cache hit can still be restored.

### Turning it on

Only main steps with `trigger_rule = "all_success"` (the default) can use caching.
Set `cache = true` and declare at least one output.

```TOML
[steps.analyze]
exec = "analyze.sh"
label = "Analyze inputs"
cache = true
outputs = ["${OUT_DIR}/analysis.txt"]
```

`outputs` is required because a cache entry needs to know which files to restore.

If you cannot say exactly which files a step produces — because it decides at run time — declare a
subdirectory instead, such as `${OUT_DIR}/foo/`, and the whole directory is cached as one unit.

Cached scalar outputs must live under `${OUT_DIR}`. Cached scattered outputs must live under
`${ITEM_OUT}`. `${TMP_DIR}` and `${ITEM_TMP}` are temporary and cannot be declared outputs.

### Filesystem requirement

Regular-file outputs use hard links when FlowRs restores or publishes cache entries. Symlinks are
recreated, and directory outputs are mirrored entry by entry. Hard links work on most filesystems,
including NFS and Lustre. Some FUSE filesystems do not support them. When a hard-link attempt fails,
FlowRs warns, disables caching for the rest of the run, and continues executing steps.

### How FlowRs matches a cache entry

FlowRs gives every cached step an identity. Change any of the following and the identity changes, so
the entry no longer matches:

- The input fingerprint — relative paths, file sizes, file modification times, directory names
  when whole-tree tracking is configured, and regular-file symlink targets. Broken symlinks are
  warned about and excluded. Symlinks to
  directories or special files are refused. FlowRs does not hash file contents
- The step's script
- The paths declared in `outputs`
- The resolved values of the parameters listed in `cache_key`
- The execution identities of upstream steps — changes to their hashed computation contracts
  propagate to downstream identities
- For scattered steps, the parsed collection and item identity
- For a gather, the producer names in the order listed in `gather` and their collection digests.
  Renaming or reordering producers changes the gather's key and can invalidate downstream cache entries.
- For protected releases, the signed runtime identity

A new tool version, a different thread count, or a parameter omitted from `cache_key` on every
cached step whose outputs it affects does not change the identity. FlowRs cannot see those
influences, so keeping them stable is your job. Producer metadata such as pipeline versions and
step labels is not part of cache equality.

List each parameter in the `cache_key` of every cached step whose outputs it affects. When an
uncached producer feeds a cached descendant, declare the relevant parameters on that descendant.

When `[pipeline.input].include` is present, only matching files contribute to the fingerprint.
FlowRs still traverses directories to find matches, but does not stat unmatched files. Directory
existence and listings are outside the declared input set. Reads outside the patterns can reuse stale
cached results, so declare every file a step reads and record external result-affecting parameters
in each affected cached step's `cache_key`. Use `flowrs inspect PIPELINE -i INPUT_DIR` to review
the tracked and untracked files.

### The cache belongs to the work directory

The cache is scoped to the work directory, not to a task. Three things follow:

- **A new `-t` still reuses earlier results.** Task IDs do not partition the cache.
- **Concurrent tasks do not share in-flight work.** Two runs that both miss the same entry each
  execute it. The first to finish publishes. The other keeps its own outputs and does not publish.
- **A new task ID does not force recomputation.** The cache is still there. To recompute, remove
  entries or use a different work directory.

### Clearing the cache

FlowRs never prunes. `.flowrs-cache` keeps growing as you run more, so this is yours to manage.

Clearing means removing entries from `.flowrs-cache`. That does not remove run outputs. A later run
recomputes whatever it needs.

Do not clear the cache while another run is using it. When a step uses an upstream result restored
or published in this run, FlowRs checks that publication's generation. If it changes or disappears,
the step reports `CACHE_INPUT_CHANGED` (121), even if a matching cache key is later published
again. Check that no run is using the work directory before removing cache entries.

### Outputs are write-once

Treat published outputs as read-only. A hard-linked regular file is shared by the cache and any
runs linked to that entry. An in-place edit through any of those paths changes the file for all of
them without invalidating the cache. FlowRs leaves file permissions unchanged.

If you or a downstream step need to edit a file, copy it to a separate path first. Use `${TMP_DIR}`
for a temporary copy or the downstream step's own output path for a persistent result. Replacing
the file at its original run path detaches it from the shared file, and a later cache hit can
overwrite that replacement.

## Resume

Use `--resume` to continue the same work in the same output directory. It lets you repair a
failed step after hours of upstream processing. It also lets you extend a finished pipeline
with a downstream step and run just the work still needed.

For example, suppose `prepare` succeeded, `process` failed because of its `mode` parameter,
and you later add a `report` step that depends on `process`.

```bash
# Retry process with the corrected parameter and keep the completed preparation.
flowrs run ./demo -i input -w work --resume -p mode=correct

# After adding report to the manifest, reuse the completed work and the corrected value.
flowrs run ./demo -i input -w work --resume
```

Confirm that the previous process and its children have exited. On shared storage, check the
scheduler or the original host. FlowRs cannot verify a remote process and may remove its claim.

### What the record supplies

- Use the same `-w` and, if used, the same `-t`. Resume requires a matching `pipeline.name`
  and an accepted parameter set in `status.json`.
- `-p` and `-c settings.toml` override recorded writable parameters. Readonly values come from
  current defaults. Removed parameters are ignored with a warning. Supply renamed values explicitly.
- FlowRs applies the saved slice and `-k` exclusions to the current manifest. Leave `-s`, `-e`
  and `-k` off the resume command. New steps participate inside that selection. An old `-e`
  can exclude a newly appended step. A saved skip covers new items too.
- Set resource, scratch and logging options again as needed.

### What runs again

| Work | Resume behavior |
| --- | --- |
| Completed uncached step or item under `all_success` | Retain it when dependencies are satisfied and every declared output exists. With no declarations there is no file check. |
| Failed, unfinished, new, or missing work | Schedule it under the current trigger rules. Missing uncached results also invalidate dependent work. |
| Cached step | Look up the current identity. Restore a hit or execute a miss. |
| Gather | Reevaluate it if a gathered collection changed, even if the only change was removing an item. Eligible uncached items keep their results. |
| Other trigger rules and teardown | Reevaluate them on each invocation. Recorded user skips still apply. |

Retained rows show `skipped` with reason `resume` and keep the earlier execution timings and
exit code when available.
A change to a parameter, script, profile, input, or version alone does **not** refresh
completed uncached results. The existence check cannot establish that a file contains
the right data. If a correction should change completed work, start a fresh run.
Use a new work directory to avoid shared cache hits as well.

### If resume fails during setup

During setup, FlowRs copies the previous `params`, `input_fingerprint` and `collections` into a
provisional `status.json`. It records the current values when the execution plan is ready.
If setup fails first, for example because `-@` is below `min_threads` or a detector fails,
the failed record can have a new `started_at` and still show the previous values.
Fix the setup error and repeat any intended `-p` and `-c` overrides on the next `--resume`.

## Cancel a run

Press `Ctrl-C` or send `SIGTERM`, `SIGHUP`, or `SIGQUIT` to cancel the run and stop its running steps.

The exit code is 128 + signal — 130 for `Ctrl-C`. If a required step's failure already decided the outcome
before the cancellation, that failure's code stands.

A cancelled step behaves in three ways:

- It cannot turn cancellation into success, even with `allow_failure = true`
- Downstream steps still see it as failed, because its outputs may be incomplete
- `status.json` records its status as cancelled

Regular and teardown steps still waiting their turn do not start. The `stop_cause` field in
status.json records which signal arrived.

If a protected-release run loses its active server lease, FlowRs exits 80 and records
`stop_cause: "LEASE_LOSS"` with the renewal error. An earlier required step failure keeps its
exit code.

An internal scheduler error also stops unfinished work. Running step rows become `cancelled`, and
pending rows become `skipped` with `skip_reason: "cancelled"`. The run is `failed` and records the
error in `failure`, but this path does not set `stop_cause` because no external cancellation caused
it.

### Hooks

Cancellation does not fire `on_error`.

If the lifecycle has started, `on_failure` runs with `TMP_DIR` intact, and hooks are allowed to finish.

## Temporary files

Each run creates its own directory under `OUT_DIR/tmp/`, and steps reach it through `TMP_DIR`.

`--tmp-dir` changes the base, but every run still gets its own subdirectory.

Scattered steps also receive `ITEM_TMP`, a scratch directory unique to that step and item, nested
under the run's `TMP_DIR`. Use `ITEM_OUT` for item results that other steps or a gather step need.

The temporary files are removed when the run ends — `on_success`, `on_failure`, and on a handled
cancellation. To keep them for debugging, add `--keep-tmp`:

```bash
flowrs run ./demo -i input -w work -t debug --keep-tmp
```

FlowRs prints the retained path when the run ends. It stores logs in `LOG_DIR` and declared results
in `OUT_DIR` or `ITEM_OUT`.

## If FlowRs hangs or exits unexpectedly

If filesystem I/O stops responding, a run can appear stuck. Wait for access to return and for the
previous FlowRs process to exit before using `--resume` on that work directory.
