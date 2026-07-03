# Technical Setup — Verified Findings

Everything in this file was verified by running the command shown and observing its
output during the trial. Raw output is in
[`../evidence/week1/terminal-log.md`](../evidence/week1/terminal-log.md).

## Environment

| Item | Value |
| --- | --- |
| OS | macOS (Tahoe) |
| Shell | zsh |
| Install location | `~/.gno/bin` |

## Installation

Installed via the official installer and added the bin directory to PATH:

```bash
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
export PATH="$PATH:$HOME/.gno/bin"
```

## Binaries present

After install, the following five binaries were present in `~/.gno/bin` and
resolvable on PATH:

```
gno
gnokey
gnodev
gnobro
gnoweb
```

## Versions observed

```
gno version:    chain/gnoland1.1
gnokey version: develop
```

## Verification result

All five toolchain binaries installed and resolved on PATH in this environment. The
`gno test` and `gnodev` workflows both ran successfully against these binaries (see
[`code-trial.md`](code-trial.md)).

> Note: versions above are exactly what this machine reported at trial time. They are
> recorded as-is and may differ on other machines or later releases.
