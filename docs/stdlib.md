# Use the standard library

Every scaffold includes a standard library for Bash, Python, R, and C++. It provides logging,
configuration access, error reporting, command helpers, and input-health checks. The full API
reference is `stdlib/CONTRACT.md`.

## Load the helpers

| Language | Setup |
| --- | --- |
| Bash | FlowRs sets `BASH_ENV` when `stdlib/bash/flowrs.sh` exists, and non-interactive Bash loads it automatically |
| Python | FlowRs adds its location to `PYTHONPATH` so scripts can import `flowrs` |
| R | FlowRs sets `R_PROFILE_USER` when `stdlib/r/flowrs.R` exists. Some startup options bypass it |
| C++ | Include `flowrs.hpp` and compile with C++17, the supplied include paths, and zlib |

Bash scripts choose their own shell options:

```bash
#!/usr/bin/env bash
set -euo pipefail
quality=$(get_config quality 20)
require_dir "$INPUT_DIR" "input directory"
log_info "quality=$quality"
printf '%s\n' "$quality" > "$OUT_DIR/result.txt"
```

Python:

```python
from flowrs import Context, Logger

ctx = Context.from_env()
log = Logger()
quality = ctx.get_config("quality", default=20, cast=int)
ctx.require_dir(ctx.input_dir, "input directory")
(ctx.out_dir / "result.txt").write_text(f"quality={quality}\n")
log.info("done")
```

R:

```r
quality <- get_config_int("quality", 20L)
log_info(paste("quality =", quality))
```

C++ builds need these options, or their Makefile equivalents:

```bash
g++ -std=c++17 -Istdlib/cpp -Istdlib/cpp/vendor sources/analyze.cpp -o steps/analyze -lz
```

## Read configuration and log messages

Configuration helpers read uppercase environment names. `get_config` accepts a fallback, and typed
helpers are available. Boolean parsing works the same in all four languages. Recognized true and
false spellings are accepted without regard to case or surrounding whitespace. Empty values use the
fallback. Other non-empty values trigger a language-specific error. Bash uses `die`, Python raises
`ValueError`, R raises an error, and C++ throws `std::invalid_argument`.

In Bash, `get_config_bool` returns a shell status, not printed text:

```bash
if get_config_bool enabled false; then
  log_info "enabled"
fi
```

Logging helpers provide info, warn, debug, and trace levels. Messages go to the execution logs, and
console verbosity controls which messages appear on screen. Use `die` to log an error and stop the
unit.

## Report errors

For a declared `[[errors]]` code:

```bash
die NO_INPUT_DATA "nothing under $INPUT_DIR"
```

For an unclassified failure:

```bash
die "cannot open the reference" 3
```

The first argument is treated as an error name only when it matches `FLOWRS_ERROR_MAP`. Otherwise,
it is a message, and the exit code defaults to 1. Prefer declared error names to hardcoded numbers.
Python and R expose `die`. C++ uses `log.die`.

## Run external commands

Use `run` with an argument vector for ordinary tools. Arguments remain separate even when they
contain spaces, glob characters, quotes, dollar signs, or are empty. Use `run_sh` for pipelines,
redirections, and other Bash syntax. Pass values as separate positional arguments and quote them
inside the script.

```bash
run samtools index "$INPUT_DIR/reads.bam"
run_sh 'gzip -t -- "$1"' "$INPUT_DIR/reads.fq.gz"
```

Python uses `run([...])` and `run_sh(script, *args)`. R uses `run(c(...))` and
`run_sh(script, ...)`. C++ uses `flowrs::run(log, {...})` and
`flowrs::run_sh(log, script, {...})`. The shell helper runs Bash with `pipefail`.

Command output inherits the unit log. Each helper accepts a log file for combined stdout and
stderr capture. Bash uses `--log FILE`; Python, R, and C++ use `log_file`. Python, R, and C++
propagate failures by default and accept `check=False` for status handling. Bash returns the
command status, so `set -euo pipefail` propagates failures.

The wrappers normally include arguments in their own command messages. These messages can reach
unit logs even in a quiet run. Use the following options with `run` or `run_sh` to show only the
executable in wrapper messages, including checked failures.

| Language | Omit arguments from wrapper messages |
| --- | --- |
| Bash | `run --no-log-args -- COMMAND ARG...` |
| Python | `run(argv, log_args=False)` |
| R | `run(argv, log_args = FALSE)` |
| C++ | `flowrs::run(log, argv, "", true, flowrs::CommandLogging::ExecutableOnly)` |

For `run_sh`, this also omits the shell source. The command still receives the original arguments.
Child output, shell tracing, and process listings can still expose them. When a tool supports it,
pass credentials through an environment variable, standard input, or a credential file. Accepted
FlowRs parameters are recorded in `status.json`, so keep credentials out of `[params]`.

