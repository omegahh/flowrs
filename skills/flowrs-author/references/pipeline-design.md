# Designing a pipeline

Work backward from the result a runner needs. Identify the data a program must read to produce it,
the choices the runner can vary, and the conditions that could make an apparently successful result
incorrect.

A step is FlowRs's unit of one program execution with one declared set of outputs. It also owns
one log, one exit status, one retry and failure policy, one cache decision, one thread
allocation, one skip or resume decision, and one cleanup boundary. Decide the step boundaries first.
Then connect them according to the data dependencies. Split work into a new step when its
intermediate result has a separate consumer, a different resource need, its own failure policy, a
reuse or cache boundary, or needs cleanup of its own. Keep work inside one step when the intermediate
data is private to that program and nothing else reads it. Do not add steps to mirror a tool's
internal stages.

For example, one program can count qualifying lines in a document. A collection lets FlowRs apply
that program to each document and record which one failed. Add a gather step if the runner also
needs a combined report.

## Write the runner's contract

`flowrs create line-counts` supplies a manifest, README, scripts, and stdlib. Replace the scaffold
examples as you implement the pipeline. Tell a new runner what the pipeline produces, which tools
or versions it needs, how to invoke it, and where to find and interpret the outputs. When sharing a
`.flowpkg`, supply the README alongside it so its data preparation instructions reach the runner.
Write command examples using the package path and input/work paths the runner will receive.

Give `README.md` a literal `## Inputs` heading. When `[pipeline.input]` is declared, `flowrs check`
warns if the heading is missing. The check verifies that the heading exists but does not assess the
section's content. Use a directory layout or example row to explain required and optional files,
formats, path bases, and relationships. Include conventions
such as units, ordering, compression, or symlink targets when they affect what the runner supplies.
Here is the line counter's input section.

```markdown
## Inputs

Pass the directory containing `documents.tsv` to `-i`. This UTF-8 tab-separated table needs a
header with `document` and `filename` columns and at least one data row. Give each document a
unique, nonempty ID. Each `filename` is a single `.txt` filename under `texts/`. Spaces in names
are allowed. Every row needs a readable UTF-8 text file. An empty text file is valid and counts
as zero lines. No other files are required.

For example, the row `west<TAB>west notes.txt` refers to `texts/west notes.txt`.
```

The corresponding output promise is one `count.txt` in each item's output directory, containing a
single decimal integer. A line qualifies when its length after trimming whitespace is at least
`min_chars` characters. With the default of one, this counts nonblank lines.

## Express the contract in FlowRs

Replace the generated `line-counts/manifest.toml` with this manifest.

```toml
[pipeline]
name = "line-counts"
version = "1.0.0"

[pipeline.input]
include = ["documents.tsv", "texts/*.txt"]

[pipeline.requires]
tools = ["python3"]

[collections.documents]
source = "documents.tsv"
id_column = "document"

[params.min_chars]
type = "integer"
min = 1
default = 1
description = "Minimum characters on a line after trimming whitespace"

[[errors]]
code = "BAD_DOCUMENT"
exit_code = 20
category = "input"
message = "A document row must name a readable UTF-8 text file"

[steps.count]
exec = "count.py"
label = "Count qualifying lines"
scatter = "documents"
threads = 1
outputs = ["${ITEM_OUT}/count.txt"]
cache = true
cache_key = ["min_chars"]
```

FlowRs checks the collection structure and item IDs. It resolves the parameter before launching a
step and supplies `MIN_CHARS` to that process. The include patterns cover both the table and the
files the code opens. FlowRs requires at least one trackable file
across the patterns. The meaning of `filename` belongs to the pipeline.

Create `line-counts/steps/count.py` with the following code.

```python
import json
import os
from pathlib import Path

from flowrs import die

item = json.loads(Path(os.environ["FLOWRS_ITEM_FILE"]).read_text(encoding="utf-8"))
name = item.get("filename", "")
if Path(name).name != name or not name.endswith(".txt"):
    die("BAD_DOCUMENT", f"{item['id']}: expected a .txt filename in column 'filename'")

path = Path(os.environ["INPUT_DIR"]) / "texts" / name
minimum = int(os.environ["MIN_CHARS"])
try:
    with path.open(encoding="utf-8") as lines:
        count = sum(len(line.strip()) >= minimum for line in lines)
except (OSError, ValueError) as error:
    die("BAD_DOCUMENT", f"{item['id']}: cannot read {path}: {error}")

(Path(os.environ["ITEM_OUT"]) / "count.txt").write_text(f"{count}\n", encoding="utf-8")
```

The script gets the filename from the row and leaves the item ID available for error messages.
`ITEM_OUT` already identifies the right directory for that execution. A failed file read exits with
`BAD_DOCUMENT` before writing a count. A successful read of an empty document writes `0`.

## Try the contract

Run these commands from the directory containing `line-counts/`, using fresh `input/` and `work/`
directories. The fixture includes a space in a filename and two different expected results.

```bash
mkdir -p input/texts
printf 'document\tfilename\nwest\twest notes.txt\neast\teast.txt\n' > input/documents.tsv
printf 'map\n\n atlas \n' > 'input/texts/west notes.txt'
touch input/texts/east.txt
flowrs check ./line-counts --json
flowrs inspect ./line-counts -i input
flowrs inspect ./line-counts --check-environment
flowrs run ./line-counts -i input -w work -t first
cat work/first/items/documents/{west,east}/count.txt
```

Expect `2` and `0`. A declared-output check alone would accept a file containing the wrong number.
Two changes exercise different parts of the contract.

- Run under a new task ID in the same work directory with `-p min_chars=4`. Expect `1` and `0`.
  Repeat with the same parameter and another new ID. The item records in `status.json` should say
  `cached` and the restored files should contain those values.
- In a copy of the input fixture, change `west notes.txt` in the table to `missing.txt`. Input
  inspection still counts tracked files. A fresh run on that copy should fail the `west` item with
  exit `20`. Its log should identify the missing file, and the `east` item should still produce `0`.

For a different pipeline, choose cases that distinguish its own promises. A retry should leave one
valid result. A gather should read the intended item outputs even when their IDs differ from their
directory keys. If a tool or external dataset version can change the answer, account for it before
testing cache reuse. A path parameter identifies a location, and a file can change at that location.

Prioritize checks for documented input requirements and failures observed with supported inputs.
Add defensive handling when it protects a documented contract or addresses a demonstrated failure.

## Review before release

- The README describes the same inputs, parameters, outputs, and failure behavior implemented by
  the manifest and scripts.
- For numeric results, document units, rounding, and zero-denominator behavior. Validate calculated
  values before writing them, since finite inputs can overflow intermediate arithmetic.
- Every persistent output has a clear producer and a stable path. Temporary files use the scratch
  roots, and downstream steps leave upstream outputs intact.
- Input tracking and each cached step's `cache_key` cover all inputs and parameters that can
  change the result. Scripts pass `THREADS` to their tools and validate the files they consume.
- A representative valid fixture produces the documented content. A meaningful invalid fixture
  produces a useful error in the expected step or item record, with a log that explains the cause.
