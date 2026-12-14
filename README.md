# zodan

zodan exists because alt missing on HTML pages kept going wrong in our scripts.

Alt missing checks for HTML pages (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/zodan/releases)
- [Wiki](https://github.com/tahuq/zodan/wiki)

## The problem

Heading levels are often skipped, which hurts navigation for screen readers. That alone justifies a check. Add the fact that the lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:tahuq/zodan
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx zodan sample.html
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
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Checks

- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.
- Inline event handlers block a strict content security policy.
- Relative links resolve against the base element when one is present.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page. Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present.

## Example run

```
[OK] zodan page=1 heading levels are often skipped, which hurts navigation for
[WARN] zodan page=2 the lang attribute affects hyphenation and screen reader voi
[WARN] zodan page=3 browsers repair broken markup differently than strict parser
[OK] zodan page=4 a canonical link only helps when it points to a reachable pa
[OK] zodan page=5 inline event handlers block a strict content security policy
[FIXABLE] zodan page=6 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- No release yet.
