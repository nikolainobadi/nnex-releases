# Root commands

These commands set up a project's config, switch completion sounds, and build a CLI or macOS app from source for use on this Mac. A "local release" is a build stored in `~/.nnex/localReleases/<name>/`, made by `local-release` or `install`.

Contents: init · sound · debug · local-release · install · uninstall

`debug` and `local-release` add aliases to files that `~/.zshrc` must source. Both stop first, changing nothing, when it doesn't. The stop message prints the line to add (`[ -f ~/.nnex/<debug|prod>-aliases.zsh ] && source ~/.nnex/<debug|prod>-aliases.zsh`). Tell the user to add it rather than editing `~/.zshrc` yourself.

`local-release` and `install` keep a CLI's compiled dependencies in the project's `.nnex/cache` and reuse them in the next release build. The CLI's own code, and every package it uses from a local path, is always rebuilt. The folder ignores itself in git and is safe to delete. **Build cache** in `references/ship.md` says what else causes a full build.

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
| Who installs the tools and macOS apps: anyone (public releases and your own tap), or only people you give access (this repository's releases and a private Homebrew tap). Asked with a tool or macOS app. Switching to a private tap removes `distribution.github` and asks first | none |
| The private tap: the one the project already uses, the default one (`privateTap` in `~/.nnex/nnex.json`), or another, typed as `<owner>/homebrew-<name>`. With neither of the first two, it's typed. It must exist and be private. Tools then ship with `nnex ship private tool`, and macOS apps with `nnex ship private cask` (see `references/ship.md`) | none |
| How to build and test each target: keep the current commands, let the AI find them, enter them, or decide later | none |
| Which skill folders a tool or library ships, and each skill's marketplace (asked only when `privateSkillMarketplace` is set). Current skills start checked | none |
| The Homebrew formula or cask description | none |
| The Xcode scheme for a macOS or iOS app | none |
| The release branch for this project | none |
| Which targets `nnex install --all` installs (two or more tools and macOS apps, or at least one and a saved list). Saved targets start checked, and checking none removes the list | none |
| How notarytool signs in (macOS app, when no working notary profile exists) | none |
| The private tap's notary profile: its name, and how to sign in when it isn't on this Mac. When your own profile works, you can choose to have each person use theirs (macOS app on a private tap, when the saved one doesn't work) | none |
| The App Store Connect API key and issuer ID (iOS app) | none |
| The tap (create one or use an existing one), its local folder, the release repos folder, and the license for new repos (tool or macOS app, when missing). A private tap needs only the release repos folder | none |
| Whether to make the chosen private tap the default, so `init` offers it in other projects (when a private tap was asked for in this run and `privateTap` isn't set). Answering no saves nothing, and it's asked again next time | none |

A question is skipped when its answer is already known.

**Writes:**
- `~/.nnex/nnex.json`, first: the release branch, AI command, tap, default private tap, release repos folder, license, notary profile name, and App Store Connect key IDs, as answered.
- `.nnex/nnex.json`, with the chosen `nnex install --all` targets under `installTargets`, and a private tap under `privateShipping`. Its `ai`, `releaseOpens`, `localUpdates` and `skillHosts` keys are kept as they were.
- `.gitignore`: `.nnex/pending/` is added when it isn't ignored yet.

**Prints:** `Created`, `Updated` or `Kept .nnex/nnex.json`, with the targets and settings saved.

Stops when:
- `gh` or Homebrew isn't installed, the folder isn't a git repository or isn't its root, there's no `origin` remote, or `gh repo view` can't find the project.
- No `Package.swift` or `.xcodeproj` is at the root, no release targets are found, or `.nnex/nnex.json` has duplicate target names.
- An app has no `.xcodeproj` or no schemes, or no App Store Connect key is in `~/.appstoreconnect/private_keys` (iOS).
- A target or tap value entered isn't in the form `<owner>/<name>` or `<owner>/homebrew-<name>`.
- The private tap doesn't exist, isn't visible to the account, or is public, or a private notary profile said to be on this Mac doesn't work. Nothing is saved.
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
nnex local-release [--executable <product>] [--clean]
```

Builds and tests a CLI, installs its optimized release binary for this Mac's architecture in `~/.nnex/localReleases/<name>/`, and writes a `prod-<name>` alias for it. It needs a git repository with a clean working tree, because the release records the commit it was built from. It makes no git changes and no network calls of its own, but Swift may download packages during a full build.

| Flag | Meaning |
| --- | --- |
| `--executable <product>` | The executable product to release. |
| `--clean` | Rebuild the CLI's dependencies instead of reusing them from `.nnex/cache`. |

| Question | Pass |
| --- | --- |
| Which executable (more than one in the folder) | `--executable` |

**Writes:**
- The build and test commands run first. They come from the target's `buildAndTestCommands` in `.nnex/nnex.json`. With none recorded, it runs `swift build` and `swift test` and doesn't save them.
- `~/.nnex/localReleases/<name>/`: `bin/<name>`, `docs/README.md` and `metadata/local-release.json`. These replace an earlier local release. The binary is built with the target's `distribution.formula.build.extraArgs`.
- `.nnex/cache` in the project: the compiled dependencies, kept for the next release build.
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
nnex install [<target> ...] [--all] [--team <id>] [--clean]
```

Builds one or more CLIs or macOS apps from source and installs them on this Mac. It needs a git repository with a clean working tree, even for an app.

- **CLI:** builds and tests the CLI, stores the release binary in `~/.nnex/localReleases/<name>/` (as `local-release` does, without the alias), and links `<brew prefix>/bin/<name>` to it.
- **macOS app:** builds the app with `xcodebuild` in Release and copies it into `/Applications`.

| Flag | Meaning |
| --- | --- |
| `<target> ...` | The names of the executable products or macOS apps, installed in the order given. Picked automatically when there's only one. |
| `--all` | Installs the targets under `installTargets` in `.nnex/nnex.json`, in that order. `nnex init` sets the list. It can't be combined with `<target>`. |
| `--team <id>` | The ID of the team that signs the macOS app, instead of the project's own. It isn't saved, and it has no effect when no app is installed. |
| `--clean` | Rebuild the dependencies of every CLI in the run instead of reusing them from `.nnex/cache`. It has no effect on apps. |

| Question | Pass |
| --- | --- |
| Which targets (more than one candidate; several can be checked) | `<target> ...` or `--all` |
| Which team signs the app (several teams, and none settled by the rules below) | `--team <id>` |
| Homebrew owns `<name>`: uninstall its formula and link this build? | `--yes`. Without it, Homebrew's copy is kept. |
| `/Applications/<App>.app` exists: move it to the Trash and copy in the new build? | `--yes`. Without it, the existing app is kept and the new build is removed. |

**Writes:**
- The build and test commands of every target run first, before anything is installed. They come from `buildAndTestCommands` in `.nnex/nnex.json`. With none recorded, a CLI runs `swift build` and `swift test`, and an app runs only its build. Nothing is saved. These commands run before the app build and don't get the chosen signing team.
- CLI:
  - The stored release in `~/.nnex/localReleases/<name>/` is replaced, even when Homebrew's copy is then kept.
  - The compiled dependencies are kept in `.nnex/cache` in the project.
  - On approval, `brew uninstall <tap>/<formula>` runs.
  - The link in Homebrew's `bin` is created or replaced.
  - `metadata/install.json` records the link and the formula it replaced.
- App:
  - The build is staged in `~/.nnex/localReleases/.staging/<name>/`.
  - On approval, the old app is moved to the Trash.
  - The new app is copied into `/Applications`.
  - `~/.nnex/appInstalls/<App>.json` records the app's target and its path, so `uninstall` can find it.
  - A team picked at the prompt is saved as `developmentTeam` in `~/.nnex/nnex.json`, even when the existing app is kept. With no global config, it isn't saved.
- App scheme: the cask scheme recorded in `.nnex/nnex.json` is used. With none recorded, it uses the scheme named like the app, or else the only scheme. A recorded scheme that isn't in the project stops the run.
- App signing: the project is never edited. The first of these that applies is used:
  1. `--team <id>`.
  2. The project's own signing, when one of these is true:
     - Signing is off, or the project is set to "Sign to Run Locally".
     - Its team has a certificate on this Mac: Apple Development for automatic signing, any valid one for manual signing.
     - Its signing settings or this Mac's certificates can't be read.
  3. The saved `developmentTeam`, if its Apple Development certificate is still on this Mac.
  4. The only team with an Apple Development certificate.
  5. The team picked at the prompt.

  An app that needs a provisioning profile can still fail during the build.

**Prints**, for each target, in order, with a blank line between targets:
- CLI: `Installed <name>: <link> runs the build at <binary>.` or `Reinstalled ...`. When Homebrew was replaced, it adds `Run 'nnex uninstall <name>' to switch back.`
- App: `Installed <appPath>.` or `Replaced <appPath>. The old copy is in the Trash.` When nnex chose the team, it adds `The build was signed with <team> (<id>) instead of the project's own signing.`, and for a picked team, whether it was saved.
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
  - `--team` names a team with no Apple Development certificate on this Mac (the message lists the ones it has), or the certificates can't be read.
  - The project's own signing can't work and this Mac has no Apple Development certificate. Add an account in Xcode > Settings > Accounts.
- A build or test command of any target fails. Nothing is stored, linked or copied.
- With several targets, the first one that fails to install stops the run. The message starts with `Stopped at <name>:`, lists the targets installed, kept and not started, and gives the `nnex install ...` command that finishes the rest. Targets already installed stay installed.
- After the build:
  - CLI: `brew uninstall` fails (the stored release is already replaced), or the link or install record can't be written. If Homebrew's copy was already removed, the message gives the `brew install` command to restore it.
  - App:
    - No `.app` was produced.
    - A Homebrew cask owns the app (run `brew uninstall --cask <token>` first).
    - The app is running.
    - The copy into `/Applications` fails.
    - The install record can't be saved. The app is already installed; fix the cause and run `nnex install` again.
    - The staging folder can't be removed.
    - The picked team can't be saved. The app step is already finished.
<!-- /command:install -->

<!-- command:uninstall -->
## uninstall

```
nnex uninstall [<name or path>]
```

Removes one CLI or macOS app installed by `nnex install`. It runs from any folder.

- CLI: removes the link, and can reinstall the Homebrew formula that the link replaced. The stored build in `~/.nnex/localReleases/<name>/` is kept, so `prod-<name>` still works.
- App: moves it to the Trash without asking for confirmation. Its settings and data in `~/Library` are kept.

An app installed before nnex kept app records isn't listed. Run `nnex install` for it again, or move it to the Trash by hand.

| Flag | Meaning |
| --- | --- |
| `<name or path>` | The installed CLI or app to remove. A CLI matches by its name or link path. An app matches by its target name, its name in `/Applications` without `.app`, or its full path. Pass the full path when a CLI and an app share a name: `nnex uninstall /Applications/<App>.app`. |

| Question | Pass |
| --- | --- |
| Which one to remove (more than one on record, or a name that matches several) | `<name or path>` |
| Reinstall `<tap>/<formula>` from Homebrew? (only when install replaced one) | `--yes`. Without it, the formula stays uninstalled. |

**Writes:**
- CLI: removes the link in Homebrew's `bin` (a link already gone is fine), and deletes `metadata/install.json`. On approval, runs `brew update` and `brew install <tap>/<formula>`.
- App: moves `/Applications/<App>.app` to the Trash (an app already gone is fine), and deletes `~/.nnex/appInstalls/<App>.json`.

**Prints:**
- CLI: `Removed <link>. The build in ~/.nnex/localReleases/<name> was kept.`, or `<link> was already gone, so only the install record for <name> was removed.`
  - When install replaced a formula, then either `Reinstalled <formula> from Homebrew.` or `Left <formula> uninstalled. Run 'brew install <formula>' to get it back.`
  - Always a reminder to run `hash -r` or open a new tab.
- App: `Moved <appPath> to the Trash. Its settings and data in ~/Library were left alone.`, or `<appPath> was already gone, so only its install record was removed.`

Stops when:
- Nothing installed with `nnex install` is on record, or nothing on record matches `<name or path>`.
- CLI:
  - The link no longer points at nnex's build. Both the link and the record are left alone.
  - The link can't be removed (nothing changed), or the record can't be deleted (the link is already gone).
  - `brew install` fails after the link was removed. No copy of the tool is installed. Run the printed `brew install` command once the cause is fixed.
- App:
  - A Homebrew cask now owns it. Run `brew uninstall --cask <token>`, then `nnex uninstall` again to clear nnex's record.
  - Homebrew's casks can't be read, so the owner is unknown. The app is left alone. CLIs can still be removed.
  - The app is running.
  - It can't be moved to the Trash (nothing changed), or its record can't be deleted (the app is already gone). Run it again once the cause is fixed.
<!-- /command:uninstall -->
