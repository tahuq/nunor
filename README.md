# nunor

nunor exists because type scan on media types kept going wrong in our scripts.

Type scan checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/nunor/releases) and [wiki](https://github.com/tahuq/nunor/wiki)

## Quick start

```sh
npx nunor sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: multipart boundaries must not appear inside any part body; and separately, type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:tahuq/nunor
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Parameters like charset are part of the media type and change its meaning.
- File extensions map to types differently across operating systems.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken types; they are listed instead.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[WARN] nunor type=1 multipart boundaries must not appear inside any part body
[FIXABLE] nunor type=2 type and subtype are case-insensitive, parameter values may 
[WARN] nunor type=3 application/octet-stream is the safe default for unknown bin
[WARN] nunor type=4 parameters like charset are part of the media type and chang
[FIXABLE] nunor type=5 file extensions map to types differently across operating sy
[WARN] nunor type=6 browsers sniff content and may ignore a declared type unless
[OK] nunor type=7 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
