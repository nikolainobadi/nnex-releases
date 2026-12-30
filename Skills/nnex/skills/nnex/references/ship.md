# ship commands

These commands release one target from `.nnex/nnex.json`. Each target has a `targetType`, and each command ships one type:

| Command | Target type |
| --- | --- |
| `package` | `library` |
| `tool` | `tool` |
| `private tool` | `tool`, when the project ships through a private tap |
| `private cask` | `macOSApp`, when the project ships through a private tap |
| `cask` | `macOSApp` |
| `app` | `iOSApp` |
| `skill` | `skillPlugin` |

Every command here runs the shared release flow in `SKILL.md` under **Shipping a release**: version, blockers, build and test, docs and notes, review, confirmation, pending releases and resume. Its run flags are `[<version>] [--ai-version] [--dry-run] [--prepare-only] [--skip-build-and-test] [--skip-review] [--skip-docs] [--notes-file <path>]`, shortened to `[release flags]` below. Their meaning isn't repeated here.

Contents: package · tool · private tool · private cask · cask · app · skill · Build cache · Skill publishing

Run every command at the project's repository root. None of the flags has a short form.

<!-- command:ship package -->
## package

```
nnex ship package [release flags] [--target <name>] [--skill <folder>]... [--no-skill]
```

Releases a library as a tagged GitHub release in its own repository. When the library ships skills, it also pins them in a marketplace (see **Skill publishing** below). The library must be at the root of its own repository.

| Flag | Meaning |
| --- | --- |
| `--target <name>` | The library target, by name. |
| `--skill <folder>` | A skill folder to ship, relative to the project. Repeat it for several. It only answers a target with no `skills` configured. Otherwise it must match them. |
| `--no-skill` | Ship without a skill. Same rule as `--skill`. |

| Question | Pass |
| --- | --- |
| Which library (more than one) | `--target` |
| Which skills, when the target has none configured but skill folders exist | `--skill` or `--no-skill` |
| New skill folders to include, and whether to keep offering the rest | no flag. Without a terminal, none are included and they are still offered next time. |

**Marketplace:** a public repository's skills go to `skillMarketplace`, and a private repository's go to `privateSkillMarketplace`. A `skills` entry can't set `"marketplace": "private"`. Use the plain path instead.

**Writes:**
- On publish, newly chosen skills are saved as the target's `skills`, and folders the user stopped offering go to `ignoredSkillFolders`.
- The version is written into each skill's `.claude-plugin/plugin.json`, and its `.codex-plugin/plugin.json` when it ships to Codex.
- The release commit `Release <version>`, the tag `<version>`, and a push of both to `origin`.
- The GitHub release.
- The marketplace commit, when the release has skills.

**Prints:**
- `Released <target> <version>.` with `Tag:` and `Release:` lines.
- `Skill:` and `Codex:` lines for each marketplace change.
- `Claude:` and `Codex:` lines for installed-copy refreshes.

`--skill` and `--no-skill` can't be passed together.

Stops when:
- The folder isn't the repository root, there's no library target, or `--target` names none.
- `--skill` or `--no-skill` differs from the configured `skills`, or a skill entry sets `"marketplace": "private"`.
- A skill can't be published (see **Skill publishing**).
<!-- /command:ship package -->

<!-- command:ship tool -->
## tool

```
nnex ship tool [release flags] [--target <name>] [--clean] [--formula-desc <text>] [--public-repo <owner>/<name>] [--create-public-repo] [--skill <folder>]... [--no-skill]
```

Releases a CLI target. It builds release binaries, publishes them to the tool's public release repository, and updates its formula in the Homebrew tap. It can also ship skills: public ones are copied into the public repository and pinned in `skillMarketplace`, and private ones are pinned in `privateSkillMarketplace` at a `<tool>-<version>` tag of the project's own repository. With `localUpdates.tools` on (the default), it then installs the release on this Mac with `brew update` and `brew install <tap>/<tool>`.

| Flag | Meaning |
| --- | --- |
| `--target <name>` | The tool target, by name. |
| `--clean` | Rebuild the tool's dependencies instead of reusing them from `.nnex/cache` (see **Build cache**). |
| `--public-repo <owner>/<name>` | Only answers a missing `distribution.github.repo`. Otherwise it must match it. |
| `--formula-desc <text>` | Only answers a missing `distribution.formula.desc`. Otherwise it must match it. |
| `--skill <folder>`, `--no-skill` | Only answer a missing `skills` on a target with no `distribution`. Otherwise they must match the configured `skills`. Skills passed here are public. |
| `--create-public-repo` | Create the public repository on GitHub when it doesn't exist, instead of asking. |

