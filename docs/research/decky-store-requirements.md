# Decky Plugin Store: submission and review requirements

Research for issue #2: what does a plugin need to be accepted on the Decky Plugin Store, and where does Missables Tracker v0.1.0 fall short?

Researched 2026-12-08 against primary sources in the SteamDeckHomebrew GitHub org, read through the GitHub API. Wiki pages are cited by their rendered URL; their source lives in [SteamDeckHomebrew/wiki](https://github.com/SteamDeckHomebrew/wiki).

## TL;DR

- **How to submit:** fork [decky-plugin-database](https://github.com/SteamDeckHomebrew/decky-plugin-database). Add this repo as a git submodule under `plugins/<name>`, pinned to the release commit. Open a PR using the `plugin_addition.md` template. CI builds the plugin with the Decky CLI and publishes it to the testing store. A third party has to test it on SteamOS, and then a Loader team member approves and merges. The merge uploads it to the main store.
- **Hard requirements:**
  - The repo is public, with no obfuscated code and no black-box binaries.
  - There is a `LICENSE`/`LICENSE.md` file: your licence on top, the template's original licence kept below it.
  - `plugin.json` has `name`, `author`, `flags`, and `publish.{tags,description,image}`, and the image URL resolves.
  - The `package.json` version is bumped for each release.
  - `pnpm-lock.yaml` is on lockfileVersion 9.0 and installs with `--frozen-lockfile`.
  - Unused template leftovers (`backend/`, `assets/`, `defaults/defaults.txt`) are removed.
  - The PR template is filled in honestly, including "Generative AI was NOT used to write a majority of the code".
- **Third-party content:** there is **no written policy** on bundling guide text written by someone else. The rules that do apply are licensing ones:
  - "I have abided by the licenses…" is a required checkbox.
  - Copyright infringement is a listed ground for removal.
  - The team has rejected a plugin over licensing.
  - Steam's Subscriber Agreement licenses user content to Valve, not to third parties.
- **Biggest gaps for this repo:**
  1. The guide text from Abyss is bundled with no recorded permission or licence.
  2. The store's AI policy is a direct risk, given the agent-driven workflow and a history of a single "first version" commit.
  3. The template `backend/` (a hello-world C program) is still present. It would make CI treat this as a custom-backend plugin, which requires testing on the SteamOS Preview channel.
  4. `LICENSE` is the unmodified template licence ("Hypothetical Plugin Developer").
  5. Smaller items: unused `assets/` and `defaults/`, a stale store description, and a wrong `repository.url`.

## 1. Submission process

Sources:

- decky-plugin-database [README](https://github.com/SteamDeckHomebrew/decky-plugin-database/blob/main/README.md)
- Wiki [Submitting Plugins](https://wiki.deckbrew.xyz/en/plugin-dev/submitting-plugins) (page dated 2025-11-27)
- Wiki [Review and Testing Process](https://wiki.deckbrew.xyz/en/plugin-dev/review-and-testing) (dated 2024-10-13)

1. The store lives at `plugins.deckbrew.xyz`. Plugins under review appear on `testing.deckbrew.xyz`. A Loader team member has to approve every store plugin. (Submitting Plugins)
2. Fork `SteamDeckHomebrew/decky-plugin-database`, then add a submodule under `plugins/` that points at the commit you want to ship. Existing entries use an HTTPS GitHub URL, e.g. `path = plugins/decky-ssh`, `url = https://github.com/....git` ([.gitmodules](https://github.com/SteamDeckHomebrew/decky-plugin-database/blob/main/.gitmodules)). The README names PR [#189](https://github.com/SteamDeckHomebrew/decky-plugin-database/pull/189) as an example and says "Don't forget to bump your version number in package.json."
3. Open the PR with the right sub-template. The default [pull_request_template.md](https://github.com/SteamDeckHomebrew/decky-plugin-database/blob/main/.github/pull_request_template.md) is only a picker that links to `plugin_addition.md`, `plugin_update.md`, `plugin_transfer.md`, `plugin_removal.md` and `other.md`. It warns that not following a template "MAY RESULT IN YOUR PR BEING DENIED FOR SUSPECTED AI USAGE".
4. CI runs [build-plugins.yml](https://github.com/SteamDeckHomebrew/decky-plugin-database/blob/main/.github/workflows/build-plugins.yml) on `pull_request_target`:
   - It checks out the changed submodule and appends the PR's short SHA to `package.json` `version`.
   - It runs `decky plugin build` (Decky CLI 0.0.7).
   - It uploads the zip to the testing store, sending `plugin.json` `name`, `author`, `publish.description`, `publish.tags` and `publish.image`, plus `package.json` `version`.
   - A broken `publish.image` URL fails the upload ("Submitted screenshot URL does not exist or is broken").
   - A `dnu` tag in `publish.tags` blocks the upload.
   - On merge to `main`, the same workflow uploads to the main store.
5. A third party has to test the plugin. Which channel depends on the backend type (see section 4).
6. Updates follow the same process: move the submodule to a newer commit and bump the version. The README gives step-by-step git commands.
7. The process has a deadline. If a plugin on the testing store shows "no forward momentum" on testing, the team may close the PR after 2 weeks, and expects to close it at about 3 weeks. (Review and Testing Process)

## 2. Required repo layout and metadata

### What CI actually builds

The Decky CLI defines the real contract: [src/plugin.rs](https://github.com/SteamDeckHomebrew/cli/blob/main/src/plugin.rs) and [src/cli/plugin/build.rs](https://github.com/SteamDeckHomebrew/cli/blob/main/src/cli/plugin/build.rs). The builder image is described in [builder/Dockerfile](https://github.com/SteamDeckHomebrew/decky-plugin-database/blob/main/builder/Dockerfile) and [builder/entrypoint.sh](https://github.com/SteamDeckHomebrew/decky-plugin-database/blob/main/builder/entrypoint.sh).

- **Required files:**
  - `package.json` and `plugin.json` must exist.
  - `plugin.json` must deserialize to `{ name: string, author: string, flags: string[] }`.
- **Custom backend detection:**
  - If a `backend/` directory exists, the CLI treats the plugin as having a custom backend.
  - It then requires `backend/Dockerfile`, builds it, and puts the output into `bin/`.
  - With `backend/` but no Dockerfile, the build fails with "If not, remove the `backend` directory".
- **Frontend build:**
  - Runs in `node:26-alpine` (musl): `pnpm i --frozen-lockfile`, then `pnpm run build`.
  - The template therefore lists `@rollup/rollup-linux-x64-musl` as a devDependency ([template package.json](https://github.com/SteamDeckHomebrew/decky-plugin-template/blob/main/package.json)).
  - The wiki requires `pnpm-lock.yaml` to be on `lockfileVersion: 9.0`.
- **What goes in the zip:**
  - Files: `LICENSE`, `main.py`, `package.json`, `plugin.json`, `README.md`, and any other top-level `*.py`.
  - Folders: `dist/` (required), and `bin/`, `defaults/`, `py_modules/` if present.
  - The contents of `defaults/` are copied flat into the plugin root.
  - `assets/` is **not** packaged.
- **Remote binaries:** these are declared in `package.json` as `remote_binary` entries (`url`, `sha256hash`, `name`), and reviewers check them.

### `plugin.json`

This follows the [template](https://github.com/SteamDeckHomebrew/decky-plugin-template/blob/main/plugin.json) and how CI reads the file:

| Field | Used by | Notes |
| --- | --- | --- |
| `name` | CLI, store | Display name shown in the store |
| `author` | CLI, store | |
| `flags` | CLI, loader | e.g. `_root`, `debug`; can be empty |
| `api_version` | loader | The template uses `1` (new `@decky/api`) |
| `publish.tags` | store | `dnu` = do not upload |
| `publish.description` | store | Store listing text |
| `publish.image` | store | Must be a reachable URL |

### `package.json`

- Needs a `version`, which CI reads and must be bumped for each update.
- The `name` must conform to npm naming. (Review step 2)
- Dependencies are subject to review.
- `remote_binary` / `remote_binary_bundling` are optional.

### Licence

- "All plugins submitted must include a license, provided as either `LICENSE` or `LICENSE.MD`." (Submitting Plugins)
- If the plugin is based on the template, "copy your desired license to the top of the original LICENSE file … The original license must be included as per the terms of the template's license and is required for distribution on the store." (Submitting Plugins; also stated in the [template README](https://github.com/SteamDeckHomebrew/decky-plugin-template/blob/main/README.md))
- The PR checklist includes "I have abided by the licenses of the libraries I am utilizing, including attaching license notices where appropriate."
- The team enforces this. In the closing comment on [decky-plugin-database#1020](https://github.com/SteamDeckHomebrew/decky-plugin-database/pull/1020), licensing was one of three rejection reasons (GPLv3 code reused under a BSD-3 licence).

## 3. Review checklist

This is a summary of the reviewer steps on [Review and Testing Process](https://wiki.deckbrew.xyz/en/plugin-dev/review-and-testing):

1. The submodule is in `.gitmodules` and `plugins/<name>` exists.
2. `remote_binary` use in `package.json` is legitimate, the npm dependencies are acceptable, and the package name is npm-valid.
3. `pnpm-lock.yaml` has `lockfileVersion: 9.0`.
4. A pass over the code for remote code, external resources and malicious or harmful behaviour.
5. Any URLs found are followed and analysed.
6. Config files the plugin needs must live in `defaults/`.
7. Unused `backend/`, `assets/` or `defaults/` directories must be removed. Specifically:
   - `assets/` stays only if `icon.png` is used.
   - A `defaults/` that contains only `defaults.txt` must be deleted.
   - An unused `backend/` "is to be deleted no matter what".
8. Feedback is posted on the PR.

Developer checklist from [plugin_addition.md](https://github.com/SteamDeckHomebrew/decky-plugin-database/blob/main/.github/PULL_REQUEST_TEMPLATE/plugin_addition.md):

- I am the original author or an authorized maintainer.
- I have abided by library licences, with notices attached.
- **Generative AI was NOT used to write a majority of the code.** This was added in PR [#1025](https://github.com/SteamDeckHomebrew/decky-plugin-database/pull/1025), merged 2026-04-10.
- Verified working on the Stable and Beta channels of SteamOS.
- Unique, or offers more or alternative functionality than an existing plugin. The summary must explain how it differs.
- Backend questions (Yes/No): a custom non-Python backend; third-party FOSS without statically linked dependencies; a custom static binary.
- Optional but prioritised: test two other plugin PRs and link the reports.
- Testing box: "Tested by a third party" on Stable/Beta (Python and React plugins) or on Preview (custom backend).

Other grounds for rejection:

- **AI / LLMs:**
  - "We do not accept any plugin that uses any LLM based code … Any LLM focused plugins will be rejected outright" ([Submitting Plugins](https://wiki.deckbrew.xyz/en/plugin-dev/submitting-plugins)).
  - "Excessive use of generative AI to develop the plugin" is a listed reason for denial ([Plugin Safety](https://wiki.deckbrew.xyz/en/user-guide/plugin-safety)).
  - In #1020 the team said it reviews commit history for AI use, and that it is "not very comfortable hosting projects without a transparent Git history".
  - The same comment raised whether AI-generated code can be validly copyrighted and licensed at all.
- **No private repos, no black-box binaries, no deliberate obfuscation.** Minified JS is judged case by case. (Submitting Plugins)
- **Other denial reasons:** self-updaters, hijacking controller inputs, and code that could delete or corrupt data (Plugin Safety).
- **Monetization:** paid core features are likely to be denied (Submitting Plugins).
- **Links:** no links to keyshops (Submitting Plugins).
- **Cosmetic issues:** these "will be asked to be fixed" before approval (Review and Testing Process).

## 4. Testing channel depends on the backend

From Review and Testing Process and Submitting Plugins:

- **A:** a custom backend, or pre-built binaries with dynamic dependencies, must be tested on **SteamOS Preview**.
- **B:** a Python backend with a React (`@decky/ui`) frontend must be tested on the latest **Stable or Beta**.

The README adds: "If your plugin does not meet any of the criteria for utilizing a custom backend, then it only requires testing against Stable and Beta."

## 5. Policy on bundling third-party content (e.g. guide text)

- **No written policy.** Nothing in the current wiki pages, the database README or the PR templates addresses bundling content written by someone else (guides, walkthroughs, databases). I searched every non-legacy wiki page for copyright, credit, attribution and third-party wording.
- **Rules that still apply:**
  - **Licence compliance.** The "abided by the licenses" checkbox covers the plugin as a whole, and #1020 shows reviewers act on copyright and licensing problems.
  - **Removal.** The [plugin_removal.md](https://github.com/SteamDeckHomebrew/decky-plugin-database/blob/main/.github/PULL_REQUEST_TEMPLATE/plugin_removal.md) template lets people who are *not* the maintainer request removal for "copyright infringement". A listed plugin that bundles a guide author's text without permission could therefore be pulled on that author's complaint.
  - **The ethos of the store.** The AI section justifies itself on not using "the work of human beings without proper credit, permission and or compensation". That is about LLMs, but a reviewer may well apply the same reasoning to scraped guide text.
- **Steam's terms do not give us a licence to the guide.**
  - Under the [Steam Subscriber Agreement](https://store.steampowered.com/subscriber_agreement/) §6.A, user-generated content is licensed to *Valve and its affiliates* only.
  - §2.G forbids reproducing or distributing Content and Services without Valve's consent.
  - Copyright in a Steam guide therefore stays with its author (Abyss), and we have no licence to redistribute it.
  - This is an interpretation, not legal advice.
- **Implication:** the realistic path to acceptance is to get **written permission from Abyss** and record it in the repo (e.g. a `NOTICE` or `CONTENT-LICENSE` file stating the terms and linking the guides). The README's "All credit belongs to the original author" is attribution, not permission. Otherwise, switch to content we can licence (our own writing, or openly licensed sources).

## 6. Gap analysis: this repo at 630177a

| # | Requirement | Current state | Gap / action |
| --- | --- | --- | --- |
| 1 | Licence for bundled third-party content | `src/data/games/*.json` (~600 KB) and `scripts/*-guide-source.md` (~170 KB) reproduce three Steam guides by Abyss. The README credits him, but no permission is recorded, and the BSD-3 `LICENSE` implicitly covers the guide text. | **Blocker.** Get and record permission from Abyss. Add a notice that excludes the guide content from the BSD-3 licence. Consider dropping the raw `*-guide-source.md` scrapes from the repo. |
| 2 | Gen-AI policy ("NOT used to write a majority of the code"); transparent git history | The repo contains `CLAUDE.md` and `docs/agents/` (an agent-driven workflow). History is two commits: `c6c70eb first version` and `630177a Add agent skills config`. | **Blocker-level risk.** The maintainer has to be able to tick that box truthfully. If AI wrote most of the code, the store will reject it, and the AI-generated PR text in #1020 was itself flagged. Future commits should be granular and human-authored. |
| 3 | Unused `backend/` must be deleted; a `backend/` dir triggers a custom-backend build | `backend/` holds the template's hello-world `main.c`, `Makefile`, `Dockerfile` and `entrypoint.sh`. The plugin only uses `main.py`. | Delete `backend/`. Otherwise CI builds and ships a useless `bin/hello`, the backend checklist answers get muddled, and reviewers will ask for its removal. |
| 4 | `LICENSE`: own licence on top, template licence below | `LICENSE` is the unmodified template file: "Copyright (c) 2024, Hypothetical Plugin Developer". GitHub detects it as "Other". | Put the project's own copyright and licence on top and keep the Steam Deck Homebrew template licence beneath it. |
| 5 | Unused `assets/` must be removed unless `icon.png` is used | `assets/logo.png` (200x200) is not referenced from `src/` and is not packaged by the CLI. | Delete `assets/`, or rename and use it as intended. |
| 6 | `defaults/` holding only template text must be removed | `defaults/defaults.txt` (template boilerplate) and `defaults/games/README.txt`. The CLI flattens these into the plugin root (`defaults.txt`, `games/README.txt`). | Delete `defaults/`. Game data is compiled into `dist/index.js`. |
| 7 | `publish.description` should be accurate (cosmetic issues get flagged) | It says "Bundled Final Fantasy IX guide data", but FFVII, FFIX and FFX are bundled. `publish.image` is the FFIX Steam header (the URL returns 200). | Update the description. Consider a plugin screenshot instead of a single game's Square Enix header art. |
| 8 | `package.json` metadata | `repository.url` points to `github.com/humberto/...`, but the real repo is `hbfelizzola/missables_steam_companion`. There are no `bugs` or `homepage` fields, `author` has no contact, and version `0.1.0` needs a bump for each store update. | Fix the URL and add `bugs`/`homepage`. Bump the version per release. |
| 9 | Builds in CI (Alpine, `pnpm i --frozen-lockfile`, lockfile 9.0) | `lockfileVersion: '9.0'`. `pnpm install --frozen-lockfile --lockfile-only` passes locally with pnpm 9.15.9. The lockfile includes `@rollup/rollup-linux-x64-musl` transitively, but `package.json` does not list it directly the way the current template does. | Probably fine. Confirm with a local `decky plugin build` (needs Docker). Optionally add the musl devDependency to match the template. |
| 10 | Remote code / external resources reviewed | `src/data/games/index.ts` loads game art from `cdn.cloudflare.steamstatic.com`. The guide JSON links to `steamcommunity.com`. There is no remote code. | Low risk. Mention the Steam CDN images in the PR summary. |
| 11 | Uniqueness | Of the 129 store plugins, none is a missables or guide checklist. The nearest is `deck-progress-tracker`, which tracks completion status from playtime and HowLongToBeat. | Explain the difference in the PR summary. |
| 12 | Third-party test on Stable/Beta | Not done. Testing on Stable/Beta is enough only once `backend/` is removed. | Line up a tester. Optionally test two other PRs to get prioritised. |
| 13 | Custom `scripts/package-plugin.sh` | It copies `assets/` and `defaults/` as-is, which differs from the CLI layout (`assets/` not shipped, `defaults/` flattened). | Not a store requirement. Consider building with the Decky CLI so local zips match the store's. |

## Sources

- https://github.com/SteamDeckHomebrew/decky-plugin-database (README, `.gitmodules`, `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/plugin_addition.md`, `plugin_removal.md`, `.github/workflows/build-plugins.yml`, `builder/Dockerfile`, `builder/entrypoint.sh`)
- https://wiki.deckbrew.xyz/en/plugin-dev/submitting-plugins
- https://wiki.deckbrew.xyz/en/plugin-dev/review-and-testing
- https://wiki.deckbrew.xyz/en/user-guide/plugin-safety
- https://github.com/SteamDeckHomebrew/decky-plugin-template (README, `plugin.json`, `package.json`, `LICENSE`)
- https://github.com/SteamDeckHomebrew/cli (`src/plugin.rs`, `src/cli/plugin/build.rs`)
- https://github.com/SteamDeckHomebrew/decky-plugin-database/pull/1020 (rejection: AI use, licensing, transparent history)
- https://github.com/SteamDeckHomebrew/decky-plugin-database/pull/1025 (gen-AI checkbox added)
- https://github.com/SteamDeckHomebrew/decky-plugin-database/pull/1005 (deck-progress-tracker, accepted example of a filled-in template)
- https://store.steampowered.com/subscriber_agreement/ (§2.G, §6.A)
