# Shadow CLI

Shadow runs a project's heavy commands (dev servers, builds, databases) on a
Linux server while they look and feel local on your Mac.

## Install

```sh
curl -fsSL https://github.com/raiharsh88/shadow-cli/releases/latest/download/install.sh | sh
```

Requires macOS 12 or later, Apple silicon or Intel. The installer puts one
file, `shadow`, in `~/.local/bin` (no sudo) and checks every download against
the release's `SHA256SUMS` (SHA-256) before installing it. If `~/.local/bin`
is not on your PATH, it adds one line ending in `# shadow installer: PATH` to
your shell's start-up file and, when it can without sudo, links `shadow` into
a folder already on PATH, so `shadow login` works right away
(`... | sh -s -- --no-modify-path` to skip that; `--uninstall` undoes it).
A specific version: `... | sh -s -- --version v0.5.1`.

More at [shadowcli.dev](https://shadowcli.dev).

## Licence

The binaries in these releases are proprietary; no licence is granted yet.
This repository holds releases only, not source code.
