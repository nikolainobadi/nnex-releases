# nnex config files

<!-- format:config -->

nnex reads two JSON files:

- **Project config:** `.nnex/nnex.json` at the repository root. `nnex init` creates it, and `ship` commands save to it.
- **Global config:** `~/.nnex/nnex.json`. `nnex init` creates it, and `init` and `sound` save to it.

Unknown keys are ignored when a file is read, and a wrong type or an invalid value stops the command with a decoding error. When nnex saves the project config, it rewrites the whole file with sorted keys, so unknown keys there are lost. Saves to the global config change only their own key and keep everything else.

Contents: Examples · Project keys · Targets · Distribution · Skills entries · AI skills · Global keys · Precedence · Checks that stop the run

## Examples

These files are illustrative.

Project config:

```json
{
  "ignoredSkillFolders": ["Skills/experimental"],
  "installTargets": ["mytool", "MyApp"],
  "localUpdates": { "casks": false },
  "releaseBranch": "main",
  "releaseOpens": ["release", "tap"],
  "skillHosts": { "codex": true },
  "targets": [
    {
      "buildAndTestCommands": [
        "swift build --package-path mytool --build-tests",
        "swift test --package-path mytool --skip-build"
      ],
      "distribution": {
        "formula": {
          "build": { "architectures": "universal", "extraArgs": ["-Xswiftc", "-Osize"] },
          "desc": "Does something useful from the command line",
          "testArguments": ["--version"]
        },
        "github": { "repo": "someowner/mytool-releases" },
        "lastRelease": { "commit": "0123456789abcdef0123456789abcdef01234567", "version": "1.2.0" }
      },
      "name": "mytool",
      "path": "mytool",
      "skills": [
        "mytool/Skills/public-skill",
        { "marketplace": "private", "path": "mytool/Skills/internal-skill" }
      ],
      "targetType": "tool"
    },
    {
      "distribution": {
        "cask": { "desc": "A companion Mac app", "scheme": "MyApp" },
        "github": { "repo": "someowner/myapp-releases" }
      },
      "name": "MyApp",
      "path": ".",
      "targetType": "macOSApp"
    }
  ]
}
```

Global config:

```json
{
  "aiConfig": {
    "command": "claude -p",
    "maxParallelAICalls": 3,
    "skills": [
      { "id": "readme-update", "paths": ["README.md"], "prompt": "Update the README for this project." },
      { "id": "releaseNotes", "prompt": "Write user-facing release notes in Markdown for version {version}." }
    ]
  },
  "completionSound": { "enabled": true, "success": "Hero", "failure": "Basso" },
  "developmentTeam": "ABCDE12345",
  "license": "mit",
  "notaryProfile": "nnex-notary",
  "privateSkillMarketplace": { "localPath": "~/Marketplaces/private-skills", "repo": "someowner/private-skills" },
  "privateTap": "someowner/homebrew-private-tools",
  "releaseBranch": "main",
  "releaseReposPath": "~/Releases",
  "skillMarketplace": { "localPath": "~/Marketplaces/skills", "repo": "someowner/skills" },
  "tap": { "localPath": "~/HomebrewTaps/homebrew-tools", "repo": "someowner/homebrew-tools" }
}
```

The smallest valid global config is `{"releaseBranch": "main"}`.

## Project keys

| Key | Shape | Effect |
| --- | --- | --- |
| `targets` | array, required | The releasable targets. See **Targets**. |
| `releaseBranch` | string | The branch releases are cut from. Falls back to the global value. |
| `releaseOpens` | array of `release`, `tap`, `marketplace`, `appStoreConnect` | The pages opened after a release. Replaces the global list rather than merging with it. The default is all four. The App Store Connect page opens regardless. |
| `installTargets` | array of target names | The tools and macOS apps that `nnex install --all` installs, in order. They don't have to be in `targets`. Set by `nnex init`. A missing key and an empty array both mean no list. |
| `ignoredSkillFolders` | array of paths | Skill folders that `ship tool` and `ship package` stop offering. Choosing a folder in `nnex init` removes it from the list. |
| `localUpdates` | `{ "tools"?, "casks"?, "skills"? }` booleans | After a release, whether to install the formula, install the cask, or refresh installed skill copies on this Mac. Each key falls back to the global value, then to `true`. |
| `skillHosts` | `{ "codex"?: bool }` | Codex shipping for skills. Falls back to the global value. See **Skill publishing** in `ship.md`. |
| `privateShipping` | `{ "tap": "<owner>/homebrew-<name>", "notaryProfile"? }` | Set by `nnex init` when only people you give access install the project's tools and macOS apps. `tap` is the private tap. `notaryProfile` is the notarytool keychain profile for that tap's macOS apps, and falls back to the global one. Targets shipped this way have no `distribution.github`. Read by `ship private tool` and `ship private cask`. |
| `ai` | `{ "skills"?: [AI skill], "disabled"?: [id] }` | Project AI skills, merged with the global ones. See **AI skills**. |