## Validate required resources

The table shows how each `require_*` helper reports a failed requirement. Reportable built-in names
are available in `status.json` and can be used as `on_error` keys.

| Helper | Checks | Error on failure |
| --- | --- | --- |
| `require_file(path, desc)` | Path is a file | `MISSING_INPUT` |
| `require_dir(path, desc)` | Path is a directory | `MISSING_INPUT` |
| `require_nonempty(path, desc)` | Path is a non-empty file | `MISSING_INPUT` |
| `require_var(name, desc)` | Environment variable is non-empty | `MISSING_INPUT` |
| `require_command(cmd, desc)` | Executable is on `PATH` | `COMMAND_NOT_FOUND` |
| `require_package(pkg, desc)` | R only, installed package is available | Plain message, exit 1 |

In C++, pass the logger first, as in `flowrs::require_file(log, path, "input file")`.
`require_var` logs the variable name without its value.

## Report a detected parameter

Use these helpers to send a detected parameter to FlowRs on stderr. They emit the required timestamped
`[FLOWRS:PARAM]` line, so do not construct the tag manually:

| Language | Helper |
| --- | --- |
| Bash | `report_param READ_LENGTH 250` |
| Python | `Logger().report_param("READ_LENGTH", "250")` |
| R | `report_param("READ_LENGTH", "250")` |
| C++ | `log.report_param("READ_LENGTH", "250")` |

FlowRs trims whitespace around the reported value before type conversion and preserves whitespace
inside it. Detector answers are one-line values.

Report each parameter once per detector execution. Step scripts do not use this channel for
parameter resolution. If a detector gives no answer, FlowRs uses the base default with a warning
when one exists. Without a default, resolution fails. Duplicate or invalid answers, timeouts, and
missing scripts fail even when a default exists. Detector failures exit 78, which means the problem
is in the pipeline's detector. See [Detectors](manifest-reference.md#detector--a-computed-default).

## Check input files

Health helpers return no error for healthy input and a reportable built-in name otherwise. An absent
path returns `MISSING_INPUT`. A present path that cannot be read as a regular file returns
`UNREADABLE`. FASTQ and FASTA helpers use the same path checks through `text_health`. These examples
check a FASTQ file. In Python, R, and C++, `path` represents its file path.

**Bash**

```bash
err=$(fastq_health "$INPUT_DIR/reads.fq.gz") || die "$err"
```

**Python**

```python
from flowrs import fastq_health, die

err = fastq_health(path)
if err:
    die(err)
```

**R**

```r
err <- fastq_health(path)
if (!is.null(err)) die(err)
```

**C++**

```cpp
auto err = flowrs::fastq_health(path);
if (!err.empty()) log.die(err);
```

`gzip_health` checks gzip magic, decompresses the beginning of the stream, and detects double
compression. `text_health` checks encoding and null bytes. `fastq_health` and `fasta_health` also
sniff the format of plain or gzipped input. These helpers use reportable built-in error codes, so
you do not need to declare them in `[[errors]]`. See
[Exit codes](exit-codes.md#reportable-built-in-codes). Use `MISSING_DATABASE` with `die` when a
required database is absent.

Byte-oriented health checks inspect the first 8 KiB and may miss later corruption. FASTQ shape
checks read the first three lines, so long reads are supported. A direct call to `read_head` reads
64 KiB by default. To check record structure more deeply, pass the number of records to inspect:

```bash
err=$(fastq_health "$INPUT_DIR/reads.fq.gz" 10000) || die "$err"
```

An input with fewer complete records than requested is healthy. A partial record is a shape error,
and a truncated gzip stream found during a deeper read reports `INCOMPLETE_GZIP`. Problems beyond
the inspected records can still go undetected. Use `gzip -t` to check the entire gzip stream. Deeper
reads support concatenated gzip members, including records split across member boundaries. CRLF
alone does not make a file unhealthy.

Python, R, and C++ also provide `read_lines(path, lines)`. It returns the requested lines and a
stream-integrity flag. The lines stay in memory, so very long lines or large counts can use a lot
of memory.

FlowRs writes each unit's full stdout and stderr to its log. For tags and failure excerpts, it
parses only the first 64 KiB of a line. Longer lines remain in the log, but FlowRs does not parse
them as detector claims.

Sequence helpers include FASTQ mate-name prefixes. For example, `sample_R1.fastq.gz` and
`sample_R2.fastq.gz` both map to `sample` in Bash, Python, R, and C++.

## Update supplied files

Use `flowrs create PIPELINE --update` to refresh the supplied standard library and language
configuration. Keep your own scripts and libraries separate so the update does not replace them.
