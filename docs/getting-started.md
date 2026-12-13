# Getting started

Use this guide to install FlowRs, run an existing pipeline, and check its results. A pipeline has a
TOML manifest and scripts. Its author defines the steps, parameters, dependencies, and expected
outputs. To build a pipeline, start with the [Pipeline author guide](authoring.md).

## Install

FlowRs releases provide a static Linux x86_64 binary. Download the archive and its checksum from the
[releases page](https://github.com/omegahh/flowrs/releases), verify the archive, unpack it, and put
the binary on your `PATH`:

```bash
curl -LO https://github.com/omegahh/flowrs/releases/latest/download/flowrs-linux-x86_64.tar.gz
curl -LO https://github.com/omegahh/flowrs/releases/latest/download/flowrs-linux-x86_64.tar.gz.sha256
sha256sum -c flowrs-linux-x86_64.tar.gz.sha256
tar xzf flowrs-linux-x86_64.tar.gz
sudo install -m755 flowrs /usr/local/bin/flowrs
flowrs --version
```

Shell completions are in the archive under `completions/`.

## Run a pipeline

The basic invocation is:

```bash
flowrs run <PIPELINE> -i <INPUT_DIR> -w <WORK_DIR> [-t <TASK_ID>]
```

`<PIPELINE>` may be a registered name, a pipeline directory, or a `.flowpkg` supplied by its
publisher. A `protected` package requires publisher-provided access on this machine. A `packaged`
file needs no access setup. For access refusals, contact the publisher and see
[exit codes 77 and 79](exit-codes.md). The input directory must exist and allow read and search
access. FlowRs can create the work directory if its parent exists and is writable. Use `-t` for every
run that shares a work directory. Give a run without `-t` a dedicated work directory so its
outputs cannot replace another task's directory.

Keep the work directory and any custom `--tmp-dir` separate from the input tree. Run writes can
overwrite inputs or change the input fingerprint. FlowRs fingerprints the whole input tree by
default, or only matching files when the pipeline declares input include patterns.

For parameter and run control details, see [Running a pipeline](running.md). Before a run, check
that the pipeline's requirements are available:

```bash
flowrs inspect <PIPELINE> --check-environment
```

Add `--json` for machine-readable output.

## Read the result

With `-t TASK_ID`, run records and logs sit under `<work>/<TASK_ID>/`. Without `-t`, they sit
directly under `<work>`. Temporary files live under `tmp/`:

```text
status.json    what the run did
logs/          stdout and stderr for each step execution, detector, and hook
tmp/<run>/     temporary files; --tmp-dir moves the base, --keep-tmp retains the run directory
```

Start with the console summary. Use `status.json` for details and automation. Its top-level status is
`running`, `completed`, or `failed`. The `schema_version` field identifies its format, and fields
that do not apply are omitted. `params` maps uppercase environment names to final string values. It
is an empty object when the run has no parameters, and absent when no parameter set was accepted.

Each step records its status and any available timing, exit code, error or skip reason. A
scattered step also lists its items. If a program could not start, check the row's `error` and
FlowRs stderr. There may be no process exit code or log output. Cached or skipped work may have
no new log. A run refused before setup can leave no record.

When reusing a task directory, a refusal can also leave its previous record in place. Check the
exit code and compare `started_at` with the invocation you ran. Wait for the FlowRs process to
exit before treating hook records as final. A terminal run status can appear while hooks finish.

To continue an interrupted or failed run, first confirm that the prior job has exited. Use the same
work directory and task ID with `--resume`. FlowRs warns when changes affect the resumed run, and
retained results can come from earlier inputs or parameter values. See [Resume](running.md#resume).

## Manage runs

- `cache = true` in the manifest reuses a step's outputs across runs when its tracked inputs and
  full cache identity match. See [Caching](running.md#caching).
- `--resume` continues the prior run using its recorded step selection; it cannot be combined with
  `-s`, `-e`, or `-k`.
- `flowrs registry add demo.flowpkg --name demo` gives a package a stable name. Use `flowrs registry
  list` and `flowrs registry remove demo` to manage registered names. Pass a registered name to
  `flowrs run` to select that package.
- `--keep-tmp` keeps the `tmp/<run>/` directory so you can inspect temporary files written by
  steps, detectors, or hooks.

To build a pipeline, continue with the [Pipeline author guide](authoring.md) and the
[Manifest reference](manifest-reference.md).
