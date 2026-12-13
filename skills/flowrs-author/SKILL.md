---
name: flowrs-author
description: "Author, run, and troubleshoot FlowRs pipelines from source directories, registered names, and publisher-provided .flowpkg files."
---

# FlowRs pipeline authoring and running

Use this skill for pipeline authoring and execution. FlowRs runs programs as a directed acyclic
graph. The manifest describes dependencies, resources, parameters, and outputs. Programs do the
domain work and validate data rules FlowRs cannot infer. The pipeline README tells runners what to
supply and how to judge the results.

This skill assumes the `flowrs` command is available. Use `flowrs --help` and
`flowrs COMMAND --help` to see commands and flags. Engine development and `flowrsd` administration
belong to maintainer workflows.

## Choose a path

- **Create or change a pipeline.** Start from the requested result and its inputs. For a new
  pipeline, run `flowrs create NAME` in the intended parent directory and replace the scaffold
  examples with the real contract. Remove generated units and README content the pipeline does not
  use. For an existing source tree, read its `README.md`,
  `manifest.toml`, and scripts on the affected path. Use an explicit directory such as `./demo`
  when you mean the local tree. See [Designing a pipeline](references/pipeline-design.md).
- **Run a pipeline.** Read its README and inspect it with `flowrs inspect PIPELINE`. A pipeline can
  be a directory, registered name, or `.flowpkg`. Check input tracking and host requirements when
  relevant. Adapt README example paths to the supplied package and actual input location, then
  follow [Running FlowRs](references/running.md).
- **Diagnose a failure.** Start with the exact command, exit code, diagnostic, `status.json`, and
  relevant unit log. Follow [Troubleshooting](references/troubleshooting.md).

## Author or change a pipeline

1. Define representative inputs, the result a runner can inspect, what makes it correct, and
   meaningful invalid or empty-input behavior. Follow existing domain rules and user requirements.
2. Keep `README.md`, `manifest.toml`, and the programs aligned. When the manifest declares
   `[pipeline.input]`, include a literal `## Inputs` section describing the `-i` layout, required
   and optional files, formats, and their relationships. Include every file that can affect a
   cached result in input tracking. Programs still validate data details such as columns and
   referenced files. See
   [Designing a pipeline](references/pipeline-design.md).
3. Keep the graph focused on real data dependencies. Declare each step's persistent outputs under
   `${OUT_DIR}` or, for scattered work, `${ITEM_OUT}`. Use `${TMP_DIR}` and `${ITEM_TMP}` for
   scratch. Each step owns distinct outputs. FlowRs clears declared outputs before each attempt,
   including retries, and removes declared directories recursively. Treat upstream and cached
   outputs as read-only. See [Manifest contract](references/manifest.md) and
   [output behavior](references/running.md#step-outputs).
4. Declare runner choices as parameters, with useful descriptions and valid defaults where
   possible. Put every result-changing parameter in the affected step's `cache_key`. Cache only
   when all result-changing inputs and choices are accounted for. Use the unit environment for
   FlowRs paths and `THREADS`. See [Script environment and stdlib](references/stdlib.md) and
   [cache behavior](references/running.md#cache).
5. Validate external data where a step consumes it. Report expected domain failures with declared
   error codes and actionable messages. Use hooks for side effects such as notifications. See
   [Exit codes and diagnostics](references/exit-codes.md).

## Validate, run, and package

1. Run `flowrs check ./demo --json` for read-only validation of the manifest and declared program
   files. It does not execute pipeline code or write files. Fix diagnostics by their `code` and
   `field`, and review warnings and stderr. A `buildable_program` warning means the missing program
   must be built before running the source tree.
2. Run `flowrs inspect ./demo -i input` as a text report and compare fingerprint matches with the
   README and the files programs read. Do not combine input reconciliation with `--json` or
   `--check-environment`. Inspection reports tracked files. It does not validate collection rows or
   referenced data files. Use `flowrs inspect ./demo --check-environment` separately for declared
   host requirements. Python and R probes can execute package initialization.
3. Run a representative fixture with a fresh work directory outside the input tree. Check actual
   output contents, exit status, declared outputs, `status.json`, and logs. Exercise meaningful
   invalid input and any changed scatter, gather, cache, or retry behavior. See
   [worked verification](references/pipeline-design.md#try-the-contract).
4. Package only when requested. `flowrs check ./demo --compile demo.flowpkg` builds and writes a
   plaintext package. If a Makefile exists, this runs `make clean` and `make`. Run the fixture
   against the resulting package from outside the source tree with a fresh work directory before
   sharing it. See [packaging and registry](references/running.md#packaging-and-registry).

## Run and explain a pipeline

Run with `flowrs run PIPELINE -i INPUT_DIR -w WORK_DIR`, adding only the needed parameters, task ID,
slice, thread budget, or resume options. If `WORK_DIR` does not exist, ensure its parent exists and
is writable. The run command has no `--json` option. Read results from `status.json` and unit logs.
Use [Running FlowRs](references/running.md) for options and
[Troubleshooting](references/troubleshooting.md) to locate causes from diagnostics, status records,
exit codes, and logs.

For a protected-package access refusal, preserve the exact error, package version, exit code, and
correlation ID when present, then send them to the publisher or support contact. Do not modify the
artifact or invent access credentials.

| When you need to… | Read |
| --- | --- |
| Design a pipeline, write its README, or verify its promised behavior | [Designing a pipeline](references/pipeline-design.md) |
| Edit manifest fields, graph rules, parameters, or collections | [Manifest contract](references/manifest.md) and [field schema](assets/manifest-v1.json) |
| Implement scatter/gather behavior | [Collections](references/manifest.md#collections), [gather data](references/stdlib.md#outputs-and-scatter), and [item status](references/status-json.md#scattered-steps) |
| Implement a Bash, Python, R, or C++ unit | [Script environment and stdlib](references/stdlib.md) |
| Create, check, inspect, package, register, run, slice, or resume | [Running FlowRs](references/running.md) |
| Diagnose command or run failures | [Troubleshooting](references/troubleshooting.md) and [exit codes](references/exit-codes.md) |
| Interpret run, step, scatter, detector, and hook records | [Reading status.json](references/status-json.md) |
