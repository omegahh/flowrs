# Running FlowRs

## Contents

- Commands
- Create, check, and inspect
- Plan before running
- Run options
- Step output behavior
- Package access and slices
- Resume, threads, scatter, and cache
- Cancellation, scratch, packaging, and registry

## Commands

Use the command that matches the operation:

| Command                                       | Operation                                                           |
| --------------------------------------------- | ------------------------------------------------------------------- |
| `flowrs create NAME`                          | Create a scaffold                                                   |
| `flowrs create NAME --update`                 | Refresh FlowRs-provided scaffold files                              |
| `flowrs check DIR`                            | Validate a source directory without executing code or writing files |
| `flowrs check DIR --compile FILE.flowpkg`     | Check, build if a Makefile exists, and write a plaintext package    |
| `flowrs inspect PIPELINE`                     | Show the manifest projection                                        |
| `flowrs inspect PIPELINE -i INPUT_DIR`        | Reconcile declared inputs against a directory                       |
| `flowrs inspect PIPELINE --check-environment` | Check declared host tools and libraries                             |
| `flowrs plan PIPELINE ...`                    | Preview selection, parameters, inputs, and cache predictions        |
| `flowrs registry add PATH [--name NAME]`      | Register a directory or package                                     |
| `flowrs registry list [--detailed] [--json]`  | List registered pipelines                                           |
| `flowrs registry remove NAME`                 | Remove a registration                                               |
| `flowrs run PIPELINE ...`                     | Execute a pipeline                                                  |

