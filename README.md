# mubik

mubik exists because currency watch on locale identifiers kept going wrong in our scripts.

mubik - pin scan for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/jilod/releases) and [wiki](https://github.com/gomyx/jilod/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/jilod
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mubik sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, build arguments declared before FROM are only visible to FROM lines.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
mubik [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
mubik [repair] instruction #2: build arguments declared before FROM are only visible to FRO
mubik [repair] instruction #3: a .dockerignore file controls what reaches the build context
mubik [note] instruction #4: each RUN line creates a layer, so cleanup in a later line do
mubik [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
mubik [repair] instruction #6: the latest tag is mutable and breaks reproducible builds
mubik [note] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
mubik [repair] instruction #8: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
