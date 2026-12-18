# Root commands

These commands set up a project's config, switch completion sounds, and build a CLI or macOS app from source for use on this Mac. A "local release" is a build stored in `~/.nnex/localReleases/<name>/`, made by `local-release` or `install`.

Contents: init · sound · debug · local-release · install · uninstall

`debug` and `local-release` add aliases to files that `~/.zshrc` must source. Both stop first, changing nothing, when it doesn't. The stop message prints the line to add (`[ -f ~/.nnex/<debug|prod>-aliases.zsh ] && source ~/.nnex/<debug|prod>-aliases.zsh`). Tell the user to add it rather than editing `~/.zshrc` yourself.

<!-- command:init -->
## init

```
nnex init
```

Creates `.nnex/nnex.json` for the repository, or edits the existing one. It also creates `~/.nnex/nnex.json` and fills in the global settings the selected targets need. Depending on the answers, it may:

- create a public Homebrew tap with `gh repo create`
- store notarytool credentials in the keychain
- run the AI command to suggest build commands and descriptions

Run it at the git repository root. The repository needs a GitHub `origin`, and `Package.swift`, an `.xcodeproj`, or `.claude-plugin/plugin.json` at the root. Homebrew and an authenticated `gh` must be installed.

None of its questions has a flag, so it must run in a terminal. Without one, it fails with one of these messages:

- `Cancelled.`
- `An answer was required, but nothing was entered.`

In each case nothing is saved. Ask the user to run `nnex init` themselves.

