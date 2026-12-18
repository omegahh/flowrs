# FlowRs documentation

Choose a section based on your task. [Getting started](getting-started.md) covers installation and
running an existing pipeline. The [Pipeline author guide](authoring.md) explains how to build one.

## Run a pipeline

These pages explain run options, exit codes, and diagnostics:

| Page                        | Use it for                                             |
| --------------------------- | ------------------------------------------------------ |
| [Running a pipeline](running.md) | Plan and run options, step selection, resume, and caching |
| [Exit codes](exit-codes.md)      | Process codes and JSON diagnostics               |

## Develop and share a pipeline

Start with the [Pipeline author guide](authoring.md) to create and test a pipeline. Use these
references as you add features:

| Page                                            | Use it for                                                        |
| ----------------------------------------------- | ----------------------------------------------------------------- |
| [Manifest reference](manifest-reference.md)     | Manifest sections, fields, and validation rules                   |
| [Runtime contract](runtime-contract.md)         | Environment variables, paths, and logs                            |
| [Standard library](stdlib.md)                  | Helpers for Bash, Python, R, and C++                               |
| [Dependencies and parallelism](dependencies.md) | Step order, thread limits, scatter/gather, and teardown            |
| [Distributing](distributing.md)                 | Validate and share source trees or packages                       |

## Related material

- `stdlib/CONTRACT.md` in each scaffold describes the runtime helpers shipped with it.
- Use `schema/manifest-v1.json` to configure manifest editing and validation in your editor.
- Run `flowrs <command> --help` to see that command's options.
