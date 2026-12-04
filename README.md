# FlowRs

[![FlowRs version](https://img.shields.io/github/v/release/omegahh/flowrs?color=58bd9f&style=popout)](https://github.com/omegahh/flowrs/releases/latest)
[![Skills included](https://img.shields.io/badge/skills-included-8b5cf6?style=popout)](https://github.com/omegahh/flowrs/tree/main/skills/flowrs-author)
[![Agent friendly](https://img.shields.io/badge/agents-friendly-3b82f6?style=popout)](https://github.com/omegahh/flowrs/blob/main/docs/exit-codes.md#machine-readable-diagnostics)
[![HPC shared filesystems](https://img.shields.io/badge/HPC-shared%20filesystems-0891b2?style=popout)](https://github.com/omegahh/flowrs/blob/main/docs/running.md#filesystem-requirement)

**A workflow engine for reproducible computational pipelines.**

FlowRs runs pipelines described by a TOML manifest and scripts. It schedules independent steps in
parallel within one thread budget, resolves parameters, and records results for you and your
automation. It can also run steps across data collections (scatter/gather), reuse cached results,
resume interrupted runs, and run lifecycle hooks. Scaffolds include helpers for Bash, Python, R, and
C++.

## Install

Release archives contain a statically linked Linux x86_64 binary, shell completions, the authoring
skill, and this guide. You do not need a Rust toolchain to install or run the release binary.

```bash
curl -LO https://github.com/omegahh/flowrs/releases/latest/download/flowrs-linux-x86_64.tar.gz
curl -LO https://github.com/omegahh/flowrs/releases/latest/download/flowrs-linux-x86_64.tar.gz.sha256
sha256sum -c flowrs-linux-x86_64.tar.gz.sha256
tar xzf flowrs-linux-x86_64.tar.gz
sudo install -m755 flowrs /usr/local/bin/flowrs
flowrs --version
```

The archive layout is:

```text
flowrs                 # CLI executable
README.md              # this guide
completions/           # bash, zsh, and fish
skills/                # FlowRs authoring skill and references
```

### Shell completions

```bash
# Bash
sudo install -m644 completions/flowrs.bash /etc/bash_completion.d/flowrs

# Zsh
mkdir -p ~/.zsh/completion
cp completions/_flowrs ~/.zsh/completion/
# Add ~/.zsh/completion to fpath in ~/.zshrc.

# Fish
mkdir -p ~/.config/fish/completions
cp completions/flowrs.fish ~/.config/fish/completions/
```

## Quick start

Create a scaffold, validate it, and run it over an input directory:

```bash
flowrs create hello
flowrs compile ./hello --json
mkdir -p input work
flowrs run ./hello -i ./input -w ./work -t first
```

The scaffold contains a `manifest.toml`, step scripts, optional hook and detector directories, a
standard library, and a working example. `flowrs inspect` shows the steps, their dependencies, and
parameter definitions without running them:

```bash
flowrs inspect ./hello
flowrs inspect ./hello --check-environment
flowrs inspect ./hello --json
```

## Define a pipeline

A pipeline is a directory whose manifest names ordinary executable scripts:

```text
hello/
├── manifest.toml
├── steps/
│   └── greet.sh
├── hooks/                 # optional lifecycle hooks
├── bin/                   # optional detectors and helper executables
└── stdlib/                # supplied by `flowrs create`
```

This manifest declares one step, one output, and one parameter:

```toml
[pipeline]
name = "hello"
version = "0.1.0"

[steps.greet]
exec = "greet.sh"
label = "Write greeting"
outputs = ["${OUT_DIR}/hello.txt"]

[params.message]
type = "string"
default = "Hello from FlowRs"
```

`steps/greet.sh` can use the bundled Bash helpers:

```bash
#!/usr/bin/env bash
set -euo pipefail

log_info "Writing greeting"
printf '%s\n' "$(get_config message)" > "${OUT_DIR}/hello.txt"
```

Steps can depend on other steps with `depends_on`. FlowRs runs ready steps in parallel within one
thread budget. Parameters can come from manifest defaults, profiles, detectors, a config file, or
repeated `-p KEY=VALUE` overrides. See the [manifest reference](https://github.com/omegahh/flowrs/blob/main/docs/manifest-reference.md)
for fields, validation rules, collections, hooks, and constraints.

## Validate and share

Validate a pipeline before running it:

```bash
flowrs compile ./hello
```

Use `--json` when a tool needs a stable diagnostics envelope:

```bash
flowrs compile ./hello --json
```

Share a validated source directory or bundle it as a plaintext `.flowpkg` with
`flowrs compile ./hello -o hello.flowpkg`. Run either form with the same command. See the
[distribution guide](https://github.com/omegahh/flowrs/blob/main/docs/distributing.md) for sharing
a source tree or package.

FlowRs calls a pipeline directory `plaintext` and a plaintext `.flowpkg` `packaged`.
Publisher-authorized releases are `protected`. These names appear in registry listings and run output.

## Run and inspect results

The basic run command is:

```bash
flowrs run <PIPELINE> -i <INPUT_DIR> -w <WORK_DIR> [-t <TASK_ID>]
```

`<PIPELINE>` can be a directory, a `.flowpkg`, or a name registered with `flowrs registry add`.
Common options include:

```text
-p, --param KEY=VALUE       Override one parameter (repeatable)
-c, --config FILE           Read JSON, TOML, or KEY=VALUE parameters
-@, --threads N             Set the run's total thread budget
--max-in-flight N           Limit concurrent items within each scattered step
-s, --start-step STEP       Start at a step, skipping its predecessors
-e, --end-step STEP         Stop at a step, skipping its successors
-k, --skip-steps STEP ...   Skip named steps
--resume                    Continue a prior run
--keep-tmp                  Retain scratch after handled exit
```

Once run setup succeeds, FlowRs stores run records in the work directory. With `-t`, it uses
`WORK_DIR/TASK_ID/`. A validation refusal before setup can leave no record:

```text
status.json    # run identity, resolved parameters, and step results
logs/          # logs for steps, detectors, hooks, and scattered items
tmp/           # scratch base; use --keep-tmp to retain scratch
```

Use `status.json` for automation. It records the schema version, resolved parameters, run status,
step outcomes, exit codes, timings, and scattered item results. The [Running a pipeline guide](https://github.com/omegahh/flowrs/blob/main/docs/running.md)
covers step selection, resume, caching, signals, and in-flight limits.

## Registry

Register a pipeline or package for name-based execution:

```bash
flowrs registry add ./hello --name hello
flowrs run hello -i ./input -w ./work
flowrs registry list --detailed
flowrs registry list --json
flowrs registry remove hello
```

## Exit codes

The process code is intended for scripts:

| Code | Meaning |
| ---: | ------- |
| `1-63` | Pipeline-declared error codes, passed through from a step |
| `64` | Invalid command or supplied value |
| `65` | Malformed or corrupt input/package |
| `70` | Runtime or internal failure |
| `77` | Access identity is unusable |
| `78` | Manifest configuration is invalid |
| `79` | No usable release grant or token |
| `80` | A protected-release run lost its active server lease |

For a run, `status.json` identifies the step and its exit code. See the complete
[exit-code reference](https://github.com/omegahh/flowrs/blob/main/docs/exit-codes.md) for diagnostics and built-in step errors.
For access or package-opening failures, send the publisher the exact error and package version.

## Guides and references

- [Getting started](https://github.com/omegahh/flowrs/blob/main/docs/getting-started.md) - install FlowRs, run a pipeline, and read results
- [Pipeline author guide](https://github.com/omegahh/flowrs/blob/main/docs/authoring.md) - create and validate a pipeline
- [Manifest reference](https://github.com/omegahh/flowrs/blob/main/docs/manifest-reference.md) - manifest fields and rules
- [Runtime contract](https://github.com/omegahh/flowrs/blob/main/docs/runtime-contract.md) - environment variables, paths, and logs
- [Standard library](https://github.com/omegahh/flowrs/blob/main/docs/stdlib.md) - Bash, Python, R, and C++ helpers
- [Dependencies and parallelism](https://github.com/omegahh/flowrs/blob/main/docs/dependencies.md) - DAGs, trigger rules, and scatter/gather
- [Running a pipeline](https://github.com/omegahh/flowrs/blob/main/docs/running.md) - select steps, resume, cache results, and handle signals
- [Distributing](https://github.com/omegahh/flowrs/blob/main/docs/distributing.md) - share source trees and run supplied packages
- [Exit codes](https://github.com/omegahh/flowrs/blob/main/docs/exit-codes.md) - stable codes and machine-readable diagnostics

The public repository keeps the generated [manifest schema](https://github.com/omegahh/flowrs/blob/main/schema/manifest-v1.json),
[completions](https://github.com/omegahh/flowrs/tree/main/completions), [documentation](https://github.com/omegahh/flowrs/tree/main/docs), and [FlowRs authoring skill](https://github.com/omegahh/flowrs/tree/main/skills)
alongside this README. Editors can use the schema directly from
`https://raw.githubusercontent.com/omegahh/flowrs/main/schema/manifest-v1.json`.

Questions and bug reports belong in [GitHub Issues](https://github.com/omegahh/flowrs/issues).