| Question | Pass |
| --- | --- |
| Which tool (more than one) | `--target` |
| Create the missing public repository? | `--create-public-repo` |
| New skill folders to include, and whether to keep offering the rest. Asked even when the target has no `skills` yet. | no flag. Without a terminal, none are included and they are still offered next time. To add one without a terminal, list it in the target's `skills`. |

**Writes:**
- The `version: "x.y.z"` line in the root command's source is rewritten.
- The skill manifests are stamped with the version.
- The binaries are built for `distribution.formula.build.architectures` (default arm64 only). Homebrew refuses to install an arm64-only release on an Intel Mac. Set `"universal"` to ship x86_64 too.
- Compiled dependencies are kept in the project's `.nnex/cache` (see **Build cache**).
- The release commit is made and pushed to `origin/<branch>`.
- The public repository is created if missing (it needs the global `license`), tagged and pushed, and its README is updated by the `publicReadme` skill when one is configured.
- A GitHub release is created with the binaries.
- The formula in the tap is committed and pushed.
- The marketplace commits are made.
- `distribution.lastRelease` is committed and pushed.
- A local release in `~/.nnex/localReleases` is refreshed.
- Distribution values and skills passed by flag are saved to `.nnex/nnex.json`.
- When the tool was linked by `nnex install`, the Homebrew install removes that link first.

**Prints:**
- `Release:`, `Formula:` and `Record:` lines.
- `Saved:` lines for settings taken from flags.
- Skill and refresh lines.
- `Local:` and `Homebrew:` lines that say what happened on this Mac.

When the target has no `distribution`, pass `--public-repo`, `--formula-desc`, and `--skill` or `--no-skill` together. `--skill` and `--no-skill` can't be passed together.

Stops when:
- There's no tool target, or `--target` names none.
- `distribution` is incomplete, or a flag differs from it.
- The global `tap` (as `<owner>/homebrew-<name>`), its `localPath`, or `releaseReposPath` is missing.
- A local copy of the tap or the public repository is dirty, on the wrong branch, or a different repository.
- The root command doesn't have exactly one `version: "x.y.z"` line, or that line differs from the last release. A higher value left by an interrupted release is offered as the version instead. With `--ai-version`, pass that version, or drop `--ai-version`.
- `distribution.lastRelease` disagrees with the branch history or the public repository's latest release, or the formula is already at that version.
- The public repository is missing and creation is declined or no `license` is set.
- A skill can't be published (see **Skill publishing**). A private skill also needs a private project repository and `privateSkillMarketplace`, and it must not still be listed in the public marketplace.
- A private skill's `<tool>-<version>` tag is already on another commit, or is missing while the release commit isn't checked out. This happens while publishing. Run the git command in the error, then run again.
- A failure after publishing started resumes on a re-run. A failed Homebrew install happens after the release is finished. Run the printed `brew` command.
<!-- /command:ship tool -->

<!-- command:ship private tool -->
## private tool

```
nnex ship private tool [release flags] [--target <name>] [--clean]
```

Releases a CLI target to the private tap set by `nnex init` under `privateShipping` in `.nnex/nnex.json`. It builds release binaries, tags the release commit `<tool>-<version>` (for example `mytool-1.2.0`), creates a GitHub release for that tag in the project's own repository with the binaries, and writes the formula and a download script to the tap. Engineers install with their own GitHub login, so the project's repository and the tap must both be private or internal. It also pins the target's `skills` in `privateSkillMarketplace` at the same tag. With `localUpdates.tools` on (the default), it then installs the release on this Mac with `brew update` and `brew install <tap>/<tool>`. It never creates or touches a public repository.

**Tag name:** when the project has a macOS app with the tool's name, ignoring case, the tag is `<App>CLI-<version>` instead of `<tool>-<version>`. For an app `Nelix` and a tool `nelix`, the tool's tag is `NelixCLI-1.2.0` and the app's is `Nelix-1.2.0`. The command and formula keep the tool's name.

**Skills:** every skill in the target's `skills` goes to `privateSkillMarketplace`, even when its entry says `public` or is a plain path. Its marketplace entry points at the project's own repository. There are no skill flags, and new skill folders aren't offered: add them with `nnex init` first. A target without `skills` needs no marketplace.

