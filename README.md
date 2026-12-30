# nnex

Release automation for Swift libraries, CLI tools, macOS apps, and iOS apps

nnex guides Swift developers from project setup through release preparation, review, and publishing. It coordinates versioning, build and test commands, documentation, GitHub releases, and distribution for each target.

This repository contains release builds and release notes only. It does not contain nnex's source code.

## Install

Requires an Apple silicon Mac with macOS 15 or later and Homebrew.

```sh
brew install nikolainobadi/nn/nnex
```

After a successful interactive run, the Homebrew-installed copy of nnex can offer to upgrade to a newer minor or major release. To upgrade manually, run `brew update && brew upgrade nikolainobadi/nn/nnex`.

## Get started

Use nnex from your project's Git repository. Have the GitHub CLI (`gh`) installed and authenticated for GitHub publishing, along with the Swift or Xcode tools your project needs. App releases also require the appropriate Apple signing credentials and account access.

```sh
nnex init
```

Interactive setup detects targets and asks how to build, test, and distribute them. It saves project settings in `.nnex/nnex.json` and shared settings in `~/.nnex/nnex.json`. On first setup, you can choose a default release branch and an AI command, or choose no AI. For CLI tools and macOS apps, choose public releases or an existing private Homebrew tap. App targets have additional signing or App Store Connect setup.

When you rerun `nnex init`, you can choose which settings to edit, such as the release branch, build and test commands, or the local install list.

Choose the release workflow for your target:

| Command | Publishes |
| --- | --- |
| `nnex ship package` | A Swift library as a tagged GitHub release |
| `nnex ship tool` | CLI binaries to a public release repo, with a Homebrew formula update |
| `nnex ship cask` | A signed, notarized macOS app to a public release repo, with a Homebrew cask update |
| `nnex ship private tool` | CLI binaries to the project's own GitHub Releases, with a formula update in the private tap |
| `nnex ship private cask` | A signed, notarized macOS app to the project's own GitHub Releases, with a cask update in the private tap |
| `nnex ship app` | An iOS build to App Store Connect, with version and What's New updates and a tagged GitHub release |
| `nnex ship skill` | A standalone skill plugin as a tagged GitHub release, pinned in a private marketplace |

For example, after configuring a CLI target, preview a patch release:

```sh
nnex ship tool patch --dry-run
```

The preview runs the configured build and test commands and reports the release plan without publishing. Add `--skip-build-and-test` if you want to omit those commands.

To prepare the release for review:

```sh
nnex ship tool patch --prepare-only
```

This stages documentation and release notes in `.nnex/pending` and stops after review. Once ready, resume without passing another version:

```sh
nnex ship tool
```

A normal release asks for confirmation before publishing. If several targets are configured, nnex prompts you to choose one; use `--target <name>` to select it explicitly.

## Publish through a private Homebrew tap

Run `nnex init` and choose “Only people I give access.” Both the project's GitHub repository and the existing Homebrew tap must be private or internal. If you switch from public shipping, nnex asks before removing the public release repository settings from the project configuration. For a private cask, you'll also need a working `notarytool` profile, a signing team, and hardened runtime enabled.

If you have no default private tap, `nnex init` offers to save the tap you choose as `privateTap` in `~/.nnex/nnex.json`. When prompted for a tap on future runs, you can use the project's current tap, choose your saved default, or enter a different tap. Releases use the tap saved in the project as `privateShipping.tap`.

Use `nnex ship private tool` or `nnex ship private cask` to publish.

If the CLI target has skills, set `privateSkillMarketplace` in `~/.nnex/nnex.json` with the marketplace's `repo` and `localPath` before releasing. `nnex ship private tool` updates the skill manifests to the release version and pins every configured skill to the tool's source release tag in that marketplace, including entries marked `public`. Remove any existing listings for those skills from the configured public marketplace. Any skill dependencies must ship in the same release or already be listed in the private marketplace. To release the tool without its skills, remove them from the target in `nnex init`. If the marketplace push fails, rerun the same ship command to finish publishing the pins.

To install a private Homebrew release, use a GitHub account with read access to both repositories. Run `gh auth login` and `gh auth setup-git`, then add the tap with `brew tap <owner>/<name>`. Install the tool with `brew install <owner>/<name>/<tool>` or the app with `brew install --cask <owner>/<name>/<token>`. Install the skills through the private marketplace using an account with read access to both the marketplace and the tool's source repository.

## Install several local targets

Select several tools and apps in the `nnex install` picker, or pass their names as arguments to install them in that order. To reuse a selection, save an install list in `nnex init` and run `nnex install --all`. The saved list can include targets outside the project's release configuration.

nnex runs the selected targets' build and test commands before installing any of them. If an installation then fails, nnex reports which targets were installed or kept and prints a command to retry the failed and remaining targets.

