# custody

> **Status: early alpha (0.1.x).** JSON configs work; Binary Plist support and the schema tooling are not implemented yet.

**Partial-ownership manager for config files shared between you and your apps.**

## The problem

Many apps write their own config files at runtime. A dotfile manager like chezmoi cannot fully manage these files without overwriting values the app sets itself. custody solves this: you declare which JSON paths are *yours*, the rest belongs to the app.

```
~/.config/custody/claude-desktop/
  target              # path to the real config file
  managed_global.json # your settings, all machines
  managed_memac.json  # your settings, this machine only
  ignored_paths       # app-owned paths — never touched
```

custody keeps your paths in sync across machines. App-written paths are left alone.

## Install

```sh
uv tool install custody
```

## Usage

```sh
custody sync              # sync all configured targets
custody sync claude-desktop  # sync one target
```

## How it works

For each configured target, custody runs three phases:

1. **Drift detection** — if a path you own has been changed (by you on another machine, or by the app accidentally), custody restores it and warns you.
2. **Unknown paths** — if the target contains paths that are neither owned nor ignored, custody asks what to do: adopt globally, adopt locally, ignore, or leave alone.
3. **Additive sync** — paths you own that are missing from the target are inserted. Existing values are never overwritten in this phase.

See [docs/concept.md](docs/concept.md) for a full explanation.

## Hooks

Hooks are Python plugins (pluggy). Put a `customize.py` in a config subdir
to run code around a sync; see `docs/examples/plugins/`.

## Format support

- **JSON** — supported
- **Binary Plist** — planned (for macOS apps such as Sidebar)

## Requirements

- Python 3.12+
- macOS (primary target; Linux/Windows support untested)