| Flag | Meaning |
| --- | --- |
| `--target <name>` | The tool target, by name. |
| `--clean` | Rebuild the tool's dependencies instead of reusing them from `.nnex/cache` (see **Build cache**). |

| Question | Pass |
| --- | --- |
| Which tool (more than one) | `--target` |

Distribution settings have no flags. The target needs `distribution.formula` and no `distribution.github`: run `nnex init` and choose to ship only to people you give access.

**Writes:**
- The `version: "x.y.z"` line in the root command's source is rewritten.
- The skill manifests are stamped with the version.
- The binaries are built for `distribution.formula.build.architectures` (default arm64 only). Homebrew refuses to install an arm64-only release on an Intel Mac. Set `"universal"` to ship x86_64 too.
- Compiled dependencies are kept in the project's `.nnex/cache` (see **Build cache**).
- The release commit is made and pushed to `origin/<branch>`.
- The `<tool>-<version>` tag is pushed, and a GitHub release for it is created in the project's repository with the binaries.
- The formula and the download script in the tap's local copy (`<releaseReposPath>/<owner>/<tap>`) are committed and pushed.
- The skills are added or pinned in `privateSkillMarketplace` at the `<tool>-<version>` tag, in one commit that is pushed.
- `distribution.lastRelease` is committed and pushed.
- A local release in `~/.nnex/localReleases` is refreshed.
- Installed copies of the skills on this Mac are refreshed when `localUpdates.skills` is on.

**Prints:**
- `Release:`, `Formula:` and `Record:` lines.
- A `Skill:` line for each pinned skill, a `Codex:` line for each one pinned for Codex, and refresh lines.
- A `Homebrew:` line that says what happened on this Mac.

Stops when:
- There's no tool target, or `--target` names none.
- `privateShipping` is missing, or the target has `distribution.github` or no `distribution.formula`.
- The project's GitHub repository can't be read, or is public.
- The tap isn't `<owner>/homebrew-<name>`, can't be found, or is public, or `releaseReposPath` is missing. A local copy of the tap that's dirty, on the wrong branch, or a different repository also stops it.
- A `<tool>-<version>` tag is newer than `distribution.lastRelease`. A coworker may have released it: pull, then run again, or delete the tag if it isn't a release.
- The root command doesn't have exactly one `version: "x.y.z"` line, or that line differs from the last release, or `distribution.lastRelease` isn't in the branch history.
- The target has skills and `privateSkillMarketplace` isn't set.
- A skill can't be published (see **Skill publishing**), or the public `skillMarketplace` still lists it. Remove that public entry, then run again.
- The `<tool>-<version>` tag is already on another commit, or is missing while the release commit isn't checked out. This happens while publishing. Run the git command in the error, then run again.
- The tap push is rejected. The release commit and GitHub release are done. Run the `git pull --rebase` and `git push` the error prints, then run again.
- Pinning the skills fails. The GitHub release and formula are done. Run again to finish: a pin that was committed but not pushed is pushed then. If the marketplace has moved on since, the run stops because its local copy (`localPath`) can't be fast-forwarded. Reconcile the copy by hand, then run again.
- A failure after publishing started resumes on a re-run. If the skills were already pinned by then, the re-run doesn't report or refresh them. A failed Homebrew install happens after the release is finished. Run the printed `brew` command.

**Engineer setup.** Each engineer installs once with their own GitHub account, which needs read access to the project's repository and the tap:

```
gh auth login
gh auth setup-git
brew tap <owner>/<name>
brew install <owner>/<name>/<tool>
```

Using the full name also tells Homebrew to trust that tool.

The skills are installed separately, from the marketplace. That needs read access to both the `privateSkillMarketplace` repository and the project's repository.
<!-- /command:ship private tool -->

<!-- command:ship private cask -->
## private cask

```
nnex ship private cask [release flags] [--target <name>]
```

Releases a macOS app to the private tap set by `nnex init` under `privateShipping` in `.nnex/nnex.json`. It archives the app, signs it with Developer ID, then notarizes and staples it. When the keychain has no Developer ID certificate for the team, it prints a notice and continues, and Xcode tries to sign with Apple's cloud-managed one. A resumed publish doesn't repeat the notice. It tags the release commit `<app>-<version>` (for example `MyApp-1.2.0`), creates a GitHub release for that tag in the project's own repository with the zipped app, and writes the cask and a download script to the tap. Engineers install with their own GitHub login, so the project's repository and the tap must both be private or internal. With `localUpdates.casks` on (the default), it then runs `brew update` and `brew install --cask <tap>/<token>` on this Mac. It adds `--force` when a copy that Homebrew didn't install is in `/Applications`. It never creates or touches a public repository.

