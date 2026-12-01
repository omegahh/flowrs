---
name: flowrs-author
description: "Design, write, review, and run FlowRs pipelines. Use for a FlowRs manifest.toml, pipeline README, step, detector, hook, .flowpkg, run record, or diagnostic. Excludes FlowRs engine development and flowrsd administration."
---

# FlowRs pipeline authoring and running

FlowRs runs ordinary programs as a directed acyclic graph. The manifest tells the engine when a
program can run, what resources it can use, and which results it owns. Each program understands
its data and decides whether its result is valid. The pipeline README tells a runner how to
prepare that data and recognize the result. Keep all three in agreement when a contract changes.

## Design or revise a pipeline

- **Start with a runner's example.** Identify a representative input and the expected output someone
  could check by hand. For an existing directory, read `README.md`, `manifest.toml`, and the scripts
  and helpers on the affected path. For a new pipeline, start with `flowrs create NAME`.
- **Describe the input contract.** Fill in the pipeline README's `## Inputs` section with the layout
  under `-i`, required and optional files, formats, and relationships between them. An optional
  `[pipeline.input].include` selects files for the cache and resume fingerprint. Scripts can still
  read other files. Check required columns, referenced files, and domain rules where the data is
  consumed. For a worked example, see [Designing a pipeline](references/pipeline-design.md).
- **Give each result a producer.** Group commands that produce one meaningful result. Give work
  its own step when another step consumes its result or it needs independent scheduling, retries,
  or reuse. Connect producers to consumers with `depends_on`. Use `scatter` for independent items
  in a declared collection and `gather` when a scalar step consumes their results. Use a hook for
  a notification whose failure may leave the run successful.
- **Expose the choices the runner owns.** Declare domain settings such as `min_score` with types
  and meaningful bounds. Give a parameter a default when it makes sense across the intended inputs.
  Use a detector for a value discoverable from the data. Leave a choice required when only the
  runner knows the answer. FlowRs supplies `INPUT_DIR`, `OUT_DIR`,
  `TMP_DIR`, and each unit's `THREADS`. Read them in scripts. A parameter named `threads` collides
  even in lowercase. Check host, language, and conditional names too. [Reserved names](references/manifest.md#parameter-names)
- **Account for reuse.** Declare durable scalar results under `${OUT_DIR}` and per-item results
  under `${ITEM_OUT}`. Give downstream steps their own output paths. When caching, trace each
  result to the files, parameters, helpers, and tool versions that influence it. Include mutable
  parameter influences in `cache_key` on the steps that use them. Enable reuse only where changes
  to those influences can be tracked or controlled. [Cache behavior](references/running.md#cache)

## Verify an authored pipeline

1. Run `flowrs compile PIPELINE_DIR --json`. It validates the manifest and graph, runs the Makefile
   when present, and checks the built tree. Read diagnostics on stdout by `code` and `field` and
   review warnings on stderr.
2. Use `flowrs inspect PIPELINE_DIR -i INPUT_DIR` to compare the reported tracked paths with the
   README's input contract and the files the scripts read. Use `flowrs inspect PIPELINE_DIR
   --check-environment` separately for declared host requirements.
3. Run the small fixture in a fresh work directory outside the input tree. Compare actual output
   contents with the expected result. Exercise a documented failure that the compiler cannot see,
   such as a missing file referenced by a valid table. For cache or scatter changes, check reuse
   or per-item outcomes as appropriate. [Worked verification](references/pipeline-design.md#try-the-contract)

## Operate an existing pipeline

Inspect a directory, registered name, or `.flowpkg` with `flowrs inspect PIPELINE --json`. Run it
with `flowrs run PIPELINE -i INPUT_DIR -w WORK_DIR`. Read `WORK_DIR/status.json`, or
`WORK_DIR/TASK_ID/status.json` with `-t TASK_ID`. For a publisher access refusal, report the exact
error and package version to the publisher. Consult `flowrs COMMAND --help` for installed flags.

| When you need to… | Read |
| --- | --- |
| Design a reusable pipeline, write its README, or test what it promises | [Designing a pipeline](references/pipeline-design.md) |
| Edit manifest fields, parameters, output paths, dependencies, or collections | [Manifest contract](references/manifest.md) and [field schema](assets/manifest-v1.json) |
| Implement a step, detector, or hook in Bash, Python, R, or C++ | [Script environment and stdlib](references/stdlib.md) |
| Create, update, compile, inspect, package, register, run, slice, or resume | [Running FlowRs](references/running.md) |
| Interpret a command failure or a JSON diagnostic | [Exit codes and diagnostics](references/exit-codes.md) |
| Find a failed item, read a log, or explain a cached or skipped result | [Reading status.json](references/status-json.md) |
