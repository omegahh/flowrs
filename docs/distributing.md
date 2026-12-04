# Share a pipeline

Share a pipeline as its source directory or as a `.flowpkg` file. Before you hand a source tree to
another runner, validate it. Run the environment check on the machine that will run the pipeline:

```bash
flowrs compile demo
flowrs inspect demo --check-environment
```

If the source directory contains a Makefile, `compile` validates the manifest before running
`make clean` and then `make`. It checks executable paths against the built tree. Make sure the clean
target removes compiled outputs. Missing step or detector files are fatal errors. Missing hooks
produce warnings.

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
flowrs compile demo -o demo.flowpkg
```

Each package document, including the manifest, must fit within 1 MiB. Full package extraction is
limited to 1 GiB of expanded TAR data and 10,000 archive entries across all payloads. Plain-package
inspection checks the full extracted tree. Protected-package inspection checks the manifest, while
the full-tree limits are checked when FlowRs extracts the complete package. Keep large datasets
outside the package and pass their paths as parameters.

The runner can pass the package directly to `flowrs run` or register it to use a short name:

```bash
flowrs run demo.flowpkg -i input -w work
flowrs registry add demo.flowpkg --name demo
flowrs run demo -i input -w work -t run001
```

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
