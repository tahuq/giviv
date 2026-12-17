# Using giviv

This usage guide shows how to run giviv on archives, from a one-off bomb summary check to a step in a CI job.

```sh
python -m giviv sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
