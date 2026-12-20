# Shadow CLI

Shadow runs a project's heavy commands (dev servers, builds, databases) on a
Linux server while they look and feel local on your Mac.

## Install

```sh
curl -fsSL https://github.com/raiharsh88/shadow-cli/releases/latest/download/install.sh | sh
```

Requires macOS 12 or later, Apple silicon or Intel. The installer puts one
file, `shadow`, in `~/.local/bin` (no sudo) and checks every download against
the release's `SHA256SUMS` (SHA-256) before installing it. A specific version:
`... | sh -s -- --version v0.5.0`.

More at [shadowcli.dev](https://shadowcli.dev).

## Licence

The binaries in these releases are proprietary; no licence is granted yet.
This repository holds releases only, not source code.
