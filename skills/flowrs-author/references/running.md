# Running FlowRs

## Contents

- Commands
- Create, compile, and inspect
- Run options
- Package access and slices
- Resume, threads, scatter, and cache
- Signals, scratch, packaging, and registry

## Commands

Use the command that matches the operation:

| Command | Operation |
| --- | --- |
| `flowrs create NAME` | Create a scaffold |
| `flowrs create NAME --update` | Replace binary-owned scaffold files |
| `flowrs compile DIR` | Validate the manifest, then clean and rebuild with Makefile when present |
| `flowrs compile DIR -o FILE.flowpkg` | Validate and create a packaged pipeline (plaintext `.flowpkg`) |
| `flowrs inspect PIPELINE` | Show the manifest projection |
| `flowrs inspect PIPELINE -i INPUT_DIR` | Reconcile declared inputs against a directory |
| `flowrs inspect PIPELINE --check-environment` | Check declared host tools and libraries |
| `flowrs registry add PATH [--name NAME]` | Register a directory or package |
| `flowrs registry list [--detailed] [--json]` | List registered pipelines |
| `flowrs registry remove NAME` | Remove a registration |
| `flowrs run PIPELINE ...` | Execute a pipeline |

`PIPELINE` accepts a registered name, a directory, or a `.flowpkg` path. Read the run result
from `status.json`. For run failures, use the ordered guide in
[Troubleshooting FlowRs pipelines](troubleshooting.md). For machine-readable compilation and
inspection, see [Exit codes and diagnostics](exit-codes.md#json-envelope).

## Create

~~~bash
flowrs create demo -d "Example pipeline"
flowrs create demo --update
cd demo
~~~

The scaffold owns the standard library and language configuration. --update preserves the
manifest, steps, sources, and build files. Add executables under steps/, detectors under bin/, and
hooks under hooks/.

## Compile And Inspect

~~~bash
flowrs compile ./demo --json
flowrs inspect ./demo
flowrs inspect ./demo --json
flowrs inspect ./demo --check-environment
~~~

Compile validates the manifest, then builds and checks the source tree. Add `-o FILE.flowpkg` to write a package. Missing step or detector files are fatal.
A Makefile must provide a clean target that removes its compiled outputs. When a Makefile exists, compile runs
make clean, then make before checking executable paths, rebuilding even after header-only changes. Either command
failing stops compilation. Missing hooks produce warnings. Step paths resolve relative to `steps/`.

Use `flowrs inspect PIPELINE -i INPUT_DIR` on a representative fixture. It reports how many files
and bytes enter the input fingerprint. With include patterns, the first match gets credit for each
file. Compare the report with the README's `## Inputs` section and check untracked files for data
your steps actually read. Run this text report separately from `--json` and `--check-environment`.
Exercise the pipeline on the fixture to check its columns and contents.

Inspect shows basic identity and source metadata first, then Authorization for a protected package,
then Pipeline settings, steps, parameters, constraints, errors, and hooks. Authorization includes
server/customer names, machine permission, grant scope, available run capacity when limited, and
access expiry with time remaining. A full run quota still permits inspection. A refusal preserves
the basic metadata and ends with the error on stderr; send the publisher that error and version.
Use -v for technical IDs and fingerprints. Source paths refer to the supplied pipeline, not its
temporary extraction directory.

For ELF checks, install `readelf` (binutils) and put `ldconfig` on PATH. Inspection reads dependency
metadata without executing pipeline binaries. It checks direct and transitive library presence,
not symbol or version compatibility. `$ORIGIN` expands; `$LIB` and `$PLATFORM` do not, so paths
using those tokens can produce missing-library reports.

| Command | Additional flags |
| --- | --- |
| `create` | `-d, --description TEXT`; `--update` |
| `compile` | `--json`, `-o, --output FILE`, `--author NAME` with `-o` |
| `inspect` | `-i, --input-dir DIR`; `--check-environment`; `--json` |
| `registry add` | `--name NAME` |
| `registry list` | `-d, --detailed`; `--json` |

Use `-h, --help` on each command and `flowrs -V, --version` for the installed version.

## Run

~~~text
flowrs run PIPELINE -i INPUT_DIR -w WORK_DIR [options]
~~~

Required flags:

| Flag | Rule |
| --- | --- |
| `-i, --input-dir DIR` | Existing input directory with read and search (execute) permission |
| `-w, --work-dir DIR` | Work directory; created after validation when absent |

Identity and parameters:

| Flag | Rule |
| --- | --- |
| `-t, --task-id ID` | Optional 3-64 character [A-Za-z0-9_-] id; output is WORK_DIR/ID/ |
| `-p, --param KEY=VALUE` | Repeatable override; overrides config |
| `-c, --config FILE` | JSON, TOML, or KEY=VALUE file |

Execution:

| Flag | Rule |
| --- | --- |
| `-@, --threads N` | Whole thread budget; default is pipeline minimum or CPU count |
| `--max-in-flight N` | Non-zero cap on concurrent items of one scattered step |
| `-s, --start-step STEP` | Keep the chosen step and downstream steps |
| `-e, --end-step STEP` | Keep the chosen step and upstream steps |
| `-k, --skip-steps STEP...` | Mark named steps skipped and keep the rest |
| `--resume` | Continue the prior plan in the same output directory |
| `--tmp-dir PATH` | Absolute scratch base instead of OUT_DIR/tmp |
| `--keep-tmp` | Retain scratch after success, failure, or handled cancellation |

Output flags are global:

| Flag | Rule |
| --- | --- |
| `-q, --quiet` | Show errors, failures, and cancellation only |
| `-v, --verbose` | Add debug lines; repeat as -vv for trace |

-q wins over -v. A run claims its output directory for the duration; do not run two processes
against one task directory.

## Package Access

A supplied `.flowpkg` may need access configured by its publisher. If FlowRs reports an access
failure or cannot open a package group, do not change the artifact or invent credentials. Send the
publisher the exact error, package version, and exit code.

Exit 79 or a message that no access is available means the current runner cannot use that package.
If a message says a group could not be opened or decrypted, the access material did not authenticate
that group, or the package may be incomplete. Pipeline edits cannot fix either cause; report the
exact error and package version to the publisher.

When protected-release setup fails before steps start, exit 64 means local access configuration is
missing or invalid; check `FLOWRS_RELEASE_SERVER`, `FLOWRS_RELEASE_CA`, and `FLOWRS_IDENTITY`.
Exit 70 indicates a server, endpoint, or server-response problem. Give the server operator the
exact error and correlation ID when one is present.

## Slices

-s and -e produce a fresh subgraph. -k skips named steps while preserving graph edges. Reject an
undeclared step name. --resume cannot be combined with any of these three flags. Teardown steps
are not removed by a slice and run after the selected main graph settles. Teardown dependencies
and trigger rules apply within the post-DAG phase.
When -s selects a gather step, its scattered producers are manifest inputs only: their per-item
outputs must already exist in the same task directory, and they are not rerun.

## Resume

Resume the same pipeline name in the same task directory:

~~~bash
flowrs run PIPELINE -i INPUT_DIR -w WORK_DIR -t RUN_ID --resume
~~~

### What Resume Compares

Keep `-w` and any custom `--tmp-dir` outside `-i` so run writes cannot enter the tracked inputs.

Use the same pipeline name and task directory. The prior `status.json` must contain accepted
`params`. Resume reapplies the saved slice to the current manifest, so each recorded endpoint must
still exist. Supply `--resume` without `-s`, `-e`, or `-k`. New steps inside the selection
participate in the run.

New `-p` and `-c` values override the recorded parameter baseline. Readonly parameters use current
manifest defaults, including profile defaults. Explicit overrides of readonly parameters are
refused during parameter resolution.

Resume retains eligible completed uncached steps when they declare no outputs or all declared
output paths still exist. It checks path existence, not output contents. Steps with missing declared
outputs execute again. Cached steps check their current identities, conditional steps are reevaluated,
and teardown runs again except for prior user skips. Interpret drift warnings as follows.

| Changed value | Consequence |
| --- | --- |
| Input fingerprint | Retained steps keep outputs from the recorded inputs. Each cached step looks up a key for the current fingerprint. |
| Parameter listed in `cache_key` | Eligible uncached results keep their old outputs. Cached steps restore a matching entry for the new value or execute. |
| Engine or pipeline version | Eligible completed steps stay in place. A version bump alone preserves cache keys. |
| Collection digest | Every cached item checks a new key for the whole batch. Existing eligible uncached items can keep their outputs. |
| Resolved profile | Retained steps keep outputs from the previous profile. |

The new `status.json` records this invocation's accepted values. A downstream step can consume an
older retained output and publish a result to the shared cache under the current identity. Use a
new task when you need to avoid retaining prior step results. Tasks under the same `-w` share
cache entries.

## Threads And Scatter

-@ limits the total threads granted to running steps and detectors. A fixed threads = N
execution receives N threads, reduced to the run budget if N exceeds it. Ready logical steps
that fit receive at least one execution before additional fixed-cost items are admitted.
Admitted threads = "auto" steps divide the remaining capacity by threads_weight, with a minimum
of one and leftover threads assigned by largest remainder. A fixed two-thread step beside one
auto step under -@ 8 receives two threads; the auto step receives six.

Work that does not fit waits while smaller requests can start. Running allocations stay fixed
until completion releases capacity. These rules also apply to teardown. Detectors share capacity
equally and refill as executions finish. Pass the supplied THREADS value to tools.

--max-in-flight counts items of one logical scattered step. It is a queue bound and does not
replace the thread budget. An auto scattered step divides one logical share among its eligible
items; a fixed count applies per item. Effective concurrency is bounded by both. Items launch in
collection file order. A scattered output belongs below ${ITEM_OUT}; scratch unique to one step and
item belongs under ${ITEM_TMP}. A gather waits for the named scattered batches and reads
${FLOWRS_GATHER_MANIFEST}.

## Cache

~~~toml
[steps.align]
cache = true
cache_key = ["reference", "quality"]
outputs = ["${OUT_DIR}/aligned.bam"]
~~~

The cache identity includes the executable bytes, input-tree stat fingerprint, declared cache-key
values, the declared output scope and paths, parsed collection identity, and upstream execution
identities, including uncached intermediate executables and their declared cache-key parameters.
Pipeline and step names and versions are not hashed; differently named steps share an entry when
their contracts match. Cached scalar outputs must be below OUT_DIR; scattered outputs must be below
ITEM_OUT. TMP_DIR and ITEM_TMP are scratch roots and cannot be declared outputs. Hits check that
declared outputs exist, not their content.
Input stat tracking uses relative paths, sizes, mtimes and regular-file symlink targets, ignoring
common OS metadata files. By default the whole tree contributes, including directory names.
`[pipeline.input].include` restricts tracking to matching files. Changes to unmatched files or
empty directories then leave the fingerprint alone. Same-size, same-mtime edits can escape it.
Imported libraries, external tools, thread counts, other environment values, and unlisted parameters
are outside tracking. The engine assumes outputs depend only on the executable, declared parameters,
inputs, and upstream identities. Keep other influences out of cached output or manage invalidation
yourself. A new task id alone does not invalidate the shared cache.

A cache hit is cached, not skipped. Concurrent cold runs execute independently. After execution,
publication takes a lock whose mtime is refreshed every 100 seconds. A lock with no heartbeat for
more than 200 seconds is treated as stale. If another run already published or holds a live
publication lock, the run keeps its own outputs and succeeds without publishing. Later runs restore
the winner. Writers may replace an incomplete entry while another run uses it.
Consumed publications are checked before execution and after successful execution, including
teardown.
Replacement fails the affected run with CACHE_INPUT_CHANGED (121), even if the original cache
key is restored, and affected consumers do not publish derived cache entries. Resolve the conflict
and rerun. Checks do not lock readers or undo a step's external side effects.

Entries live under `WORK_DIR/.flowrs-cache`, one hash-named directory per full identity. Scattered
entries also include the collection digest and item key in their path. The `.done` record stores
plaintext producer details, cache-key values, input fingerprint, published output paths, and creation
time with the hashes. Publication locks are `<hash>.publishing` files at the cache root. Entries accumulate without
automatic retention; inspect `.done` files with `grep`, sizes with `du`, and remove entries manually
after confirming no active run can read them and the corresponding `.publishing` lock is absent. There is no
cache-list command. Removing a completed entry leaves run outputs readable; later runs recompute it.

If a cache transport operation fails, FlowRs warns once and disables caching for the rest of the run.
A runnable step executes after a failed restore. User-skipped and resume-retained steps keep their
skip decision. A failed publication preserves the local outputs and step result. Teardown
and terminal hooks continue. Cancellation and CACHE_INPUT_CHANGED (121) retain their normal
behavior. Transport hard-links regular files, recreates symlinks, and leaves file modes unchanged;
it does not copy file data as a fallback.

Declared outputs are write-once. Do not edit them in place after publication or let downstream steps
overwrite an upstream output. In-place edits silently change the cache data because content is not
checked. Replace-style edits such as `sed -i` or `mv` detach the run output from the cache; a later
hit clears the declared output and restores the cached content. Temporary files belong in TMP_DIR.

Cache hits restore scalar outputs into the task's output directory and scattered outputs into the
task's item directory, preserving symlinks. FlowRs checks the publication after transfer. A changed
publication fails with CACHE_INPUT_CHANGED (121) and removes only incomplete restored outputs.
Scattered siblings finish normally. This applies to restoration for skipped and resumed steps too.

## Signals And Scratch

SIGINT, SIGTERM, SIGHUP, and SIGQUIT cancel a run and normally return 128 + signal_number. Running
processes are killed as a group. Cancellation during scheduling skips unstarted steps with reason
cancelled; earlier cancellation can leave them pending. Teardown steps do not start after
cancellation. on_failure runs once the hook lifecycle has started; on_error does not run for cancellation.
If a protected-release run loses its active lease, `status.json` records `stop_cause` as
`LEASE_LOSS`, with the renewal error in `failure`. An earlier unhandled step failure keeps its
exit code. Otherwise lease loss returns 80 and signal cancellation returns 128 + signal number.
Error-hook batches admitted before cancellation still run, one batch at a time, with a timeout per
script once it starts. Repeated failures of the same code do not enqueue more batches.
A second signal exits at once without waiting for hooks or a final status.json.
Cache I/O has a five-minute idle limit, reset by filesystem progress. On cancellation or timeout, a
worker gets five seconds to stop; if it remains stuck, FlowRs terminates with claims and scratch
retained and status.json may be incomplete. A second signal also retains them while cache I/O is
active. Restore filesystem access and verify the previous processes have exited before using
--resume to recover the stale run claim. Kernel I/O waits can delay process termination.
SIGKILL, power loss, and machine reset cannot be handled.

FlowRs attempts to remove scratch on success, failure, and handled cancellation unless --keep-tmp
was supplied on that invocation. Cleanup errors can leave residue. Use the flag before reproducing
a failure; the retained path is printed.

## Packaging And Registry

~~~bash
flowrs registry add ./demo.flowpkg --name demo
flowrs registry remove demo
~~~

Package registration copies .flowpkg files into content-addressed storage. Directory registration
keeps a path reference. Use a registry name with run or inspect. Compile accepts a pipeline directory.

Read the registry `Type` column or JSON `type` field as follows:

| State | Source |
| --- | --- |
| `plaintext` | A pipeline directory |
| `packaged` | A plaintext `.flowpkg` file |
| `protected` | A publisher-provided `.flowpkg` release requiring authorization |