## Targets

| Key | Shape | Effect |
| --- | --- | --- |
| `name` | string, required | Unique within the file. `--target` uses it. |
| `path` | string, required | The target's folder, relative to the repository root. `"."` is the root. |
| `targetType` | `tool`, `library`, `macOSApp`, `iOSApp`, `skillPlugin`, required | Decides which `ship` command releases it. |
| `buildAndTestCommands` | array of shell commands | Run before a release, and by `install` and `local-release`. An empty array counts as unset. |
| `distribution` | object | See **Distribution**. |
| `skills` | array | The skills a `tool` or `library` ships. See **Skills entries**. |

## Distribution

| Key | Shape | Used by |
| --- | --- | --- |
| `github` | `{ "repo": "<owner>/<name>" }` | `tool`, `cask`: the public release repository. |
| `formula` | `{ "desc", "testArguments"?, "build"?: { "architectures"?: "universal" \| "arm" \| "intel", "extraArgs"?: [string] } }` | `tool`: the Homebrew formula. If `architectures` is missing, only arm64 is built, the same as `"arm"`. Homebrew refuses to install an arm64-only release on an Intel Mac, so set `"universal"` to ship both arm64 and x86_64. `"intel"` ships only x86_64. `extraArgs` are passed to `swift build`, here and in `install` and `local-release`. |
| `cask` | `{ "desc", "scheme", "token"?, "homepage"? }` | `cask`: the Homebrew cask and its Xcode scheme. `install` also uses `scheme`. `token` defaults to one made from the product name, and `homepage` to the public repository. |
| `appStore` | `{ "scheme" }` | `app`. `ship app --scheme` saves it. |
| `lastRelease` | `{ "version", "commit" }` | Written by nnex after a release. Don't edit it by hand. Its version is checked against the tags and the public repository. |

## Skills entries

- A plain string is a skill folder, relative to the repository root, that goes to the public `skillMarketplace`.
- An object `{ "path": "...", "marketplace": "public" | "private" }` chooses the marketplace. A `private` skill goes to `privateSkillMarketplace` and is pinned at a `<tool>-<version>` tag of the project's own repository, which must be private.
- `ship private tool` ignores that choice: every skill of a tool shipped through a private tap goes to `privateSkillMarketplace`, whether its entry is a plain path, `public` or `private`.
- `ship package` refuses `"marketplace": "private"`. It picks the marketplace from the repository's visibility, so use the plain path.

## AI skills

An AI skill is `{ "id", "prompt", "paths"? }`.

**Special ids**

| Id | What it does |
| --- | --- |
| `releaseNotes` | Writes the release notes. `{version}` in the prompt is replaced. |
| `whatsNew` | Writes the App Store What's New text (`ship app` only). |
| `publicReadme` | Writes the public release repository's README. |
| `releaseVersion` | Reserved. |

**Doc skills.** Any other id is a doc skill. It may change only the files or folders in `paths` that exist, and a doc skill with none of them is skipped.

**How the lists combine**
1. Start from the global `aiConfig.skills`. A project `ai.skills` entry with the same id replaces it.
2. Add the project-only skills.
3. Remove the ids in `ai.disabled`.
4. When `aiConfig.command` is set and `releaseNotes` isn't disabled, add a built-in release-notes skill.

## Global keys

