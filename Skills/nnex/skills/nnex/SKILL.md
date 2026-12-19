---
name: nnex
description: Reference for running the nnex CLI, which ships Swift tools, libraries, skill plugins, and macOS and iOS apps as GitHub releases, and installs local builds. Use when running, choosing, or troubleshooting an nnex command, or editing its .nnex/nnex.json config.
---

# nnex

This skill covers how to run `nnex`, which releases the targets in a project's `.nnex/nnex.json` as tagged GitHub releases, Homebrew formulas and casks, marketplace skill pins, and App Store Connect uploads. It also installs local builds. For each command, it covers what the command accepts, what it changes, and when it stops. It doesn't cover how nnex's own Swift code is designed or written.

## Before running anything

- **Install:** `brew install nikolainobadi/nn/nnex`. If `nnex` isn't on the path, stop and tell the user to install it. Don't install it yourself.
- **Version:** `nnex --version`. `nnex <command> --help` is the final word on a command's flags.
- **Where to run:**
  - `init` and every `ship` command: the root of the project's git repository, where `.nnex/nnex.json` lives.
  - `debug`, `local-release` and `install`: a Swift package folder, or the folder holding an `.xcodeproj` with package subfolders.
  - `sound` and `uninstall`: any folder.

## Flags every command shares

| Flag | Effect |
| --- | --- |
| `--non-interactive` | Never prompt. A non-empty `NO_PROMPT` value (even `0`) does the same, and so does a stdin that isn't a terminal. |
| `--yes` | Approve yes/no confirmations. It doesn't answer selections or text questions. |

An agent's shell is not a terminal, so every command you run behaves as if `--non-interactive` were passed:

- A selection or text question with no answer stops the run. The message names the flag or argument to pass, for example `No selection made for "Which executable?". Pass --executable.` A question without a flag stops with `Cancelled.` or `An answer was required, but nothing was entered.`
- A yes/no confirmation is declined unless `--yes` is passed.
- Finder review windows, browser pages, and completion sounds are skipped.

Pass every value a command would ask for. `nnex init` has no flags for its questions. Ask the user to run it in their own terminal, for example by typing `! nnex init`.

A `ship` command run with `--yes` publishes: it commits, tags, pushes, and creates releases. Pass `--yes` to a live `ship` only when the user asked for the release. Otherwise run it with `--dry-run` first and show the plan.

## Shipping a release

Every `ship` command (`package`, `tool`, `cask`, `app`, `skill`) runs the same release flow. Its reference file covers what differs.

**Before anything changes**
- The command reads `.nnex/nnex.json` and `~/.nnex/nnex.json`. It fetches tags from `origin` and checks that `gh` is authenticated. Both happen even with `--dry-run`.
- It stops when either config is missing (run `nnex init`), or when the folder isn't a git repository.

**Version**
- Pass it as the first argument: an exact version (`1.4.0` or `v1.4.0`) or a bump (`major`, `minor`, `patch`). `--ai-version` lets the AI choose it instead.
- The version must be higher than the latest release.
- Tags are the plain version, with no `v` prefix.
- `--ai-version` needs an earlier release, and the `releaseVersionCommand` program (default `claude -p`) must be installed.

**Blockers**
- These block a live release:
  - uncommitted changes
  - not on the release branch
  - no remote, or the remote can't be reached
  - behind the upstream branch
  - `gh` not ready
- Without a terminal, a blocked live run stops and names `--dry-run or --prepare-only`.

**Run modes**
- `--dry-run` runs the build and test commands, then prints the plan (a `Would:` list and any `Blocked:` line) and changes nothing else.
- `--prepare-only` builds, tests, writes docs, and stages everything in `.nnex/pending`, then stops.

**Build and test**
- The commands come from the target's `buildAndTestCommands`.
- With none configured, the run asks how to build and test. Without a terminal it stops unless `--skip-build-and-test` is passed.
- A failing command stops the run before anything is staged.

