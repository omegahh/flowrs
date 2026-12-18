# **FlowRs** - A workflow engine for reproducible computational pipelines

<p align="center">
  <img src="logo.png" alt="FlowRs logo" width="800">
</p>

[![FlowRs version](https://img.shields.io/github/v/release/omegahh/flowrs?color=58bd9f&style=popout)](https://github.com/omegahh/flowrs/releases/latest)
[![Skills included](https://img.shields.io/badge/skills-included-8b5cf6?style=popout)](https://github.com/omegahh/flowrs/tree/main/skills/flowrs-author)
[![Agent friendly](https://img.shields.io/badge/agents-friendly-3b82f6?style=popout)](https://github.com/omegahh/flowrs/blob/main/docs/exit-codes.md#machine-readable-diagnostics)
[![HPC shared filesystems](https://img.shields.io/badge/HPC-shared%20filesystems-0891b2?style=popout)](https://github.com/omegahh/flowrs/blob/main/docs/running.md#filesystem-requirement)

FlowRs runs pipelines described by a TOML manifest and scripts. It schedules independent steps in
parallel within one thread budget, determines parameter values, and records results for you and
your automation. It can also run a step for each item in a collection and gather the results
(scatter/gather), reuse cached results, resume a prior run, and run hook scripts at selected points.
The starter files include helpers for Bash, Python, R, and C++.

## Install

Release archives contain a statically linked Linux x86_64 binary, shell completions, an AI-agent
skill for creating and running FlowRs pipelines, and this guide. You do not need a Rust toolchain to
install or run the release binary.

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

Create a starter pipeline, validate it, and run it over an input directory:

```bash
flowrs create hello
flowrs check ./hello --json
mkdir -p input
flowrs plan ./hello -i ./input -w ./work --json
flowrs run ./hello -i ./input -w ./work -t first
```

The starter pipeline contains a `manifest.toml`, step scripts, optional hook and detector
directories, a standard library, and a working example. Text inspect shows the steps, their
dependencies, parameter definitions, and collection declarations. The JSON manifest projection
also exposes input patterns and required tools and libraries without running pipeline units:

```bash
flowrs inspect ./hello
flowrs inspect ./hello --check-environment
flowrs inspect ./hello --json
flowrs inspect ./hello -i ./input --json
```

The last command returns a JSON report for input reconciliation with fingerprint counts and untracked
files. It has a separate shape from the manifest projection.

## Define a pipeline

A pipeline is a directory containing a manifest and the executable scripts it declares:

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

Steps can depend on other steps with `depends_on`. FlowRs runs independent steps in parallel while
respecting dependencies and one shared thread budget. Parameters can come from manifest defaults,
profiles, detectors, a config file, or repeated `-p KEY=VALUE` overrides. See the
[manifest reference](https://github.com/omegahh/flowrs/blob/main/docs/manifest-reference.md) for
fields, validation rules, collections, hooks, and constraints.

## Validate and share

Use `check` on a source directory to validate the manifest, graph, parameter declarations, and
declared step, detector, and hook files. The check runs no pipeline or build code and writes no
files.

```bash
flowrs check ./hello
```

Add `--json` for machine-readable diagnostics. Review warnings even when the command succeeds.
A missing direct program counts as buildable if the directory contains a `Makefile`.

```bash
flowrs check ./hello --json
```

Share the source directory or bundle it as a plaintext `.flowpkg` with
`flowrs check ./hello --compile hello.flowpkg`. This mode runs `make clean` and `make` if a
`Makefile` exists, then checks the built files before writing the package. See the
[distribution guide](https://github.com/omegahh/flowrs/blob/main/docs/distributing.md) for sharing
a source tree or package.

A source directory is labeled `plaintext`, a plain `.flowpkg` is `packaged`, and a release package
that needs access configured by its publisher is `protected`. FlowRs uses these labels in registry
listings and run output.

## Run and inspect results

Preview the selected graph, parameter values available without detectors, input fingerprint, and
cache state before running:

```bash
flowrs plan <PIPELINE> -i <INPUT_DIR> -w <WORK_DIR> [--json]
```

`plan` does not create the work directory or a local run claim, write `status.json`, start detectors
or hooks, or execute pipeline steps. Detector-dependent values stay unknown, and cache predictions
are unknown when an unresolved value affects an identity. Packaged pipelines may be opened in private
temporary storage. Protected packages contact the release server and use the same authorization and
lease path as a run. See the [planning guide](docs/running.md#plan-before-running) for details.

The basic run command is:

```bash
flowrs run <PIPELINE> -i <INPUT_DIR> -w <WORK_DIR> [-t <TASK_ID>]
```

`<PIPELINE>` can be a directory, a `.flowpkg`, or a name registered with `flowrs registry add`.
Common options include:

```text
-p, --param KEY=VALUE       Override one parameter (repeatable)
-c, --config FILE           Read flat scalar parameters from a .toml file
-@, --threads N             Set the run's total thread budget
--max-in-flight N           Limit concurrent items within each scattered step
-s, --start-step STEP       Run the selected step and steps that depend on it
-e, --end-step STEP         Run the selected step and its dependencies
-k, --skip-steps STEP ...   Treat named steps as already prepared
--resume                    Continue work or run newly added downstream steps
--keep-tmp                  Keep scratch files after the run
```

FlowRs stores run records in the work directory once the run starts. With `-t TASK_ID`, the run
directory is `WORK_DIR/TASK_ID/`. Give runs without `-t` a dedicated work directory, since their
outputs can replace other task directories in a shared work root. Keep work and scratch directories
separate from inputs, and confirm that a prior run has exited before resuming it.

If FlowRs rejects the command or pipeline before the run starts, it may not create `status.json`.
During a run, the task directory can contain these entries.

```text
status.json    # run identity, resolved parameters, and step results
logs/          # logs for steps, detectors, hooks, and scattered items
tmp/           # temporary files, retained when --keep-tmp is used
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

With `run` and `inspect`, a registered name takes precedence over a same-named local directory.
Use `./hello` to select the local directory explicitly. The `.flowpkg` extension is reserved for
filesystem paths, so choose a registration name without that extension. Adding an existing name
replaces its registration.

## Exit codes

Scripts can inspect the FlowRs exit code to determine how a command ended.

|   Code | Meaning                                                   |
| -----: | --------------------------------------------------------- |
| `1-63` | Pipeline-declared error codes, passed through from a step |
|   `64` | The command or one of its supplied values is invalid      |
|   `65` | Input data or a package is malformed or corrupt           |
|   `70` | Runtime or process failure, including a FlowRs error      |
|   `77` | Protected-release access was denied by identity or policy |
|   `78` | Manifest is invalid                                       |
|   `79` | No usable access is available for a protected release     |
|   `80` | Access to a protected release was lost during the run     |

When a step fails, `status.json` identifies the step and its exit code when available.
If the program could not start, read the step's `error` and FlowRs stderr. See the complete
[exit-code reference](https://github.com/omegahh/flowrs/blob/main/docs/exit-codes.md) for diagnostics
and built-in step error codes. If FlowRs cannot access or open a package, send the publisher the
exact error and package version.

## Guides and references

- [Getting started](https://github.com/omegahh/flowrs/blob/main/docs/getting-started.md) - install FlowRs, run a pipeline, and read results
- [Pipeline author guide](https://github.com/omegahh/flowrs/blob/main/docs/authoring.md) - create and validate a pipeline
- [Manifest reference](https://github.com/omegahh/flowrs/blob/main/docs/manifest-reference.md) - manifest fields and rules
- [Runtime contract](https://github.com/omegahh/flowrs/blob/main/docs/runtime-contract.md) - environment variables, paths, and logs
- [Standard library](https://github.com/omegahh/flowrs/blob/main/docs/stdlib.md) - Bash, Python, R, and C++ helpers
- [Dependencies and parallelism](https://github.com/omegahh/flowrs/blob/main/docs/dependencies.md) - step dependencies, trigger rules, and scatter/gather
- [Running a pipeline](https://github.com/omegahh/flowrs/blob/main/docs/running.md) - select steps, resume, cache results, and handle signals
- [Distributing](https://github.com/omegahh/flowrs/blob/main/docs/distributing.md) - share source trees and run supplied packages
- [Exit codes](https://github.com/omegahh/flowrs/blob/main/docs/exit-codes.md) - stable codes and machine-readable diagnostics

The public repository keeps the generated [manifest schema](https://github.com/omegahh/flowrs/blob/main/schema/manifest-v1.json),
[completions](https://github.com/omegahh/flowrs/tree/main/completions), [documentation](https://github.com/omegahh/flowrs/tree/main/docs), and [FlowRs authoring skill](https://github.com/omegahh/flowrs/tree/main/skills)
alongside this README. Editors can use the schema directly from
`https://raw.githubusercontent.com/omegahh/flowrs/main/schema/manifest-v1.json`.

Questions and bug reports belong in [GitHub Issues](https://github.com/omegahh/flowrs/issues).