`PIPELINE` accepts a registered name, a directory, or a `.flowpkg` path. Use `./demo` for a local
directory. A bare name checks the registry before the current directory, while an argument with
the `.flowpkg` extension always selects a filesystem path. Read the run result from
`status.json`. For run failures, use the ordered guide in
[Troubleshooting FlowRs pipelines](troubleshooting.md). For machine-readable checks and
inspection, see [Exit codes and diagnostics](exit-codes.md#json-envelope).

## Create

```bash
flowrs create demo -d "Example pipeline"
flowrs create demo --update
```

The scaffold includes the standard library and language configuration. `--update` refreshes
FlowRs-provided files while preserving the manifest, steps, sources, and build files. Add
executables under `steps/`, detectors under `bin/`, and hooks under `hooks/`.

## Check and inspect

```bash
flowrs check ./demo --json
flowrs inspect ./demo
flowrs inspect ./demo --json
flowrs inspect ./demo --check-environment
```

`flowrs check` takes a source directory. It validates the manifest, graph, parameter declarations,
and declared files under `steps/`, `bin/` (detectors), and `hooks/` without running any code or
writing files. Missing interpreted scripts (`.sh`, `.bash`, `.py`, `.R`, `.r`) are errors. A missing
direct program is an error unless a `Makefile` exists. In that case the check emits a
`buildable_program` warning and can exit 0. Build the program before attempting a source run.
If a present Bash unit has no `stdlib/bash/flowrs.sh`, the check emits a `missing_bash_stdlib`
warning. FlowRs helper functions will be unavailable, while plain Bash scripts remain valid.
Test actual launch, including executable permissions, with a fixture.

Use `flowrs inspect PIPELINE -i INPUT_DIR` on a representative fixture. It reports how many files
and bytes enter the input fingerprint. With include patterns, the first match gets credit for each
file. Add `--json` for fingerprint totals, per-pattern counts, untracked files, and ignored
symlinks. The reconciliation JSON has a separate shape from the manifest projection. Compare the
report with the README's `## Inputs` section and check untracked files for data your steps actually
read. Reconciliation cannot be combined with `--check-environment`. It does not validate collection
rows or referenced data files. Exercise the pipeline on the fixture to check its columns and contents.

The JSON manifest projection includes pipeline settings, input patterns, collections, requirements,
steps, parameters, constraints, errors, and hooks. Text mode shows identity and source first, then
the manifest sections it renders. Protected packages also show access details, including the server
and customer names, whether this machine is allowed, any remaining run quota, and the access expiry.
Inspection remains available when the run quota is exhausted. A refusal preserves the basic
information and ends with an error on stderr. Send the publisher that error and the package version.
Use `-v` to include technical IDs and fingerprints.

For ELF checks, install `readelf` (binutils) and put `ldconfig` on PATH. Inspection reads dependency
metadata without executing pipeline binaries. It checks direct and transitive library presence,
not symbol or version compatibility. `$ORIGIN` expands. `$LIB` and `$PLATFORM` do not, so paths
using those tokens can produce missing-library reports.

## Plan before running

```bash
flowrs plan ./demo -i input -w work --json
flowrs plan ./demo -i input -w work -s analyze -e report -p mode=fast
flowrs plan ./demo -i input -w work --resume --json
```

Use `plan` to review the selected graph and collection items, parameter values available without
detectors, input reconciliation, and cache state. Planning creates no work directory or run claim,
writes no `status.json`, and starts no detectors, hooks, or steps. Detector-dependent parameter
values and cache predictions affected by them appear as unknown. Cache predictions reflect entries
visible at planning time.

Protected packages use the same release authorization path as a run. With `--resume`, the plan uses
the recorded parameter baseline, selection, and skips, then identifies completed uncached results
eligible for retention. A warning identifies an interrupted run. Unfinished work is planned against
the current cache state. Success emits a plan projection. A refusal uses the shared diagnostic
envelope.

Read `selection.instances` and `selection.layers` for the main graph. When `selection.teardown`
is present, its own instances and layers run after the main graph settles, including after a main
step fails.

| Command         | Additional flags                                                     |
| --------------- | -------------------------------------------------------------------- |
| `create`        | `-d, --description TEXT`, `--update`                                  |
| `check`         | `--json`, `--compile FILE.flowpkg`, `--author NAME` with `--compile` |
| `inspect`       | `-i, --input-dir DIR`, `--check-environment`, `--json`                |
| `plan`          | `--json`, run selection and parameter options                         |
| `registry add`  | `--name NAME`                                                        |
| `registry list` | `-d, --detailed`, `--json`                                            |

Use `-h, --help` on each command and `flowrs -V, --version` for the installed version.

## Run

```text
flowrs run PIPELINE -i INPUT_DIR -w WORK_DIR [options]
```

Required flags:

| Flag                  | Rule                                                                                |
| --------------------- | ----------------------------------------------------------------------------------- |
| `-i, --input-dir DIR` | Existing input directory with read and search (execute) permission                  |
| `-w, --work-dir DIR`  | Writable work directory. FlowRs can create it if the parent exists and is writable. |

Identity and parameters:

| Flag                    | Rule                                                                                |
| ----------------------- | ----------------------------------------------------------------------------------- |
| `-t, --task-id ID`      | Optional non-empty ID of up to 64 characters, using ASCII letters, digits, `_`, or `-`. Reserved IDs are listed below. Output goes to `WORK_DIR/ID/`. |
| `-p, --param KEY=VALUE` | Repeatable override that takes precedence over config                               |
| `-c, --config FILE`     | Flat `.toml` file with top-level scalar parameters                                  |

Omit `-t` for a standalone run. To compare runs, choose distinct task IDs under a shared `-w`
so matching cache entries can be reused. Within the allowed character set, `logs`, `tmp`, `items`,
`collections`, and `gather` are reserved. Keep the standalone run separate from that root because
its declared outputs can replace task directories. Keep `-w` and any custom `--tmp-dir` separate
from `-i` to protect inputs and keep run writes out of the input fingerprint.

Execution:

| Flag                       | Rule                                                                              |
| -------------------------- | --------------------------------------------------------------------------------- |
| `-@, --threads N`          | Whole thread budget. Defaults to the pipeline minimum or CPU count.                 |
| `--max-in-flight N`        | Non-zero cap on concurrent items of one scattered step                            |
| `-s, --start-step STEP`    | Keep the chosen step and downstream steps                                         |
| `-e, --end-step STEP`      | Keep the chosen step and upstream steps                                           |
| `-k, --skip-steps STEP...` | Skip named steps and treat their outputs as prepared                              |
| `--resume`                 | Continue unfinished work or run new downstream steps in the same output directory |
| `--tmp-dir PATH`           | Scratch base directory instead of `OUT_DIR/tmp`. Each run gets its own subdirectory. |
| `--keep-tmp`               | Retain scratch after success, failure, or handled cancellation                    |

Output flags are global:

| Flag            | Rule                                         |
| --------------- | -------------------------------------------- |
| `-q, --quiet`   | Show errors, failures, and cancellation only |
| `-v, --verbose` | Add debug lines. Repeat as `-vv` for trace.  |

`-q` takes precedence over `-v`. FlowRs locks a task's output directory while the run is active.
Do not run two processes against the same task directory.

## Step outputs

Before every execution attempt, FlowRs removes the step's declared output paths. A declared
directory is removed recursively, including files beneath it that were not listed separately.
When a step runs again, this removes its previous results at those paths. Each retry clears the
preceding attempt's partial outputs before starting. Files outside declared paths remain unless
they are inside a declared output directory.

A cache hit restores declared outputs without running the step. A step retained by resume or skipped
by the selected run plan does not enter an execution attempt, so this cleanup does not run for it.
After a process exits 0, every declared output must exist or the step fails with exit 120. A final
failed attempt can leave partial files at declared paths, so use the step status to decide whether
they are valid results. Existence does not check file contents or other domain-specific requirements.

## Package access

A supplied `.flowpkg` may need access configured by its publisher. If FlowRs reports an access
failure or cannot open a package group, do not change the artifact or invent credentials. Send the
publisher the exact error, package version, and exit code.

Exit 79 or a message that no access is available means the current runner cannot use that package.
If a message says a group could not be opened or decrypted, the access material may not have
authenticated that group, or the package may be incomplete. Pipeline edits will not resolve either
cause. Report the exact error and package version to the publisher.

When protected-release setup fails before steps start, exit 64 means local access configuration is
missing or invalid. Check `FLOWRS_RELEASE_SERVER`, `FLOWRS_RELEASE_CA`, and `FLOWRS_IDENTITY`.
Exit 70 indicates a connection or server-response problem. Give the publisher or its support
contact the exact error and correlation ID when one is present.

## Slices

`-s` selects a step and its descendants. `-e` selects a step and its ancestors. With both,
use their intersection. `-k` skips named steps while preserving graph edges. Use `--resume`
without any of these flags. An unknown step or a range selecting no main step exits 64 before
hooks, detectors, or status writes. Any existing `status.json` still describes the prior run.
Teardown steps remain selected and run after the main steps settle. Teardown dependencies and
trigger rules apply among teardown steps.

FlowRs loads every declared collection before running steps, including those used only
outside the slice. On exit 65 for a collection, check that the file named in the error is
readable and valid. Resolve relative source paths against the input directory supplied with `-i`.

Include every producer named by a selected `gather`. Omitting one exits 64 before hooks,
detectors, or status writes. For `merge` with `gather = ["align"]`, use `-e merge` to include its
producers. To reuse prepared alignments, first verify each item's files in the task directory,
then use `-s align -e merge -k align`. A skipped producer still belongs to the selected graph.

Use `-k` for leaves or teardown steps you want to omit, or when you have already prepared
an internal step's results. Downstream triggers count it as successful. FlowRs skips the
producer's output checks, cleanup and cache restoration. Verify the files its consumers need.
Cached consumers can still restore matching results and need the upstream program files to
compute their cache keys.

## Resume

Use `--resume` to finish failed or interrupted work or run new downstream steps after success.
For example, fix a writable parameter used by a failed step with
`flowrs run ./demo -i input -w work --resume -p mode=correct`. After adding a downstream
step, repeat with `--resume` alone to keep the corrected value. An existing `-e` endpoint
can exclude a new step. Confirm that the previous run and its child processes have exited.
On shared storage, check the scheduler or the host that ran the job. FlowRs cannot check
another host's processes and `--resume` can remove that host's task claim.

Use the same pipeline and task directory. If the previous invocation omitted `-t`, omit it again.

```bash
flowrs run PIPELINE -i INPUT_DIR -w WORK_DIR -t RUN_ID --resume
```

### What resume compares

The pipeline name must match and the prior `status.json` must contain accepted `params`. Resume
reapplies the saved slice and `-k` exclusions to the current manifest. If an endpoint or excluded
step was removed, start a new task. Supply `--resume` without `-s`, `-e`, or `-k`. New steps inside
the selection participate. Explicit skips apply to the whole named step, including new scatter
items. Check `skip_steps` for the names and individual execution rows for `skip_reason: "user"`.
The aggregate row for a user-skipped batch omits `skip_reason`.

New `-p` and `-c` values override saved writable parameters. A [profile change](manifest.md#profiles)
can leave earlier defaults in place. Readonly parameters use current manifest defaults, including
profile defaults, and reject explicit overrides.

Resume retains completed uncached `all_success` steps with satisfied dependencies when they
declare no outputs or all declared output paths still exist. It does not verify output contents.
Missing outputs cause the step and its dependents to be reconsidered.
Cached steps check their current identities, conditional steps are reevaluated,
and teardown runs again except for prior user skips. Interpret drift warnings as follows.

| Changed value                   | Consequence                                                                                                                                           |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Input fingerprint               | Retained steps keep outputs from the recorded inputs. Each cached step looks up a key for the current fingerprint.                                    |
| Parameter listed in `cache_key` | Eligible uncached results keep their old outputs. Cached steps restore a matching entry for the new value or execute.                                 |
| FlowRs or pipeline version      | Eligible completed steps stay in place. A version bump alone preserves cache keys.                                                                    |
| Collection digest               | Every cached item checks a new key for the whole batch. Eligible uncached items can keep their outputs. Gathers over changed batches are reevaluated. |
| Resolved profile                | Retained steps keep outputs from the previous profile.                                                                                                |

A downstream step can consume an older retained output. On a cache miss, results computed
from retained inputs stay local. Use a new task when you need to avoid retaining prior step
results. Tasks under the same `-w` share cache entries.

If setup fails, repeat any intended `-p` and `-c` overrides on the next resume. A new
`started_at` can appear while `params`, `input_fingerprint`, and `collections` still describe
the previous run. See [Failure and resume](status-json.md#failure-and-resume).

## Threads and scatter

`-@` limits the total threads granted to running steps and detectors. A fixed `threads = N`
execution receives N threads, capped by the run budget. FlowRs grants ready fixed thread requests
when they fit, then divides the remaining capacity among ready `threads = "auto"` steps according
to `threads_weight`. Each auto step receives at least one thread. Any remaining threads go to the
largest fractional shares. With `-@ 8`, a fixed two-thread step beside one auto step receives two
threads, and the auto step receives six.

Requests that do not fit wait while smaller requests may start. Running allocations stay fixed
until completion releases capacity. These rules also apply to teardown. Detectors share capacity
equally, and new detectors can start as executions finish. Pass the supplied `THREADS` value to tools.

`--max-in-flight` counts items of one logical scattered step. It is a queue bound and does not
replace the thread budget. An auto scattered step divides one logical share among its eligible
items. A fixed count applies to each item. Effective concurrency is bounded by both limits. Items
launch in collection-file order. Scattered outputs belong below `${ITEM_OUT}`. Scratch unique to a
step and item belongs under `${ITEM_TMP}`. A gather waits for the named scattered batches and reads
`${FLOWRS_GATHER_MANIFEST}`.

## Cache

```toml
[steps.align]
cache = true
cache_key = ["reference", "quality"]
outputs = ["${OUT_DIR}/aligned.bam"]
```

The cache identity includes the executable, tracked input metadata, resolved values of parameters
listed in `cache_key`, output scope and paths, collection and item identity, and relevant upstream
steps, including uncached steps. A step's own name, its label and the pipeline name and version
are metadata. A gather also hashes the producer names in their declared order and each
collection digest. Renaming or reordering producers can invalidate the gather and its cached
descendants.

Cached scalar outputs must be below `${OUT_DIR}`. Scattered outputs must be below `${ITEM_OUT}`.
`${TMP_DIR}` and `${ITEM_TMP}` are scratch roots and cannot be declared outputs. Cache hits check
that declared outputs exist. They do not validate their contents.
Input stat tracking uses relative paths, sizes, mtimes and regular-file symlink targets, ignoring
common OS metadata files. By default the whole tree contributes, including directory names.
`[pipeline.input].include` restricts tracking to matching files. Changes to unmatched files or
empty directories then leave the fingerprint alone. Same-size, same-mtime edits can escape it.
Imported libraries, external tools, thread counts, other environment values, and unlisted parameters
are outside tracking. FlowRs assumes cached results depend only on the executable, declared
parameters, tracked inputs, and upstream steps. Keep other influences stable or manage invalidation
yourself. A new task ID alone does not invalidate the shared cache.

A cache hit restores results and marks the row `cached`. A user skip leaves prepared outputs
untouched. Two runs can execute the same cache miss independently. If another run has stored
or is currently storing the result, a run keeps its own outputs without storing a second copy. Later
runs can restore the stored result.

On a miss, shared publication requires every upstream execution in the full dependency chain to
complete uncached, restore a cache entry, or publish a cache entry in this run. Omitted or
retained upstream results may still be used for local execution. Matching hits remain available.

FlowRs checks restored cache results and validates upstream cache publications observed in this
run before and after a step uses them, including teardown. If one of those publications changes,
the consumer fails with `CACHE_INPUT_CHANGED` (121) and cannot publish the result.
Resolve the conflict and rerun. Incomplete restores are removed, and scattered sibling items continue normally.

Cached outputs and metadata live under `WORK_DIR/.flowrs-cache`. Metadata is stored as plain text
and includes values listed in `cache_key`, input fingerprints, and output paths. Accepted parameter
values are also recorded in `status.json`. Treat the work directory as containing these values.
Entries accumulate without automatic retention, and there is no cache-list command. To clear cached
results, remove `WORK_DIR/.flowrs-cache` after all runs using that work directory have stopped. Run
outputs remain available, and later runs recompute removed results.

If FlowRs cannot restore or store a cache result, it warns once and disables caching for the rest of
the run. A runnable step executes after a failed restore. User-skipped and resume-retained steps keep
their skip decision. A failed cache store preserves the local outputs and step result. Teardown and
terminal hooks continue. Cancellation and CACHE_INPUT_CHANGED (121) retain their normal
behavior. FlowRs uses hard links for regular files, recreates symlinks, and leaves file modes
unchanged. It does not copy file data when hard-link creation fails.

Treat published outputs as read-only. Regular files linked to the same cache entry share the same
data. Editing any linked path in place changes what other runs read without invalidating the entry.
Copy a file to a separate path before editing it. Use `TMP_DIR` for temporary copies, and write
persistent downstream results to the downstream step's own output paths. Replacing a file at its
original run path detaches it from the shared file, and a later cache hit can overwrite the
replacement.

## Cancellation and scratch

Ctrl-C or SIGTERM cancels a run. Running steps stop, unstarted steps do not run, and `on_failure`
runs if the hook lifecycle has started. Cancellation does not trigger `on_error`. Read the run
record and logs to see what completed. Use `--resume` after the prior FlowRs process has exited.

FlowRs removes temporary files after success, failure, or handled cancellation unless `--keep-tmp`
was supplied. Use that flag when reproducing a failure to keep scratch files for inspection.

## Packaging and registry

Only package a trusted source directory. `--compile` requires an output filename ending in
`.flowpkg`. After the read-only checks, FlowRs runs `make clean` and `make` if the tree contains
a `Makefile`, then reloads the manifest and checks the files again. The clean target must remove compiled
outputs. Either build command failing or a missing declared program prevents packaging. Use
the same JSON envelope in both modes and inspect the initial check's warnings even on success.

The package includes `manifest.toml` and files under `steps/`, `bin/`, `hooks/`, `lib/`, and
`stdlib/`. Other root files and directories stay in the source tree. Put runtime assets in
`lib/` and resolve them relative to the script that reads them. Packaging skips hidden entries,
`__pycache__`, and `node_modules`, and rejects symlinks it encounters. A hidden program can pass
the source check and then fail packaging because the archive omits it.

Test the built package before registering or sharing it. From the directory containing `demo/`
and a representative `input/` fixture, use a fresh work directory so cached results cannot
hide missing files. Supply any parameters the fixture needs.

```bash
flowrs check ./demo --compile ./demo.flowpkg --json &&
  package_work=$(mktemp -d ./package-test.XXXXXXXX) &&
  flowrs run ./demo.flowpkg -i ./input -w "$package_work"
```

Check the run's exit code, `$package_work/status.json`, and actual output contents against
the fixture's expected results. Once verified, register the package if a short name is useful.

```bash
flowrs registry add ./demo.flowpkg --name demo
flowrs registry list --detailed
```

Package registration copies `.flowpkg` files into content-addressed storage. Directory registration
stores a path reference. Use a registry name with `run` or `inspect`. If the derived name has the
`.flowpkg` extension, supply a different name with `--name`. Adding an existing name replaces its
registration. Use `flowrs registry list --detailed` to check the current target before reusing a
name.

Read the registry `Type` column or JSON `type` field as follows:

| State       | Source                                                          |
| ----------- | --------------------------------------------------------------- |
| `plaintext` | A pipeline directory                                            |
| `packaged`  | A plaintext `.flowpkg` file                                     |
| `protected` | A publisher-provided `.flowpkg` release requiring authorization |
