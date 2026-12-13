---
name: flowrs-author
description: "Create, edit, check, inspect, package, run, and troubleshoot FlowRs pipelines and publisher-provided .flowpkg files."
---

# FlowRs pipeline authoring and running

Use this skill for a pipeline directory, registered pipeline, or publisher-provided `.flowpkg`.
FlowRs runs programs as a directed acyclic graph. The manifest defines dependencies, resources,
parameters, and owned outputs. Programs implement the data work and validate assumptions FlowRs
cannot infer. The README tells a runner what to supply, how to invoke the pipeline, and how to judge
its results. Keep these contracts consistent.

## Start with the task

1. Identify the requested outcome, the pipeline source, the input location, and any expected output
   or failure behavior. Follow domain rules already present in the pipeline or supplied by the user.
2. For an existing pipeline, read `README.md`, `manifest.toml`, and every script or helper on the
   affected path. Use `flowrs inspect PIPELINE` for a first look. Pass an explicit path such as
   `./demo` when you mean the local source tree. For a new pipeline,
   create a scaffold with `flowrs create NAME` and replace its examples with the real contract.
3. Read the relevant reference before editing. Use the manifest contract for fields and graph rules,
   the stdlib reference for unit behavior, and the run, status, and troubleshooting references when
   execution is involved.

## Design or revise a pipeline

- **Start from observable behavior.** Write down representative inputs and the exact output a
  runner can inspect. State what makes that output correct, including units, ordering, empty-input
  behavior, and domain-relevant failure cases.
- **Describe the input contract.** The README needs a literal `## Inputs` section with the layout
  under `-i`, required and optional files, formats, columns, and relationships between files. An
  optional `[pipeline.input].include` selects files for cache and resume fingerprints. Include every
  file that can affect a cached result. Scripts still validate data-level rules such as required
  columns, referenced files, and domain constraints. See [Designing a pipeline](references/pipeline-design.md).
- **Keep the graph legible.** Use the smallest graph that expresses real data dependencies. Give a
  step one coherent result, a useful label, and its own declared output paths. Add a step when work
  has a separate consumer, resource need, failure policy, or useful reuse boundary. Connect producers
  and consumers with `depends_on`. Use `scatter` for independent records in a declared collection
  and `gather` when a scalar step consumes their item results.
- **Expose intentional choices.** Declare parameters with domain-appropriate types, bounds, enums,
  and descriptions. Set a default when it is valid across the intended inputs. Use a detector for a
  value that can be reliably discovered from those inputs. Leave a value required when the runner
  must choose it. Read FlowRs paths and `THREADS` from the unit environment. Parameter names are
  checked case-insensitively against FlowRs, operating-system, and language variable names. See
  [parameter names](references/manifest.md#parameter-names).
- **Make results reproducible.** Write persistent scalar outputs below `${OUT_DIR}` and item outputs
  below `${ITEM_OUT}`. Use `${TMP_DIR}` or `${ITEM_TMP}` for scratch. Give each step ownership of
  distinct result paths. Treat upstream outputs as read-only. Cached regular files can be shared
  across runs, so copy a file to a separate path before editing it. FlowRs removes declared output
  paths before every execution attempt, including retries. It recursively removes declared output
  directories, so declare only paths the step owns. Account for every input and execution influence.
  List every parameter that affects a cached result in that step's `cache_key`. Leave work uncached
  when a relevant influence cannot be tracked or controlled.
  See [output behavior](references/running.md#step-outputs) and
  [cache behavior](references/running.md#cache).
- **Make failures explain themselves.** Validate external data at the step that consumes it. Report
  expected domain failures with declared error codes and actionable messages. Use a nonzero exit for
  failures. Hooks are for side effects such as notifications. Use a step when work must produce an
  input for another step or its failure must affect the run result.

## Verify an authored pipeline

1. Begin with `flowrs inspect ./demo` to read the manifest without starting any pipeline units.
   Run `flowrs check ./demo --json` for read-only validation of declarations and program files.
   Fix the declaration or file identified by each diagnostic's `code` and `field`. Review
   `warnings` and stderr too. A `buildable_program` warning means a missing program needs to be
   built before a source run. To package a trusted tree, use
   `flowrs check ./demo --compile demo.flowpkg`. This runs `make clean` and `make` if a Makefile
   is present, checks the resulting files, and writes the package.
2. Run `flowrs inspect ./demo -i input` to review fingerprint coverage. Check the match counts
   against the README and the files scripts read. This command does not validate collection
   rows or their data files. Run `flowrs inspect ./demo --check-environment` for declared
   requirements. Its Python and R probes can execute package initialization and use the host's
   interpreter and search paths. A real run also uses paths supplied by the pipeline.
3. Run the fixture using a fresh work directory outside the input tree. Check actual program
   launch, output contents, exit status, and declared-output existence. Exercise meaningful
   invalid-input behavior. For scatter, cache, retry, or gather changes, verify the item-level
   outcomes and reuse behavior they promise. See [worked verification](references/pipeline-design.md#try-the-contract).
4. Before registering or sharing a package, repeat the fixture run against the `.flowpkg`
   from outside the source tree with a fresh work directory. Compare the outputs with the
   expected results to catch missing runtime assets. See [packaging and registry](references/running.md#packaging-and-registry).

## Run and explain a pipeline

Inspect a directory, registered name, or `.flowpkg` with `flowrs inspect PIPELINE`. Check input
tracking and host requirements when the pipeline declares them. Run with
`flowrs run PIPELINE -i INPUT_DIR -w WORK_DIR`, adding only the needed parameters, task ID, slice,
thread budget, or resume options. Read the run result from `status.json` and its unit logs. The run
command has no `--json` option. Follow [Running FlowRs](references/running.md) and use
[Troubleshooting and failure diagnosis](references/troubleshooting.md) to locate causes from
diagnostics, status records, exit codes, and logs.

For a protected-package access refusal, preserve the exact error, package version, exit code, and
correlation ID when present, then send them to the publisher or its support contact. Do not modify the
artifact or invent access credentials.

| When you need to… | Read |
| --- | --- |
| Design a reusable pipeline, write its README, or test what it promises | [Designing a pipeline](references/pipeline-design.md) |
| Edit manifest fields, parameters, output paths, dependencies, or collections | [Manifest contract](references/manifest.md) and [field schema](assets/manifest-v1.json) |
| Implement a step, detector, or hook in Bash, Python, R, or C++ | [Script environment and stdlib](references/stdlib.md) |
| Create, update, check, inspect, package, register, run, slice, or resume | [Running FlowRs](references/running.md) |
| Diagnose a failed command or run and identify its cause | [Troubleshooting and failure diagnosis](references/troubleshooting.md) |
| Interpret stable diagnostic and process codes | [Exit codes and diagnostics](references/exit-codes.md) |
| Read run, step, scatter, detector, and hook records | [Reading status.json](references/status-json.md) |
