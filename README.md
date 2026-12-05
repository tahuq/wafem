# wafem

Lint-style link summary checks for HTML pages, implemented in TypeScript with zero dependencies.

Link summary checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about link summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wafem/releases) and [wiki](https://github.com/tahuq/wafem/wiki)

## The problem

The lang attribute affects hyphenation and screen reader voice. That alone justifies a check. Add the fact that inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:tahuq/wafem
```

Zero dependencies; requires Node 20 or newer.

## Quick start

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

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- A canonical link only helps when it points to a reachable page.
- Relative links resolve against the base element when one is present.
- Browsers repair broken markup differently than strict parsers.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken pages; they are listed instead.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers.

## Example run

```
[OK] wafem page=1 the lang attribute affects hyphenation and screen reader voi
[WARN] wafem page=2 inline event handlers block a strict content security policy
[FIXABLE] wafem page=3 heading levels are often skipped, which hurts navigation for
[WARN] wafem page=4 a canonical link only helps when it points to a reachable pa
[OK] wafem page=5 relative links resolve against the base element when one is 
[WARN] wafem page=6 browsers repair broken markup differently than strict parser
[WARN] wafem page=7 the lang attribute affects hyphenation and screen reader voi
[WARN] wafem page=8 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