## Install a local CLI build

From a Swift CLI project's Git repository with a clean working tree and Homebrew installed, run:

```sh
nnex install
```

nnex runs the project's recorded build and test commands, builds a release binary for this Mac, and links it into Homebrew's bin directory under the tool's own command name. Without recorded commands, it uses `swift build` and `swift test` without saving them to configuration. Use `nnex install <product>` to select one product when the project has several. The positional target replaces the former `--executable` option; update existing scripts accordingly.

For CLI release builds, `nnex install` and `nnex local-release` reuse compiled Swift dependencies from the project's `.nnex/cache`. Use `--clean` to rebuild dependencies from scratch. With `nnex install`, the flag applies to every CLI target selected for that run.

If Homebrew already owns the command, nnex asks before uninstalling that formula and remembers it for restoration. Declining keeps Homebrew's command but still updates the stored local build. Unrelated files and links at the destination are left alone.

To remove the local command link, replace `<name>` with the installed tool's command name:

```sh
nnex uninstall <name>
```

nnex offers to reinstall the Homebrew formula it replaced. The stored local binary remains available to any existing `prod-<name>` alias. Refresh an open shell with `hash -r` or open a new tab afterward. Run `nnex uninstall <name>` before installing the same tool with Homebrew yourself.

After publishing, `nnex ship tool` updates Homebrew and installs the formula it just shipped on this Mac. If a link created by `nnex install` still points to the local build, nnex removes the link and switches the command to the shipped formula automatically. Set `localUpdates.tools` to `false` before shipping to skip the local Homebrew install. If the install fails, the error provides the Homebrew command to retry after fixing the cause.

## Install a local macOS app build

From your project's Git repository with a clean working tree and Xcode installed, run `nnex install` from the folder holding the Xcode project. Choose the macOS app when prompted, or pass `nnex install <app-name>` to select it explicitly.

nnex uses the cask scheme recorded in `.nnex/nnex.json`, a scheme matching the app's name, or the project's only scheme. If it cannot determine the scheme, record it as `distribution.cask.scheme` for the app target before retrying.

Recorded build and test commands run first. Without recorded commands, nnex proceeds directly to the Xcode Release build without fallback tests. It copies the built app into `/Applications` without notarization.

Use `nnex install --team <id>` to sign the app build with a team that has an Apple Development certificate on this Mac. By default, nnex uses the project's signing settings when usable. If it needs a different team, it uses a valid saved choice or the only eligible team. If several teams are eligible and no saved choice applies, nnex prompts you to choose one. Supply `--team` when an unattended run needs that choice.

Replacing an existing app requires confirmation and moves the old copy to the Trash. With `--non-interactive`, the existing copy is kept unless `--yes` is supplied. Quit the destination app before installing; if an installed Homebrew cask owns it, uninstall that cask before retrying.

Quit the app, then run `nnex uninstall <app-name>` to move a recorded app to the Trash. You can also pass the app's full path, such as `nnex uninstall "/Applications/My App.app"`. For apps installed before nnex kept install records, move the app to the Trash manually or reinstall it with `nnex install` to create a record. Use Homebrew to remove apps owned by a cask.

After publishing, `nnex ship cask` installs or upgrades the shipped cask on this Mac by default. It can replace an app in `/Applications` installed outside Homebrew, including a copy from `nnex install`. Set `localUpdates.casks` to `false` before shipping to keep the existing local installation.

## Release a standalone skill plugin

Run `nnex init` at the root of a private GitHub repository containing one plugin in `.claude-plugin/plugin.json`. The manifest must include a name and description. Before publishing, configure `privateSkillMarketplace` in `~/.nnex/nnex.json` with the marketplace's `repo` and optional `localPath`.

```sh
nnex ship skill patch --prepare-only
```

Review the staged documentation and release notes in `.nnex/pending`, then resume with `nnex ship skill`. The release updates the plugin version, publishes a tag and GitHub release, pins the plugin at that tag in the private marketplace, and by default refreshes installed copies for each host it publishes to. This workflow has no build or test step. Use `--dry-run` to preview it. If marketplace publication is interrupted after the GitHub release, run the command again to finish it.

## Release preparation

`nnex ship tool` and `nnex ship private tool` default to Apple silicon (`arm64`). With the default settings, nnex publishes one `<executable>.tar.gz` archive, and the generated Homebrew formula requires Apple silicon. To keep shipping binaries for both Apple silicon and Intel Macs, set `distribution.formula.build.architectures` to `"universal"` in `.nnex/nnex.json`. Use `"intel"` to ship only `x86_64`.