| Flag | Meaning |
| --- | --- |
| `--target <name>` | The macOS app target, by name. |

| Question | Pass |
| --- | --- |
| Which macOS app (more than one) | `--target` |

Distribution settings have no flags. The target needs `distribution.cask` and no `distribution.github`: run `nnex init` and choose to ship only to people you give access. The signing team comes from the Xcode project. The notary profile is `privateShipping.notaryProfile`, then the global `notaryProfile`.

**Writes:**
- The version (build number 1) is written into the app and extension targets.
- The zip is built in `.nnex/pending/archives`.
- The release commit is made and pushed to `origin/<branch>`.
- The `<app>-<version>` tag is pushed, and a GitHub release for it is created in the project's repository with the zip.
- `Casks/<token>.rb` and the download script in the tap's local copy (`<releaseReposPath>/<owner>/<tap>`) are committed and pushed. The token is `distribution.cask.token`, defaulting to one made from the product name.
- `distribution.lastRelease` is committed and pushed.

**Prints:**
- `Release:`, `Cask:`, `Install:` (the `brew install --cask` command) and `Record:` lines.
- A `Homebrew:` line saying whether this Mac's copy was installed, replaced, or left alone.

Stops when:
- There's no macOS app target, or `--target` names none.
- `privateShipping` is missing, or the target has `distribution.github` or no `distribution.cask`.
- The project's GitHub repository can't be read, or is public.
- The tap isn't `<owner>/homebrew-<name>`, can't be found, or is public, or `releaseReposPath` is missing. A local copy of the tap that's dirty, on the wrong branch, or a different repository also stops it.
- No notary profile is set in either config, or the one it uses isn't on this Mac or Apple no longer accepts it. Ask the user to run `nnex init`.
- Signing can't work: there's no signing team, or the hardened runtime is off.
- The Xcode project, the scheme, or its Release settings can't be read.
- An `<app>-<version>` tag is newer than `distribution.lastRelease`. A coworker may have released it: pull, then run again, or delete the tag if it isn't a release.
- `MARKETING_VERSION` is missing, differs across configurations, or is lower than the last release, or `distribution.lastRelease` isn't in the branch history. A higher value left by an interrupted release is offered as the version.
- The `<app>-<version>` tag is already on another commit, or is missing while the release commit isn't checked out. This happens while publishing. Run the git command in the error, then run again.
- The tap push is rejected. The release commit and GitHub release are done. Run the `git pull --rebase` and `git push` the error prints, then run again.
- A failure after publishing started resumes on a re-run. A failed Homebrew install happens after the release is finished. Run the printed `brew` command.

**Engineer setup.** The same one-time setup as `private tool`, with `--cask` on the install:

```
gh auth login
gh auth setup-git
brew tap <owner>/<name>
brew install --cask <owner>/<name>/<token>
```

For example, `brew install --cask acme/tap/my-app`. Using the full name also tells Homebrew to trust that app.
<!-- /command:ship private cask -->

<!-- command:ship cask -->
## cask

```
nnex ship cask [release flags] [--target <name>] [--cask-desc <text>] [--scheme <scheme>] [--public-repo <owner>/<name>] [--create-public-repo]
```

Releases a macOS app. It archives the app, signs it with Developer ID, then notarizes and staples it. When the keychain has no Developer ID certificate for the team, it prints a notice and continues, and Xcode tries to sign with Apple's cloud-managed one. A resumed publish doesn't repeat the notice. It publishes the zipped app to its public release repository and updates the cask in the Homebrew tap. With `localUpdates.casks` on (the default), it then runs `brew update` and `brew install --cask <tap>/<token>` on this Mac. It adds `--force` when a copy that Homebrew didn't install is in `/Applications`.

| Flag | Meaning |
| --- | --- |
| `--target <name>` | The macOS app target, by name. |
| `--cask-desc <text>` | Only answers a missing `distribution.cask.desc`. Otherwise it must match it. |
| `--scheme <scheme>` | Only answers a missing `distribution.cask.scheme`. Otherwise it must match it. |
| `--public-repo <owner>/<name>` | Only answers a missing `distribution.github.repo`. Otherwise it must match it. |
| `--create-public-repo` | Create the public repository when it doesn't exist, instead of asking. |

