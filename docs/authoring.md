# Pipeline author guide

Build a pipeline from scripts and a manifest. The manifest tells FlowRs what each step needs,
which outputs to check, and how the steps depend on one another. FlowRs schedules the work, sets
each script's environment, and records the results.

This guide builds a pipeline that writes a greeting to a file. Start with an installed `flowrs`
binary. See [Getting started](getting-started.md#install) for installation instructions.

## Start with a scaffold

Create a pipeline directory:

```bash
flowrs create demo -d "My first pipeline"
```

The scaffold includes a working Bash step, an optional C++ example, and the FlowRs standard
library. The main files are:

```text
demo/
├── manifest.toml        # pipeline definition
├── steps/               # scripts and compiled step executables
├── bin/                 # detectors and helper executables
├── lib/                 # shared code, libraries, and supporting assets
├── sources/             # sources for compiled steps
├── Makefile             # build rules for compiled steps
└── stdlib/              # FlowRs helpers and their runtime contract
```

Run these commands from the directory that contains `demo/`. Add a `hooks/` directory for lifecycle
scripts, such as a completion notification.

## Declare a step and its output

The scaffold already declares the greeting output. To give the step a fixed allocation, add
`threads = 1` to `[steps.hello]`. Here is the resulting minimal manifest.

```toml
[pipeline]
name = "demo"
version = "0.1.0"

[steps.hello]
exec = "hello.sh"
label = "Hello world"
threads = 1
outputs = ["${OUT_DIR}/hello.txt"]

[params.message]
type = "string"
default = "Hello from demo!"
description = "Greeting to write"
```

The `exec` path is relative to `steps/`, so `hello.sh` means `demo/steps/hello.sh`. The step name
`hello` appears in dependencies, logs, and run results. This script needs one thread.

The `outputs` declaration asks FlowRs to check that the file exists after the script exits
successfully. A missing file fails the step. The script is responsible for checking its contents.
Declare a file or subdirectory below `OUT_DIR`, not the output root itself.

The parameter has a default, so runners can omit it or override it with `-p message=...`. Parameter
names must start with an ASCII letter or underscore and contain only ASCII letters, digits, and
underscores. Names are case-insensitive and exported in uppercase, so `message` becomes `MESSAGE`.
FlowRs rejects names reserved for its runtime, the host environment, or language loaders. The
[manifest reference](manifest-reference.md) lists them and explains parameter types, constraints,
detected defaults, and profiles.

## Write the script

The starter script in `demo/steps/hello.sh` writes the resolved greeting.

```bash
#!/usr/bin/env bash
set -euo pipefail

printf '%s\n' "$MESSAGE" > "$OUT_DIR/hello.txt"
log_info "Wrote hello.txt"
```

FlowRs creates `OUT_DIR` before launching the step. Read input data from `INPUT_DIR` and put
run-wide temporary files in `TMP_DIR`. A scattered step also gets `ITEM_TMP` for scratch unique to
that step and item, and `ITEM_OUT` for durable item results.

Scripts run from the directory where the runner invoked FlowRs. Use the supplied paths instead of
assuming the working directory is `demo/` or `steps/`.

The scaffold loads its Bash helpers automatically, including `log_info`. Python, R, and C++ steps
have language helpers with the same logging and error-reporting conventions. See the
[standard library guide](stdlib.md) for examples and the [runtime contract](runtime-contract.md) for
environment variables and log paths.

## Validate and try a run

Inspect the manifest and check the source directory. The final command probes the declared
host requirements and can execute Python or R package initialization.

```bash
flowrs inspect ./demo
flowrs check ./demo --json
flowrs inspect ./demo --check-environment
```

`flowrs check` validates the manifest, graph, parameter declarations, and declared step, detector,
and hook files without executing code or writing files. Review `warnings` in its JSON output.
For a missing direct program and a `Makefile`, the check reports `buildable_program`. Build any
such programs before running from source. A `missing_bash_stdlib` warning means Bash units will not
have FlowRs helper functions; plain Bash scripts remain valid. Verify actual launch and results
with a small run.

Keep validation aligned with the input contract. Focus defensive handling on documented requirements
and failures that can be reproduced with supported inputs.

```bash
mkdir -p input
flowrs run ./demo -i input -w work -t first -p message='Hello from my pipeline!'
cat work/first/hello.txt
```

The file should contain `Hello from my pipeline!`. This example does not read input files, but `-i`
still needs an existing directory. By default, the input fingerprint covers the whole input tree.
If the pipeline declares input include patterns, only matching files are fingerprinted. Keep the
work directory outside the input directory so run outputs do not change the fingerprint used for
resume and caching.

Start with the console summary. For details, read `work/first/status.json` and
`work/first/logs/hello.log`. Add `--keep-tmp` to inspect temporary files. The
[Getting started](getting-started.md#read-the-result) explains the result files, and
[Running a pipeline](running.md) covers parameter overrides, resume, and other run controls.

## Add more work

Give each step its own manifest entry. List its prerequisites in `depends_on`. Steps with no
dependency between them can run together. Pass `THREADS` to tools with a thread option so they use
the allocation FlowRs provides.

To repeat work over a table of items, declare a collection and use `scatter`. A downstream `gather`
waits for the batch. See [Dependencies and parallelism](dependencies.md) for scatter/gather,
trigger rules, and teardown steps. Use lifecycle hooks for notifications. Put work in a step when
its failure must fail the run.

Once the pipeline works, consider [caching](running.md#caching) for expensive main steps using
the default `all_success` trigger. A cached step needs declared output paths and `cache_key`
parameters for every value that can affect its outputs.
List parameters on each cached step whose outputs they affect. When an uncached producer feeds a
cached descendant, declare the relevant parameters on that descendant. A cached step's declared
output paths must not overlap each other. A directory output already includes its descendants,
so do not also list a child path.

Treat published outputs as read-only. An in-place edit to a hard-linked output changes the cache
and any other runs linked to it. If a downstream step needs to edit a file, copy it to a separate
scratch or output path first. See [Outputs are write-once](running.md#outputs-are-write-once).

FlowRs removes declared output paths before every execution attempt and recursively removes declared
output directories. Retries clear partial results from the prior attempt. If a step's final attempt
fails, treat any files it leaves at declared paths as partial results.

## Keep and share the pipeline

Keep the manifest, scripts, helper libraries, build sources, and supplied `stdlib/` together in
version control. Put shared code and small supporting assets in `lib/`. Manage large reference
datasets separately and pass their paths through parameters. Describe required inputs, parameters,
tools, and outputs in the pipeline README so other runners know what they need.

After installing a newer FlowRs binary, run this command from the directory that contains `demo/`
to refresh the supplied files:

```bash
flowrs create demo --update
```

The command replaces the standard library and supplied language configuration (`pyproject.toml`
and `.Rprofile`). It preserves your manifest, steps, sources, and build files. Review the diff, then
validate and test the pipeline again before sharing it.

Share the complete source directory or bundle it as a plaintext package. The packaging command
runs the checks first and, when a `Makefile` is present, executes `make clean` and `make` and
checks the resulting files before writing the package.

```bash
flowrs check ./demo --compile demo.flowpkg
```

The recipient can pass `demo.flowpkg` directly to `flowrs run`. See [Share a pipeline](distributing.md)
for packaging details. Contact the publisher or FlowRs release maintainer about protected releases.

The [exit-code reference](exit-codes.md) lists stable process codes and machine-readable diagnostics
for wrappers and workflow systems.
