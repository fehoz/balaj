# Using balaj

This usage guide shows how to run balaj on environment files, from a one-off unused scan check to a step in a CI job.

```sh
npx balaj input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
