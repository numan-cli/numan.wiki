# Numan Wiki

**Numan** is a cross-platform package manager for [Nushell](https://www.nushell.sh/). It installs plugins, modules, scripts, and completions from signed registries, pins immutable artifacts in a lockfile, and activates them with Nu only when you ask. Installs stay inert until you run `numan activate`.

Built in Rust for Linux, macOS, and Windows. Current release: **[v0.1.4](https://github.com/tonythethompson/numan/releases/tag/v0.1.4)**.

| | |
|---|---|
| Repository | [tonythethompson/numan](https://github.com/tonythethompson/numan) |
| Official registry | [numan-registry](https://tonythethompson.github.io/numan-registry/) |
| License | MIT |

## Start here

1. [Installation](Installation) — binaries, Homebrew, crates.io, winget, from source
2. [Quick Start](Quick-Start) — `init` → `registry sync` → `install` → `activate` → `doctor`
3. [CLI Reference](CLI-Reference) — command and flag overview

## Concepts

- [Introduction](Introduction) — what Numan is and why it exists
- [Inert Installation](Inert-Installation) — install never touches Nu
- [Activation and Deactivation](Activation-and-Deactivation) — plugins and module autoloads
- [Architecture](Architecture) — module layout and data flow

## Day-to-day use

- [Doctor](Doctor) — diagnose and repair a Numan root
- [Snapshots and Rollback](Snapshots-and-Rollback) — undo a bad activate/update/remove
- [Update, Remove, and GC](Update-Remove-and-GC) — lifecycle commands
- [Shell Completions](Shell-Completions) — bash, zsh, fish, PowerShell
- [Registry Management](Registry-Management) — sync, trust, custom registries

## nupm migration

- [nupm Interoperability](nupm-Interoperability) — coexistence model
- [nupm Inspect and Import](nupm-Inspect-and-Import) — one-way import
- [nupm Drift Detection](nupm-Drift-Detection) — compare imported payloads to nupm sources

## Internals

- [Lockfile Schema](Lockfile-Schema)
- [Crash Recovery Journals](Crash-Recovery-Journals)
- [Immutable Payloads](Immutable-Payloads)
- [Nu Paths Cache](Nu-Paths-Cache)
- [Nushell Interop](Nushell-Interop)
- [Filesystem Safety](Filesystem-Safety)
- [Cryptographic Trust](Cryptographic-Trust)
- [Version Resolution](Version-Resolution)

## Packaging and contributing

- [Release Process](Release-Process)
- [Homebrew](Homebrew)
- [Winget](Winget)
- [Contributing](Contributing)
- [Testing](Testing)

## Related docs in the repo

Canonical specs that live in the main repository (not duplicated here in full):

- [docs/numan-doctor.md](https://github.com/tonythethompson/numan/blob/master/docs/numan-doctor.md)
- [docs/snapshots-and-rollback.md](https://github.com/tonythethompson/numan/blob/master/docs/snapshots-and-rollback.md)
- [docs/nupm-compatibility.md](https://github.com/tonythethompson/numan/blob/master/docs/nupm-compatibility.md)
- [docs/PACKAGING.md](https://github.com/tonythethompson/numan/blob/master/docs/PACKAGING.md)
- [docs/RELEASING.md](https://github.com/tonythethompson/numan/blob/master/docs/RELEASING.md)
- [CONTRIBUTING.md](https://github.com/tonythethompson/numan/blob/master/CONTRIBUTING.md)