| Question | Pass |
| --- | --- |
| Which macOS app (more than one) | `--target` |
| Create the missing public repository? | `--create-public-repo` |

**Writes:**
- The version (build number 1) is written into the app and extension targets.
- The zip is built in `.nnex/pending/archives`.
- The release commit is pushed.
- The public repository is created if missing, tagged and pushed.
- A GitHub release is created with the zip.
- `Casks/<token>.rb` in the tap is committed and pushed. The token is `distribution.cask.token`, defaulting to one made from the product name.
- `distribution.lastRelease` is committed and pushed.
- Distribution values passed by flag are saved to `.nnex/nnex.json`.

**Prints:**
- `Release:`, `Cask:`, `Install:` (the `brew install --cask` command) and `Record:` lines.
- A `Homebrew:` line saying whether this Mac's copy was installed, replaced, or left alone.

When the target has no `distribution`, pass `--public-repo`, `--cask-desc` and `--scheme` together.

Stops when:
- There's no macOS app target, `--target` names none, or `distribution` is incomplete or differs from a flag.
- The global `tap`, its `localPath`, or `releaseReposPath` is missing, or a local copy of the tap or public repository is unusable.
- The global `notaryProfile` is missing or Apple no longer accepts it.
- Signing can't work: there's no signing team, or the hardened runtime is off.
- The Xcode project, the scheme, or its Release settings can't be read.
- `MARKETING_VERSION` is missing, differs across configurations, or differs from the last release. A higher value left by an interrupted release is offered as the version.
- `lastRelease` disagrees with the branch or the public repository, or the cask is already at that version.
- The public repository is missing and creation is declined or no `license` is set.
- A failure after publishing started resumes on a re-run. A failed Homebrew install happens after the release is finished. Run the printed command.
<!-- /command:ship cask -->

<!-- command:ship app -->
## app

```
nnex ship app [release flags] [--target <name>] [--scheme <scheme>] [--testflight-only]
```

Ships an iOS app to App Store Connect. It sets the app's version and What's New text, archives the app, and uploads it with `xcrun altool`. It then commits, tags and pushes the release, and creates a GitHub release in the app's own repository. It stops at the upload: the user attaches the build and submits it in App Store Connect.

It needs:
- `appStoreConnect` (`keyID`, `issuerID`) in `~/.nnex/nnex.json`
- the key file `~/.appstoreconnect/private_keys/AuthKey_<keyID>.p8`
- an app record in App Store Connect for the bundle ID
- Xcode signed in to the Apple account

| Flag | Meaning |
| --- | --- |
| `--target <name>` | The iOS app target, by name. |
| `--scheme <scheme>` | The scheme that builds the app. It is saved when `distribution.appStore.scheme` is missing, and must match it otherwise. |
| `--testflight-only` | Upload for TestFlight without creating or changing an App Store version or What's New. A staged or interrupted release remembers it. |

| Question | Pass |
| --- | --- |
| Which iOS app (more than one) | `--target` |
| Where an unshipped app below 1.0.0 should go: TestFlight only, or App Store Connect | `--testflight-only`. The App Store choice has no flag, so without a terminal this question stops unless `--testflight-only` is passed. |
| No What's New text was written: try again, proceed without it, or cancel | Write the text to `.nnex/pending/whats-new.txt` before running. |

**Writes:**
- The version and the next build number from App Store Connect are written into the app and extension targets. A target on a different version is overwritten.
- Unless `--testflight-only`, the App Store Connect version is created or renumbered. For a shipped app, its What's New text goes to every locale.
- The `.ipa` is built in `.nnex/pending/archives` and uploaded.
- The release commit, the tag `<version>`, the pushes, and the GitHub release.
- When run in a terminal, the App Store Connect page always opens. Other pages follow `releaseOpens`.

**Prints:**
- `Build: <n>, uploaded to App Store Connect.` (or `uploaded for TestFlight.`)
- `App:`, `Release:` and `Tag:` lines.
- `Skipped:` when What's New was left out, `Synced:` for targets brought to the app's version, and `Saved:` for a scheme.

`--skip-docs` also skips the `whatsNew` skill. A shipped app on the App Store path then needs `.nnex/pending/whats-new.txt` already staged. `--notes-file` covers the GitHub release notes only.

