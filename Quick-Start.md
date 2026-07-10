# Quick Start

Copy-paste path from install through first activation. Requires a [Nushell](https://www.nushell.sh/) binary on `PATH` for `init`, `activate`, and related commands.

```bash
# Install (pick one)
cargo install numan-cli
# or: download a release archive from GitHub Releases and add numan to PATH
# or: brew tap tonythethompson/numan && brew install numan

numan init
numan registry sync
numan search hooks
numan install owner/package-name
numan activate
numan doctor
```

Install is **inert**. Nothing is registered with Nu until you run `numan activate`.

After Nu upgrades, refresh cached paths and activation identity:

```bash
numan init --refresh
```

Optional: install shell completions. See [Shell Completions](Shell-Completions).

## Step by step

### 1. Initialize

Probe your local Nu installation and create Numan state under the default root (or `--root`):

```bash
numan init
```

`numan init` configures the official registry automatically and prints a numbered checklist when setup is incomplete.

### 2. Sync the registry

```bash
numan registry sync
```

Updates local index caches and verifies Ed25519 signatures.

### 3. Search and install

```bash
numan search hooks
numan info owner/package-name
numan install owner/package-name
numan list
```

The install transaction: resolve → download → verify (SHA256) → extract → lockfile write. No Nu interaction.

### 4. Activate with Nu

```bash
numan activate                    # activate all inactive packages
numan activate owner/package-name # activate specific packages
numan activate --list             # show activation status
numan activate --check            # verify activation integrity (read-only)
```

For modules:

```bash
numan deactivate owner/module-name
```

Activation is scoped to a Nu identity (executable hash, version, and registry paths). If those drift after a Nu upgrade, run `numan init --refresh` then re-activate.

### 5. Maintain installs

```bash
numan update --check              # see available upgrades
numan update                      # apply upgrades
numan remove owner/package-name
numan gc --dry-run                # preview orphaned payload dirs
numan gc                          # delete unreferenced payloads
```

Numan snapshots activation state before `update`, `remove`, `activate`, and `deactivate`:

```bash
numan snapshot list
numan snapshot inspect <id>
numan snapshot rollback <id>
```

See [Snapshots and Rollback](Snapshots-and-Rollback).

### 6. Verify health

```bash
numan doctor                      # report-only diagnosis
numan doctor --fix --yes          # apply safe automated repairs
```

See [Doctor](Doctor) and the full [CLI Reference](CLI-Reference).
