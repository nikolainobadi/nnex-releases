# nnex

A Claude Code skill that teaches an agent how to run [nnex](https://github.com/nikolainobadi/nnex-releases). nnex ships Swift tools, libraries, skill plugins, and macOS and iOS apps as GitHub releases, Homebrew formulas and casks, marketplace pins, and App Store Connect uploads. It also installs local builds.

The skill covers each command's arguments and flags, which questions each flag answers when there is no terminal, what each command changes, and when it stops. It also covers the `.nnex/nnex.json` config files. It doesn't cover how nnex's own code is designed.

## Contents

- [Installation](#installation)
- [Invoking it](#invoking-it)
- [Files](#files)
- [Requirements](#requirements)
- [Maintenance](#maintenance)

## Installation

The skill ships as a plugin in the `nn-skills-marketplace` marketplace:

    claude plugin install nnex@nn-skills-marketplace

## Invoking it

The skill activates on its own for requests that run or ask about an nnex command. Examples:

- "Do a dry run of the next nnex release for this tool" → reads `references/ship.md` and runs `nnex ship tool patch --dry-run`.
- "Install my local build of nngit over the Homebrew one" → reads `references/commands.md` and runs `nnex install nngit --yes`.
- "Turn on Codex shipping for this project's skills" → reads `references/config.md` and sets `skillHosts.codex` in `.nnex/nnex.json`.

## Files

| File | Role |
| --- | --- |
| `skills/nnex/SKILL.md` | Install check, where to run, the shared flags and the no-terminal behavior, the release flow every `ship` command shares, and links to the references |
| `skills/nnex/references/commands.md` | `init`, `sound`, `debug`, `local-release`, `install`, `uninstall` |
| `skills/nnex/references/ship.md` | `ship package`, `ship tool`, `ship cask`, `ship app`, `ship skill`, and skill publishing |
| `skills/nnex/references/config.md` | The project and global `nnex.json` formats |
| `skills/nnex/manifest.json` | Baseline for incremental updates (data; do not edit by hand) |

## Requirements

- **nnex:** `brew install nikolainobadi/nn/nnex`. If nnex is missing, the skill tells the agent to stop.

## Maintenance

The source lives at `nnex/Skills/nnex/` in the ProdBoss repository. Each command's behavior comes from two places: its flow file in `nnex/Flows/`, and its feature folder in `nnex/Sources/nnex/Features/`.

A change to a command's flags, to the config format, or to a command's output updates this skill in the same change. To make the update, ask nn-skill-gen to update the CLI reference skill from the `nnex` folder. It re-reads only the commands whose sources changed and rewrites only their `<!-- command:… -->` sections.

The plugin has no `version` field yet.