| Question | Pass |
| --- | --- |
| Default release branch, and the AI command (only when `~/.nnex/nnex.json` doesn't exist) | none: answer in a terminal |
| Which parts of the existing `.nnex/nnex.json` to edit: release targets, build and test, skills, Homebrew and App Store, release branch, install list. Only checked parts are asked about, and checking nothing keeps the file. "Homebrew and App Store" covers a missing tap, notary profile or App Store Connect key, and starts checked when a target needs one | none |
| Which targets to release. Configured targets start checked, and unchecking one removes it and its settings | none |
| Who installs the tools and macOS apps: anyone (public releases and your own tap), or only the company (this repository's releases and a private tap). Asked with a tool or macOS app. Switching to the company removes `distribution.github` and asks first | none |
| The company tap, as `<owner>/homebrew-<name>`. It must exist and be private. Tools then ship with `nnex ship private tool`, and macOS apps with `nnex ship private cask` (see `references/ship.md`) | none |
| How to build and test each target: keep the current commands, let the AI find them, enter them, or decide later | none |
| Which skill folders a tool or library ships, and each skill's marketplace (asked only when `privateSkillMarketplace` is set). Current skills start checked | none |
| The Homebrew formula or cask description | none |
| The Xcode scheme for a macOS or iOS app | none |
| The release branch for this project | none |
| Which targets `nnex install --all` installs (two or more tools and macOS apps, or at least one and a saved list). Saved targets start checked, and checking none removes the list | none |
| How notarytool signs in (macOS app, when no working notary profile exists) | none |
| The company's notary profile: its name, and how to sign in when it isn't on this Mac (macOS app on a company tap, when the saved one doesn't work) | none |
| The App Store Connect API key and issuer ID (iOS app) | none |
| The tap (create one or use an existing one), its local folder, the release repos folder, and the license for new repos (tool or macOS app, when missing). A company tap needs only the release repos folder | none |

A question is skipped when its answer is already known.

**Writes:**
- `~/.nnex/nnex.json`, first: the release branch, AI command, tap, release repos folder, license, notary profile name, and App Store Connect key IDs, as answered.
- `.nnex/nnex.json`, with the chosen `nnex install --all` targets under `installTargets`, and a company tap under `privateShipping`. Its `ai`, `releaseOpens`, `localUpdates` and `skillHosts` keys are kept as they were.
- `.gitignore`: `.nnex/pending/` is added when it isn't ignored yet.

**Prints:** `Created`, `Updated` or `Kept .nnex/nnex.json`, with the targets and settings saved.

Stops when:
- `gh` or Homebrew isn't installed, the folder isn't a git repository or isn't its root, there's no `origin` remote, or `gh repo view` can't find the project.
- No `Package.swift` or `.xcodeproj` is at the root, no release targets are found, or `.nnex/nnex.json` has duplicate target names.
- An app has no `.xcodeproj` or no schemes, or no App Store Connect key is in `~/.appstoreconnect/private_keys` (iOS).
- A target or tap value entered isn't in the form `<owner>/<name>` or `<owner>/homebrew-<name>`.
- The company tap doesn't exist, isn't visible to the account, or is public, or a company notary profile said to be on this Mac doesn't work. Nothing is saved.
- A step fails after something was saved. The message lists what was saved ("What was saved is kept"). Run `nnex init` again to finish.
- Apple's notary service rejects a new profile. The keychain profile exists, but it isn't saved to `~/.nnex/nnex.json`.
<!-- /command:init -->

<!-- command:sound -->
## sound

```
nnex sound [on|off]
```

Turns the completion sound played by `ship` commands on or off. With no argument, it switches the current setting. With no saved setting, sounds count as on, so it turns them off. It runs from any folder.

**Writes:**
- `completionSound.enabled` in `~/.nnex/nnex.json`, and nothing else.

**Prints:** `Completion sounds are on.` or `Completion sounds are off.`

Stops when:
- `~/.nnex/nnex.json` doesn't exist (run `nnex init`).
<!-- /command:sound -->

<!-- command:debug -->
## debug

```
nnex debug [<name>] [--executable <product>]
```

Writes two zsh aliases that build and run a CLI's debug binary from source. It needs no git repository and no `.nnex/nnex.json`, and it never runs a build itself.

| Flag | Meaning |
| --- | --- |
| `<name>` | The alias stem, as in `<name>-debug`. Default: the executable's name. Letters, digits, `.`, `_` and `-` only. |
| `--executable <product>` | The executable product to alias. Must match a product found in the folder. |

| Question | Pass |
| --- | --- |
| Which executable (more than one in the folder) | `--executable` |

**Writes:**
- `~/.nnex/debug-aliases.zsh`, only when its content changes. It adds or rewrites:
  - `build-<name>-debug`, which runs `swift build --package-path <package>`
  - `<name>-debug`, which builds and then runs `<package>/.build/debug/<executable>`

**Prints:** `Added` or `Updated build-<name>-debug and <name>-debug ...`, or `<name>-debug ... is already up to date.` The user then runs `source ~/.zshrc`.

Stops when:
- `~/.zshrc` doesn't exist or doesn't source `~/.nnex/debug-aliases.zsh`. This is checked first.
- No Swift package with an executable product is in the folder or one level below it.
- `--executable` names no product found.
- The alias name has other characters.
<!-- /command:debug -->

<!-- command:local-release -->
## local-release

```
nnex local-release [--executable <product>]
```

Builds and tests a CLI, installs its optimized release binary for this Mac's architecture in `~/.nnex/localReleases/<name>/`, and writes a `prod-<name>` alias for it. It needs a git repository with a clean working tree, because the release records the commit it was built from. It makes no network calls or git changes.

| Flag | Meaning |
| --- | --- |
| `--executable <product>` | The executable product to release. |

| Question | Pass |
| --- | --- |
| Which executable (more than one in the folder) | `--executable` |

**Writes:**
- The build and test commands run first. They come from the target's `buildAndTestCommands` in `.nnex/nnex.json`. With none recorded, it runs `swift build` and `swift test` and doesn't save them.
- `~/.nnex/localReleases/<name>/`: `bin/<name>`, `docs/README.md` and `metadata/local-release.json`. These replace an earlier local release. The binary is built with the target's `distribution.formula.build.extraArgs`.
- `~/.nnex/prod-aliases.zsh`: `alias prod-<name>=...`, written only when it changes.

**Prints:** `Installed` or `Replaced the local release of <name> ...`, then `Added prod-<name> ...` or `prod-<name> is already in ...`. A preceding line notes when `swift build`/`swift test` ran because no commands are recorded.

Stops when:
- `~/.zshrc` doesn't source `~/.nnex/prod-aliases.zsh`, no executable product is found, the folder isn't a git repository, or it has uncommitted changes.
- `uname -m` gives neither arm64 nor x86_64, or `--executable` names no product found.
- A build or test command fails, or the release build produces no archive. The current local release is left as it was.
- The staging folder `~/.nnex/localReleases/.staging/<name>/` can't be removed, or the alias can't be written. The binary is already installed. Fix the cause and run again.
<!-- /command:local-release -->

<!-- command:install -->
## install

```
nnex install [<target> ...] [--all]
```

Builds one or more CLIs or macOS apps from source and installs them on this Mac. It needs a git repository with a clean working tree, even for an app.

- **CLI:** builds and tests the CLI, stores the release binary in `~/.nnex/localReleases/<name>/` (as `local-release` does, without the alias), and links `<brew prefix>/bin/<name>` to it.
- **macOS app:** builds the app with `xcodebuild` in Release and copies it into `/Applications`.

| Flag | Meaning |
| --- | --- |
| `<target> ...` | The names of the executable products or macOS apps, installed in the order given. Picked automatically when there's only one. |
| `--all` | Installs the targets under `installTargets` in `.nnex/nnex.json`, in that order. `nnex init` sets the list. It can't be combined with `<target>`. |

| Question | Pass |
| --- | --- |
| Which targets (more than one candidate; several can be checked) | `<target> ...` or `--all` |
| Homebrew owns `<name>`: uninstall its formula and link this build? | `--yes`. Without it, Homebrew's copy is kept. |
| `/Applications/<App>.app` exists: move it to the Trash and copy in the new build? | `--yes`. Without it, the existing app is kept and the new build is removed. |

**Writes:**
- The build and test commands of every target run first, before anything is installed. They come from `buildAndTestCommands` in `.nnex/nnex.json`. With none recorded, a CLI runs `swift build` and `swift test`, and an app runs only its build. Nothing is saved.
- CLI:
  - The stored release in `~/.nnex/localReleases/<name>/` is replaced, even when Homebrew's copy is then kept.
  - On approval, `brew uninstall <tap>/<formula>` runs.
  - The link in Homebrew's `bin` is created or replaced.
  - `metadata/install.json` records the link and the formula it replaced.
- App:
  - The build is staged in `~/.nnex/localReleases/.staging/<name>/`.
  - On approval, the old app is moved to the Trash.
  - The new app is copied into `/Applications`.
  - No install record is kept, so `uninstall` doesn't handle apps.
- App scheme: the cask scheme recorded in `.nnex/nnex.json` is used. With none recorded, it uses the scheme named like the app, or else the only scheme. A recorded scheme that isn't in the project stops the run.

**Prints**, for each target, in order, with a blank line between targets:
- CLI: `Installed <name>: <link> runs the build at <binary>.` or `Reinstalled ...`. When Homebrew was replaced, it adds `Run 'nnex uninstall <name>' to switch back.`
- App: `Installed <appPath>.` or `Replaced <appPath>. The old copy is in the Trash.`
- Kept outcomes, both exit 0: `Kept Homebrew's <formula> ...` or `Kept the existing <appPath>, and removed the new build.`

Stops when:
- No executable product or macOS app is found, the folder isn't a git repository or has uncommitted changes, `uname -m` is unrecognized, or a `<target>` names nothing found (every unknown name is listed).
- `--all` is passed and no list is saved, even with a single target, or a saved name isn't an installable target here. Run `nnex init`, or fix `installTargets`.
- CLI:
  - Homebrew isn't installed (use `nnex local-release` instead).
  - The `bin` entry belongs to neither nnex nor Homebrew.
- App:
  - No schemes can be read.
  - The scheme can't be chosen (record `distribution.cask.scheme`).
- A build or test command of any target fails. Nothing is stored, linked or copied.
- With several targets, the first one that fails to install stops the run. The message starts with `Stopped at <name>:`, lists the targets installed, kept and not started, and gives the `nnex install ...` command that finishes the rest. Targets already installed stay installed.
- After the build:
  - CLI: `brew uninstall` fails (the stored release is already replaced), or the link or install record can't be written. If Homebrew's copy was already removed, the message gives the `brew install` command to restore it.
  - App:
    - No `.app` was produced.
    - A Homebrew cask owns the app (run `brew uninstall --cask <token>` first).
    - The app is running.
    - The copy into `/Applications` fails.
    - The staging folder can't be removed.
<!-- /command:install -->

<!-- command:uninstall -->
## uninstall

```
nnex uninstall [<name>]
```

Removes a CLI link made by `nnex install`, and can reinstall the Homebrew formula that the link replaced. The stored build in `~/.nnex/localReleases/<name>/` is kept, so `prod-<name>` still works. It runs from any folder.

| Flag | Meaning |
| --- | --- |
| `<name>` | The installed tool to remove. |

| Question | Pass |
| --- | --- |
| Which installed tool (more than one) | `<name>` |
| Reinstall `<tap>/<formula>` from Homebrew? (only when install replaced one) | `--yes`. Without it, the formula stays uninstalled. |

**Writes:**
- Removes the link in Homebrew's `bin` (a link already gone is fine), and deletes `metadata/install.json`.
- On approval, runs `brew update` and `brew install <tap>/<formula>`.

**Prints:**
- `Removed <link>. The build in ~/.nnex/localReleases/<name> was kept.`
- Then either `Reinstalled <formula> from Homebrew.` or `Left <formula> uninstalled. Run 'brew install <formula>' to get it back.`
- Always a reminder to run `hash -r` or open a new tab.

Stops when:
- Nothing was installed with `nnex install`, or `<name>` wasn't.
- The link no longer points at nnex's build. Both the link and the record are left alone.
- The link can't be removed (nothing changed), or the record can't be deleted (the link is already gone).
- `brew install` fails after the link was removed. No copy of the tool is installed. Run the printed `brew install` command once the cause is fixed.
<!-- /command:uninstall -->
