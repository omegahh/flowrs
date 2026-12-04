# Running a pipeline

```bash
flowrs run <PIPELINE> -i <INPUT_DIR> -w <WORK_DIR> [-t <TASK_ID>] [options]
```

`<PIPELINE>` can be a registered name, a pipeline directory, or a `.flowpkg` file. The input
directory must exist and allow read and search access.

Without `-t`, FlowRs uses `WORK_DIR` as the run's `OUT_DIR`. With `-t TASK_ID`, it uses
`WORK_DIR/TASK_ID`. Each task keeps its records, logs, and outputs in its own directory. FlowRs
creates the work directory after validating the command.

The cache lives in `WORK_DIR/.flowrs-cache` and is shared across task IDs.

For example, run a pipeline with an explicit task ID and thread budget:

```bash
flowrs run demo -i input -w work -t run001 -@ 8
```

Start with the console summary, then use `status.json` and the logs for details. The
[Getting started](getting-started.md#read-the-result) explains these files. Use `status.json`
for automation because `run` has no `--json` option.

## Run outcome and exit code

Two things tell you how a run ended: the top-level `status` and the exit code. Success is
`completed` and 0. Anything else is `failed`. An unhandled failure in the main pipeline takes
precedence over teardown failures. If the main pipeline has none, the first unhandled teardown
failure in step-name order supplies the exit code. When Ctrl-C determines the run result, the exit
code is 130.

**What counts as handled.** A downstream step can handle a failure when it has a direct `depends_on`
edge and declares `trigger_rule = "one_failed"` or `"all_failed"`. The handler must actually run.
Dependencies stay within regular work or the teardown phase, so a failure can only be handled in
its own phase. A handler's failure also remains unhandled unless another downstream step absorbs it.

Errors outside the step graph have no handler. A failing detector, an unresolvable parameter, or an
invalid manifest fails the run outright.

**Handled failures stay on the record.** The step still shows `failed` in `status.json`, with its
exit code and reason. Read the top-level `status` to judge the run, not the presence of failed
rows — a successful run can contain them.

**Hooks.** `on_success` and `on_failure` follow the final outcome. `on_error.CODE` fires once per
distinct error code, even when a handler later absorbed that failure, because the error did happen.
A hook's own failure does not change the outcome.

## Check a pipeline before running

`inspect` shows you what is inside a pipeline: its steps, how they depend on each other, and its
parameters.

```bash
flowrs inspect demo
flowrs inspect demo --check-environment
flowrs inspect demo -i input
```

These commands do not run pipeline steps. They read the manifest, and the environment mode probes the
host. Add `--json` for scripted use with the manifest and environment modes. `inspect -i` is a
plain-text reconciliation and cannot be combined with `--json` or `--check-environment`.

`--check-environment` reports what this machine is missing: tools, language packages, shared
libraries. Tools bundled inside a protected package are not visible to it, and it says so.

A protected package also reports your authorization: whether this machine is allowed, the grant
scope, and when it expires. If access is denied, add `-v` to see the details and contact the
publisher. [Exit codes](exit-codes.md) explains how those failures are classified.

## Choose run options

| Option                     | Effect                                                         |
| -------------------------- | -------------------------------------------------------------- |
| `-i, --input-dir DIR`      | Existing input directory (required)                            |
| `-w, --work-dir DIR`       | Work directory for results and the cache (required)            |
| `-t, --task-id ID`         | Isolate this run's records and logs in `WORK_DIR/ID`           |
| `-c, --config FILE`        | Read parameters from JSON, TOML, or `KEY=VALUE` lines          |
| `-p, --param KEY=VALUE`    | Set a parameter, repeat as needed, overriding `-c` values      |
| `-@, --threads N`          | Set the total thread budget                                    |
| `--max-in-flight N`        | Limit concurrent items for each scattered step                 |
| `-s, --start-step STEP`    | Select this step and its descendants                           |
| `-e, --end-step STEP`      | Select this step and its ancestors                             |
| `-k, --skip-steps STEP...` | Skip the listed steps while retaining the graph                |
| `--resume`                 | Continue the recorded run in the same output directory         |
| `--tmp-dir PATH`           | Put temporary files under PATH instead of `OUT_DIR/tmp`        |
| `--keep-tmp`               | Keep temporary files after the run, otherwise they are removed |
| `-q`, `-v`, `-vv`          | Quiet, debug, or trace messages. `-q` wins                     |

Without `-@`, FlowRs uses the pipeline's `min_threads`, or the available CPU count if no minimum is
declared. A supplied budget below `min_threads` is refused. See
[Dependencies and parallelism](dependencies.md#threads-and-the-budget) for how concurrent steps
and scattered items share that budget.

## Run part of a pipeline

`-s` sets where to start and `-e` where to stop. With only `-s`, FlowRs runs that step and
everything after it. With only `-e`, it runs everything up to that step. With both, it runs the
steps between those endpoints.

```bash
flowrs run demo -i input -w work -t slice -s analyze -e report
```

Steps outside the range do not run, and FlowRs does not produce what they would have produced —
those files must already exist. That is why this is normally used to continue from where an earlier
run left off.

`-k` works differently: it skips the named steps but treats them as already run, so steps that
depend on them still go ahead.

## Caching

FlowRs caches results so work can be reused across runs and pipelines. Before a cached step runs,
FlowRs looks for a matching result in `WORK_DIR/.flowrs-cache`. On a hit, it restores the cached
outputs to their declared paths. Regular files use hard links, symlinks are recreated, and directory
outputs are mirrored recursively. On a miss, the step runs and FlowRs publishes its outputs to the
cache for later reuse.

### Turning it on

Add `cache = true` and declare `outputs`:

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
- The parameters listed in `cache_key`
- The execution identities of upstream steps — changes to their hashed computation contracts
  propagate to downstream identities
- For scattered steps, the parsed collection and item identity
- For protected releases, the signed runtime identity

A new tool version, a different thread count, or a parameter omitted from `cache_key` on every step
whose outputs it affects does not change the identity. FlowRs cannot see those influences, so keeping
them stable is your job. Producer metadata such as pipeline versions and step labels is not part of
cache equality.

List each parameter in the `cache_key` of every step whose outputs it affects. Upstream execution
identities carry those declared effects to cached descendants.

When `[pipeline.input].include` is present, only matching files contribute to the fingerprint.
FlowRs still traverses directories to find matches, but does not stat unmatched files. Directory
existence and listings are outside the declared input set. Reads outside the patterns can reuse stale
cached results, so declare every file a step reads and record external result-affecting parameters in
`cache_key`. Use `flowrs inspect PIPELINE -i INPUT_DIR` to review the tracked and untracked files.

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

Do not clear the cache while another run is using it. A step that is reading an entry when it is
removed or replaced reports `CACHE_INPUT_CHANGED` (121). FlowRs records the cache publication
generation it observed and detects when that publication changes or disappears, even if a matching
cache key is later published again. Check that no run is using the work directory before removing
cache entries.

### Outputs are write-once

Regular-file outputs and their cache copies share a file through hard links. After a run finishes,
keep cached outputs write-once:

- **Editing a regular file in place** changes the cached copy too. FlowRs recreates symlinks instead
  of hard-linking them.
- **Replacing a regular-file output with a new file** detaches it from the cache. The next cache hit
  restores the cached content over it.
- **Writing to an upstream step's declared output from downstream** corrupts that step's cache
  entry.

Use `${TMP_DIR}` for anything temporary.

## Resume

### Why resume exists

A pipeline can run for hours or days. If a reboot or a full disk cuts a run short, resume keeps
completed uncached work when it declares no outputs or all declared output paths still exist. It
retries steps that failed, never started, or lost a declared output.

### Resume a run

Run the same pipeline again with the same input directory, work directory, and task ID. If you left
out `-t` the first time, leave it out again.

```bash
flowrs run demo -i input -w work -t run001 --resume
```

Resume needs a prior `status.json` in the output directory and a matching `pipeline.name`. It reapplies
the step selection that run recorded, so every recorded `-s` or `-e` endpoint must still exist.
Combining `--resume` with `-s`, `-e`, or `-k` is an error.

### What resume reuses

Two things come from the record: the resolved parameters, and the step selection. Everything else is
a setting of the invocation, and you supply it again as you want it for this run — `-@`,
`--max-in-flight`, `--tmp-dir`, `--keep-tmp`, `-q`/`-v`. Passing `-p` or `-c` overrides the recorded
parameter values.

Rerunning after an interrupted run with nothing else changed is the straightforward case: run the
command above and resume handles it.

The sections below explain which work can be retained after common changes.

### After editing the manifest

Debugging a pipeline usually means editing `manifest.toml` — adding a step, fixing a script,
changing a dependency.

- **A new selected step runs.** It has no recorded result, so resume executes it. The recorded step
  selection can exclude a newly added step.
- **An edited script does not re-run for an uncached completed step when it declares no outputs or
  all its declared output paths still exist.** Resume does not compare the script with the recorded
  run. If any declared output is missing, the step runs again. Resume checks path existence, not
  output contents.
- **A cached step looks up a new identity.** An edited script, a changed `cache_key` parameter, or a
  moved output gives it a different identity: it restores a matching entry if the cache already
  holds one, and executes on a miss.
- **A changed dependency** can push a downstream step back into execution or leave it skipped,
  depending on whether its upstream still counts as satisfied.

If you edited the script of an uncached step and it declares no outputs or its declared outputs all
exist, resume keeps the prior result. Run with a new task ID when the step must execute under the
changed script regardless of its outputs. Cached steps still reuse entries that match.

### After changing a parameter

Pass the corrected value with `-p` or `-c`. It is applied on top of the recorded set.

- **A cached step gets a new identity when one of its `cache_key` values changes or an upstream
  execution identity changes.** FlowRs restores a matching entry or executes on a miss. List a
  parameter in the `cache_key` of each step whose outputs it affects so the change propagates to
  cached descendants.

- **An uncached completed step with no declared outputs or all declared outputs present does not
  re-run** because a parameter changed. A missing declared output makes it run again.

So changing a parameter does not automatically refresh every step that reads it. Before overriding,
check which steps list that parameter in `cache_key`. If many steps read it, or you are unsure,
start a fresh run.

### After changing input files

Input fingerprints include relative paths, file sizes and file modification times, directory names
when no input patterns are declared, and regular-file symlink target state. Broken symlinks are
warned about and ignored. Files beginning with `.nfs` are ignored because NFS creates them as ghost
files after an open file is unlinked. Symlinks to directories or special files fail fingerprinting.
Changes to tracked metadata change every cached step's input identity, so each restores a matching
entry if the cache holds one and executes otherwise.
FlowRs does not hash file contents. An in-place edit that preserves a file's size and modification
time can reuse the previous identity.

**Uncached steps behave differently.** A step that completed last time keeps its outputs, whatever
the input directory now contains, if it declares no outputs or all its declared output paths still
exist. If an output is missing, the step runs again using the current input. If the bad input reached
an uncached step and its outputs remain, cleaning the directory does not repair that step's result.
Start a fresh run when the bad input may have touched uncached work.

## Cancel a run

Press `Ctrl-C` or send `SIGTERM`, `SIGHUP`, or `SIGQUIT` to cancel the run and stop its running steps.

The exit code is 128 + signal — 130 for `Ctrl-C`. If an unhandled failure already decided the outcome
before the cancellation, that failure's code stands.

A cancelled step behaves in three ways:

- It does not leave behind a failure that a failure handler could absorb
- Downstream steps still see it as failed, because its outputs may be incomplete
- `status.json` records its status as cancelled

Regular and teardown steps still waiting their turn do not start. The `stop_cause` field in
status.json records which signal arrived.

If a protected-release run loses its active server lease, FlowRs exits 80 and records
`stop_cause: "LEASE_LOSS"` with the renewal error. An earlier unhandled pipeline failure keeps its
exit code.

An internal scheduler error also stops unfinished work. Running step rows become `cancelled`, and
pending rows become `skipped` with `skip_reason: "cancelled"`. The run is `failed` and records the
error in `failure`, but this path does not set `stop_cause` because no external cancellation caused
it.

### Hooks and a second signal

Cancellation does not fire `on_error`.

If the lifecycle has started, `on_failure` runs with `TMP_DIR` intact, and hooks are allowed to finish.

A second `Ctrl-C` forces exit immediately: no waiting for hooks, and no final `status.json`.

`SIGKILL`, power loss, and machine resets cannot be handled — no process can handle them.

## Temporary files

Each run creates its own directory under `OUT_DIR/tmp/`, and steps reach it through `TMP_DIR`.

`--tmp-dir` changes the base, but every run still gets its own subdirectory.

Scattered steps also receive `ITEM_TMP`, a scratch directory unique to that step and item, nested
under the run's `TMP_DIR`. Use `ITEM_OUT` for item results that other steps or a gather step need.

The temporary files are removed when the run ends — `on_success`, `on_failure`, and on a handled
cancellation. To keep them for debugging, add `--keep-tmp`:

```bash
flowrs run demo -i input -w work -t debug --keep-tmp
```

FlowRs prints the retained path when the run ends. It stores logs in `LOG_DIR` and declared results
in `OUT_DIR` or `ITEM_OUT`.

## If FlowRs hangs or exits unexpectedly

A blocked filesystem call can make FlowRs appear frozen, often when a network filesystem such as
NFS stops responding. A failing local disk can behave the same way.

Supervised cache filesystem operations have a five-minute idle timeout, reset whenever the worker
reports progress. On timeout, FlowRs gives the worker five seconds to stop. If it remains stuck,
FlowRs exits and retains the run claim and scratch rather than cleaning up beneath a live writer.
The final `status.json` may be incomplete. After filesystem access returns and all processes from
the old run have exited, `--resume` can recover the run. Without `--resume`, FlowRs reports the
directory as in use. Other filesystem work, including input fingerprinting and package extraction,
may remain blocked beyond this cache-operation timeout.

In rare cases a process sits in an uninterruptible kernel wait, and even `kill` has to wait for it
to come out.