**Docs and release notes**
- AI skills from the config update docs and write release notes into `.nnex/pending`. `--skip-docs` skips them.
- `--notes-file <path>` supplies the notes and skips only the release-notes skill. A relative path resolves from the project root.
- With no notes from either source, a template is staged in `.nnex/pending/release-notes.md`. A release whose notes are still empty at confirmation stops, with everything staged.
- When AI skills are configured but `aiConfig.command` isn't set, or its program isn't installed, the run stops. Pass `--skip-docs` in that case.

**Review and confirmation**
- The run opens `.nnex/pending` in Finder (skipped by `--skip-review` and without a terminal). It prints a release summary, then asks `Release <target> <version> to origin/<branch>? (y/n)`.
- Declining, including no answer without `--yes`, keeps the release staged and exits 0. The output says `<version> is staged in .nnex/pending. Run 'nnex ship <command>' to release it.`

**Pending releases**
- A staged release is continued by running the same command again without a version. Passing a version or `--ai-version` while one is pending stops the run.
- The run also stops when `.nnex/pending` isn't git-ignored, belongs to another target, was overtaken by a newer release, or holds staged docs whose originals are gone.

**Publishing and resume**
- After confirmation, the staged docs and any new build and test commands are written into the project, and publishing starts.
- A failure mid-publish prints `Publishing <target> <version> stopped after <step>...`. Fix the cause and run the same command again. It resumes at that step with no version question or confirmation.
- `--prepare-only` is refused while a publish is unfinished.

**After publishing**
- `releaseOpens` decides which pages open. `completionSound` decides whether a sound plays, on success or failure (see `nnex sound`).
- `localUpdates` decides whether this Mac's copy is updated: the Homebrew formula, the cask, or the installed Claude Code and Codex skill copies.

## After a command runs

- **Aliases:** after `debug` or `local-release`, the user runs `source ~/.zshrc` or opens a new terminal.
- **Uninstall:** after `uninstall` removes a CLI, open shells need `hash -r` or a new tab.
- **Skills:** after a release refreshes installed skills, open Claude Code sessions need `/reload-plugins` or a restart, and Codex needs a new session.
- **Update prompt:** after a command succeeds, a Homebrew-installed nnex may print `Version <latest> of nnex is available (you have <installed>).` and ask `Update now?`. Approving runs `brew update && brew upgrade nikolainobadi/nn/nnex`. With `--yes` it prints that command instead of asking or updating. It appears only for a new minor or major version, not for a patch release alone. It never appears with `--non-interactive`, without a terminal, or in a local build.
- **Staged releases:** a staged release (declined, `--prepare-only`, or empty notes) is finished by running the same `ship` command again.
- **Exit codes:** a stop prints `Error: <message>` and exits non-zero. These outcomes exit 0, so read the output rather than relying on the exit code:
  - a declined confirmation, with the release staged
  - an `install` that kept Homebrew's copy or the existing app
  - an alias that was already up to date

## Commands

Read the reference for a command group completely before running any command in it. If a reference can't be read, say so and fall back on `nnex <command> --help`.

| Group | Commands | Reference |
| --- | --- | --- |
| Root commands: project setup, sounds, and local builds | `init`, `sound`, `debug`, `local-release`, `install`, `uninstall` | [references/commands.md](references/commands.md) |
| `ship`: release a target from the project config | `ship package`, `ship tool`, `ship private tool`, `ship private cask`, `ship cask`, `ship app`, `ship skill` | [references/ship.md](references/ship.md) |
| The project config `.nnex/nnex.json` and the global config `~/.nnex/nnex.json`, which every command except `debug` and `uninstall` reads | | [references/config.md](references/config.md) |

Read [references/config.md](references/config.md) completely before writing or changing either config file, even when a command's reference is already loaded.

Paths in this skill resolve from the directory containing this file.