Both tool shipping commands reuse compiled Swift dependencies from the project's `.nnex/cache` and rebuild the tool and its local Swift packages each time they build a release binary. Pass `--clean` to rebuild dependencies from scratch. A resumed publish that reuses saved release archives skips the binary build, even with `--clean`.

When you run `nnex ship cask` or `nnex ship private cask`, Xcode can attempt Apple's cloud-managed signing if the signing team's Developer ID certificate is missing from the local keychain.

For `nnex ship tool`, nnex reads the executable product's source target from `Package.swift` and looks for its version in `Sources/<target>/Main` within the package. The executable product and source target can have different names. If no version is found, the error reports the directory searched.

For `nnex ship app` and `nnex ship cask`, app versioning supports both `project.xcproj` and `project.pbxproj`; when both exist, nnex uses `project.xcproj`. In `project.xcproj`, define `MARKETING_VERSION` on every application and app-extension target, either unconditionally or for every configuration. Missing target versions stop the update. nnex updates existing version and build-number settings, including conditional settings; it does not add missing build-number settings or change project-level settings or other target types.

- Tool and Swift library releases can ship multiple skills and publish them to a marketplace together. Select skills in `nnex init`, or configure a target-level `skills` array in `.nnex/nnex.json`. Existing single-skill configurations continue to load without manual migration.
- Swift libraries in private repositories can publish skills through a separate marketplace. Before shipping, set `privateSkillMarketplace` in `~/.nnex/nnex.json` with the marketplace's `repo` and optional `localPath`. Public package repositories continue to use `skillMarketplace`.
- Releases with `nnex ship tool` can ship public and private skills together. With `privateSkillMarketplace` configured, `nnex init` offers a marketplace choice for each selected tool skill. To configure a private skill directly, use an object such as `{"path": "Skills/my-skill", "marketplace": "private"}` in the tool target's `skills` array. Private skills require a private source repository; they stay there and are pinned in the private marketplace at a `<tool>-<version>` tag. Plain path entries remain public. `ship package` does not support private skill entries.
- `nnex ship tool`, `nnex ship private tool`, `nnex ship package`, and `nnex ship skill` publish plugins with a `.codex-plugin/plugin.json` manifest to Codex alongside Claude Code by default. Set `skillHosts.codex` to `true` to publish every shipped plugin to both hosts and generate missing Codex manifests, or to `false` to publish only to Claude Code. Codex entries go into the marketplace's `.agents/plugins/marketplace.json`.
- After publishing, nnex refreshes installed plugins for Claude Code and Codex concurrently when both are enabled. For `nnex ship tool`, the local Homebrew update can run alongside those refreshes. Set `localUpdates.skills` to `false` to skip refreshing installed plugins after publishing. Settings under `localUpdates` and `skillHosts` can go in `.nnex/nnex.json` or `~/.nnex/nnex.json`. Each project setting overrides the corresponding global setting.
- With `nnex ship tool`, before moving a previously public tool skill to the private marketplace, manually remove its public marketplace entry and its copy from the public release repository's `Skills/` folder. nnex blocks publication while the public marketplace entry remains.
- When `nnex ship tool` publishes private skills, the source tag must point to the release commit. If it points elsewhere, nnex stops and prints a Git command to resolve it.
- When answering a missing skill setting on the command line, repeat `--skill` for each public skill folder. When supplying a tool’s distribution through flags, choose skills with `--skill` or `--no-skill`. For a tool with distribution already configured, interactive `nnex ship tool` offers newly discovered, unassigned skill folders even if the tool has never shipped a skill. Interactive `nnex ship package` also offers those folders for targets already shipping skills. You can include offered folders, skip them for this release, or stop offering them on later releases. To add skills to a configured tool in a non-interactive release, list them in the target’s `skills` array in `.nnex/nnex.json`.
- Pass an exact version such as `1.2.0`, or a bump: `major`, `minor`, or `patch`. Omit the version to choose interactively.
- If an interrupted tool or cask release leaves a project version higher than the last release, the interactive picker offers that version first. Pass that exact version to reuse it in a non-interactive release.
- If staging or committing all changes fails during a release or private Homebrew tap update, nnex attempts to restore your previous Git staging selections.
- Use `--ai-version` to request a version suggestion from commit history when an earlier release and a working AI command are available.
- Configured AI skills can update documentation and public release READMEs. Their output is staged for review before publication.
- Use `--notes-file <path>` to supply release notes yourself. Without AI-generated or supplied notes, nnex stages a template for you to fill in during review.
- Use `--skip-docs` to skip AI documentation and release-note generation. Release notes are still required before publishing.
- Use `nnex ship app --testflight-only` to upload an iOS build without updating App Store versions or What's New.

Explore available options with the built-in help:

```sh
nnex --help
nnex ship tool --help
```

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/nnex-releases/releases).