Stops when:
- There's no iOS app target, or `--target` names none.
- `--scheme` differs from the saved scheme, or no scheme is known.
- There's no App Store Connect key, or its `.p8` file is missing.
- The Xcode project, scheme or Release settings can't be read. There's no bundle ID, signing team, or marketing version, or the marketing version doesn't have three parts.
- App Store Connect can't be read or has no app for the bundle ID.
- A version is waiting for review or in review (unless `--testflight-only`).
- A shipped app on the App Store path has no What's New staged and no `whatsNew` skill to write it.
- The App Store Connect version has no localizations. This stops mid-publish, after the Xcode project was changed.
- Any failure after publishing started leaves changes behind. The upload comes before the commit, so a rejected upload leaves the version changes uncommitted and no tag. Run the same command again. It reuses the build number and any matching saved `.ipa`.
<!-- /command:ship app -->

<!-- command:ship skill -->
## skill

```
nnex ship skill [release flags]
```

Releases a skill plugin repository and pins it in `privateSkillMarketplace` at the new tag. The repository must be private, have `.claude-plugin/plugin.json` at its root, and have exactly one `skillPlugin` target. There's no build or test step, so `--skip-build-and-test` changes nothing. `.nnex/nnex.json` isn't edited.

The command asks only the shared version, blocker and confirmation questions.

**Writes:**
- The version is written into `.claude-plugin/plugin.json`, and into `.codex-plugin/plugin.json` when it ships to Codex.
- The release commit `Release <version>`, the tag, the pushes, and the GitHub release.
- One commit in the private marketplace that pins the plugin by its repository URL at the tag.
- Installed copies are refreshed when `localUpdates.skills` is on.

**Prints:** `Released <plugin> <version>.` with `Tag:`, `Release:`, `Skill:` lines, and refresh lines.

Stops when:
- The folder isn't the repository root, or there isn't exactly one `skillPlugin` target.
- The repository is public. Make it private with `gh repo edit <repo> --visibility private`.
- `privateSkillMarketplace` or its `localPath` is missing, or its local copy is unusable.
- The plugin manifest is missing, or has no name or description.
- A Codex manifest's name differs.
- The marketplace already has an entry with the plugin's name that isn't a URL entry for this repository.
- Pinning fails after the GitHub release. Run `nnex ship skill` again to finish at the marketplace step.
<!-- /command:ship skill -->

## Build cache

This applies to `ship tool` and `ship private tool`. Both keep a tool's compiled dependencies in the project's `.nnex/cache` and reuse them in the next release build.

- **Only dependencies are reused.** The tool's own code, and every package it uses from a local path, is rebuilt each time.
- **Some builds are slow once.** A change to `Package.resolved`, the Swift version, the macOS SDK or the build flags rebuilds everything. So does a cache that is missing or incomplete.
- **`--clean` rebuilds everything.** It deletes this tool's cache for the architectures being built, then fills it again. Use it when a release seems to contain an old or broken dependency. It builds the versions in `Package.resolved` and doesn't update them.
- **`--clean` has no effect when nothing is built:** with `--dry-run` or `--prepare-only`, or when a resumed release reuses the binaries it saved.
- **The folder is safe to delete,** and it ignores itself in git.

## Skill publishing

This applies to `ship package`, `ship tool`, `ship private tool` and `ship skill`. A skill is a folder with `.claude-plugin/plugin.json`.

**Marketplace commit**
- The release adds or pins every skill in the marketplace's `.claude-plugin/marketplace.json`, in one commit that is pushed from the marketplace's local copy (`localPath`). Nothing is committed when every entry is already current, but an earlier commit that wasn't pushed is pushed.

**Codex**
- Codex shipping follows `skillHosts.codex`:
  - `true`: every skill ships, and a missing `.codex-plugin/plugin.json` is created.
  - `false`: no skill ships to Codex.
  - not set: only skills that already have `.codex-plugin/plugin.json` ship.
- Skills that ship to Codex are also pinned in `.agents/plugins/marketplace.json`. That file is created when missing.

**Stops**
- Before anything changes, the release stops when:
  - The marketplace isn't set, has no `localPath`, isn't on GitHub, or its local copy is dirty, diverged, or on the wrong branch.
  - A plugin manifest is missing, malformed, or has no name or description.
  - The Claude and Codex manifests name the plugin differently.
  - Two skills share a plugin name or folder name.
  - A skill depends on one that is neither in this release nor in the marketplace.
  - The marketplace already has an entry with a skill's name that points somewhere else.
