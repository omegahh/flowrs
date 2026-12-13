# Share a pipeline

Share a pipeline as its source directory or as a `.flowpkg` file. Before you hand a source tree to
another runner, validate it. Run the environment check on the machine that will run the pipeline:

```bash
flowrs check ./demo
flowrs inspect ./demo --check-environment
```

`flowrs check` reads the source directory without executing code or writing files. It validates
the manifest, graph, parameter declarations, and declared step, detector, and hook files. A
missing interpreted script (`.sh`, `.bash`, `.py`, `.R`, or `.r`) is an error. A missing direct
program is an error unless the directory has a `Makefile`. In that case, a `buildable_program`
warning means the build might supply it. The check verifies file presence. Use a fixture run
to confirm executable permissions, interpreter availability, and runtime dependencies.

Include the manifest, steps, helper files, detectors, hooks, standard library, and build sources in
the source tree. Put each step executable at the path declared in the manifest, relative to `steps/`.
Use the directories this way:

- `bin/` for detectors and helper executables
- `lib/` for shared scripts, native libraries, and supporting assets
- `hooks/` for lifecycle scripts and small helpers
- `stdlib/` for the files supplied by FlowRs

Manage large reference datasets, such as genome indexes and search databases, separately and pass
their paths as parameters.

Create a packaged pipeline (a plaintext `.flowpkg`) from a validated source tree:

```bash
flowrs check ./demo --compile ./demo.flowpkg
```

Use `--compile FILE.flowpkg` only on a trusted source tree. It first runs the read-only checks.
If a `Makefile` exists, FlowRs runs `make clean` and then `make` in that directory, reloads the
manifest, and checks the declared files again. The clean target must remove compiled outputs.
A failed build or any missing program prevents packaging. Add `--author NAME` to override the
package author, or
`--json` to receive the [diagnostic envelope](exit-codes.md#machine-readable-diagnostics).

The package includes `manifest.toml` and files under `steps/`, `bin/`, `hooks/`, `lib/`, and
`stdlib/`. The archive skips hidden entries, `__pycache__`, and `node_modules`, and rejects
symlinks it encounters. Put small runtime assets in `lib/` and resolve them relative to the
script file. For a Bash script directly in `steps/`, use
`"$(dirname -- "${BASH_SOURCE[0]}")/../lib/config.txt"`. Root-level assets such as `config.txt`
do not ship with the package. A plaintext package requires at least the FlowRs version that built it.

Each package document, including the manifest, must fit within 1 MiB. Full package extraction is
limited to 1 GiB of expanded TAR data and 10,000 archive entries across all payloads. Plain-package
inspection checks the full extracted tree. Protected-package inspection checks the manifest, while
the full-tree limits are checked when FlowRs extracts the complete package. Keep large datasets
outside the package and pass their paths as parameters.

Run a representative fixture from the package before sharing it. Use a fresh work directory
and launch it from outside the source tree to catch dependencies on files the package omits.

The runner can pass the package directly to `flowrs run` or register it to use a short name:

```bash
flowrs run ./demo.flowpkg -i input -w work
flowrs registry add ./demo.flowpkg --name demo
flowrs run demo -i input -w comparison -t run001
```

Choose a registration name without the `.flowpkg` extension, which `run` and `inspect` reserve
for paths. If the derived name has that extension, supply a different name with `--name`.
Adding an existing name replaces its registration. Use `flowrs registry list --detailed` to check
the current target before reusing a name.

The publisher configures access for protected releases. If FlowRs reports an access problem or
cannot open a package, send the publisher the exact error and package version. Do not modify the
package to work around the problem.

Use `flowrs registry list --detailed` to see each registered path and whether it exists. Add
`--json` for machine-readable output. The `Type` column and JSON `type` field use these states:

| State | Source |
| --- | --- |
| `plaintext` | A pipeline directory |
| `packaged` | A plaintext `.flowpkg` file |
| `protected` | A publisher-provided `.flowpkg` release requiring authorization |

Removing a registration removes the saved name, not the pipeline. You can still run the pipeline
by passing its original path to `flowrs run`.