| Key | Shape | Effect |
| --- | --- | --- |
| `releaseBranch` | string, required | The default release branch. |
| `aiConfig.command` | string | The program that runs AI skills, from the project root. `{prompt}` places the prompt; without it, the prompt is the last argument. It is required when AI skills exist and `--skip-docs` isn't passed. |
| `aiConfig.releaseVersionCommand` | string, default `claude -p` | Used by `--ai-version`. |
| `aiConfig.buildAndTestCommand` | string, default `claude -p` | Suggests build and test commands. |
| `aiConfig.formulaDescriptionCommand` | string, default `claude -p` | Suggests formula and cask descriptions. |
| `aiConfig.maxParallelAICalls` | integer ≥ 1 | The most doc-skill calls at once. With no value, there is no limit. |
| `aiConfig.skills` | array of AI skills | Global AI skills. |
| `tap` | `"<owner>/homebrew-<name>"` or `{ "repo", "localPath" }` | The Homebrew tap for formulas and casks. `ship` needs `localPath`. |
| `privateTap` | `"<owner>/homebrew-<name>"` | Your default private tap. `nnex init` offers it when a project ships through a private tap, and can save it the first time you choose one. No `ship` command reads it. To change it, edit it by hand. |
| `releaseReposPath` | folder path | Where local copies of public release repositories and private taps are kept, one subfolder each. |
| `license` | string such as `mit` | The license for newly created public repositories and taps. |
| `notaryProfile` | string | The notarytool keychain profile used by `ship cask`. |
| `developmentTeam` | team ID string | The team `install` signs a macOS app with when the project's own signing can't work on this Mac. Saved by `install` when a team is picked. Ignored when this Mac has no Apple Development certificate for it. |
| `appStoreConnect` | `{ "keyID", "issuerID" }` | The API key used by `ship app`. The key file is `~/.appstoreconnect/private_keys/AuthKey_<keyID>.p8`. |
| `skillMarketplace` | `{ "repo", "localPath" }` | The marketplace for public skills. Edited by hand. nnex clones it into `localPath` when that folder is missing. |
| `privateSkillMarketplace` | `{ "repo", "localPath" }` | The marketplace for private skills, for every skill of a tool shipped with `ship private tool`, and for `ship skill`. Edited by hand. |
| `completionSound` | `{ "enabled"?, "success"?, "failure"? }` | The defaults are `true`, `Hero` and `Basso`. A name without `/` is a system sound. Otherwise it is a file path, and `~/` is allowed. `nnex sound` sets `enabled`. |
| `releaseOpens`, `localUpdates`, `skillHosts` | as in the project config | The fallback when the project doesn't set them. |

## Precedence

| Setting | Resolution |
| --- | --- |
| `releaseBranch` | Project, then global. |
| `releaseOpens` | Project, then global, then all four pages. |
| `localUpdates.*` | Per key: project, then global, then `true`. |
| `skillHosts.codex` | Project, then global, then unset. |
| AI skills | Merged as described in **AI skills**. |
| AI commands, tap, marketplaces, `license`, `notaryProfile`, `developmentTeam`, `appStoreConnect`, `completionSound`, `releaseReposPath` | Global only. |
| `privateTap` | Global only. It's just a choice that `nnex init` offers. The tap chosen there is saved in the project as `privateShipping.tap`. |
| `privateShipping.notaryProfile` | Project, then the global `notaryProfile`. |
| `targets`, `installTargets`, `ignoredSkillFolders`, `privateShipping.tap` | Project only. `privateShipping.tap` never falls back to the global `tap` or `privateTap`. |

## Checks that stop the run

- **Missing files:** `No .nnex/nnex.json found in this project. Run 'nnex init' first.` and `No ~/.nnex/nnex.json found. Run 'nnex init' ...`.
- **Distribution, for `ship tool` and `cask`:**
  - The target has no `distribution` and the flags that would answer it weren't passed.
  - A section is missing: `has no 'distribution.formula' section`.
  - A flag differs from the config: `--formula-desc differs from 'distribution.formula.desc'`.
- **Malformed values:**
  - `tap` isn't in the form `<owner>/homebrew-<name>`, or has no `localPath`.
  - `github.repo` isn't `<owner>/<name>`.
- **Missing global values:** `releaseReposPath`, `license` (only when a new repository is needed), `notaryProfile`, `appStoreConnect`, a marketplace, or its `localPath`, when the command needs it.
- **AI:**
  - `aiConfig.command` is missing while AI skills exist, or its program isn't installed.
  - `maxParallelAICalls` is below 1.
- **Release record:** `lastRelease.version` isn't a version, or its commit isn't in the branch history.
- **Targets:**
  - Two targets share a name (`nnex init`).
  - More than one `skillPlugin` target (`ship skill`).
  - A skill path doesn't exist.

<!-- /format:config -->
