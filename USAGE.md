# Using wafem

This usage guide shows how to run wafem on HTML pages, from a one-off link summary check to a step in a CI job.

```sh
npx wafem sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
