# dc-choreo-workflows

Shared CI for Choreo, the app hosting platform run by Davidson College Technology & Innovation's Platform Engineering team. Every repository Choreo hosts runs the checks and the deploy workflow kept here, and the assessor that reviews an app at its publish request lives here too. The publish pipeline that drives it (the intake, the Kuali ready call and the stamp) is in the private [dc-choreo-factory](https://github.com/DavidsonChoreo/dc-choreo-factory).

This repository is public on purpose. GitHub runs a required workflow only on repositories whose visibility matches it, and Choreo's hosted repositories are public.

## Contents

| Path | What it is |
|---|---|
| `schemas/passport/v1.schema.json` | The passport: `PASSPORT.yml` at the root of every hosted repository, holding the owner's claims about the app |
| `schemas/report/v1.schema.json` | The assessor's report, which Information Security, College Communications and Platform Engineering each approve from |
| `examples/` | A valid example of each |
| `checks/passport.js` | The passport check: the schema, plus the rule that the business owner isn't an app owner |
| `checks/license.js` | A `LICENSE` file that matches the passport's `license`; Apache-2.0, MIT and BSD-3-Clause pass, others pass with a warning for review |
| `checks/tier.js` | The code matches the tier: no `server/` on Pages; on a container app, a Containerfile with digest-pinned base images, a non-root final user and a healthcheck |
| `checks/files.js` | `AGENTS.md`, `CLAUDE.md` and, in a container app that has one, the deploy stub match a released canonical copy, and `CODEOWNERS` gives them, `PASSPORT.yml` and `.github/workflows/` to `@DavidsonChoreo/platform-engineering` |
| `checks/secrets.js` | Explains a gitleaks scan of the full history: each secret, its file, line and first commit, never its value or author |
| `checks/audit.js` | Explains `npm audit`. Never fails: every vulnerable package warns, and the assessor gets a flag, medium for high and critical, low for the rest, so a person reviews it at the publish request (decision 40) |
| `checks/dependencies.js` | New dependencies exist on the registry (and warn when brand new), no workflow auto-merges, runtimes aren't past end of life (endoflife.date), and unused dependencies warn (knip) |
| `checks/code.js` | No plain `http://` calls and no CORS open to any website in source and config; and axe's WCAG 2.1 A and AA rules on the built pages, where any violation fails (pipeline.md decision 36) |
| `checks/workspace.js` | At the publish request only: the repository is in DavidsonChoreo, the PE team has write, and `product-owner-email` includes the passport's business owner. PE completes anything missing |
| `checks/indexing.js` | The built site matches the passport's `indexable`: noindex on every page (and the header on a container app) or a sitemap and robots.txt |
| `checks/cli.js` | Runs one check at an app's root: `node checks/cli.js <passport\|license\|tier\|files\|secrets\|build-plan\|audit\|indexing>`. Problems become error annotations, warnings become warning annotations, and both go in the job summary |
| `canonical/hashes.json` | The SHA-256 of every released version of `AGENTS.md`, `CLAUDE.md` and the deploy stub |
| `rubrics/security.yml` | What the assessor looks for: 19 items, each with the flag id it raises and the controls it judges. A test keeps every `flag` control covered |
| `rubrics/comms.yml` | What the assessor looks for on College Communications' behalf: 4 items from their Site Passport proposal, all medium |
| `assessor/` and `.github/workflows/assess.yml` | The assessor: runs every check, has Claude (`claude-opus-5-5`, effort low) judge the code, the whole history's documents and images, and screenshots of the built pages against the security and Comms rubrics, adds the app's open GitHub alerts, and assembles `report.json`, which must validate against the report schema. Called privately by dc-choreo-factory at the publish request |
| `control-map.yml` | How each of the 140 items in Information Security's review standard is met: by the platform, a check, an assessor flag, a builder attestation, or a pipeline step. The assessor starts the report's security section from it. Readable version: `docs/control-map.md` |
| `official-sites.yml` | The websites College Communications authorizes, which the overlap check compares new apps against. Schema in `schemas/official-sites/` |
| `collector/` | The inventory collector: one entry per Choreo app from its passport and custom properties, written daily to the `inventory` branch |
| `.github/workflows/inventory.yml` | Runs the collector daily and on demand |
| `canonical/CODEOWNERS` | PE's block of the `CODEOWNERS` the package writes into every app, at `.github/CODEOWNERS`: the passport, the governance files and `.github/workflows/` |
| `canonical/publish-request.yml` | The publish-request issue form the package writes into every app, at `.github/ISSUE_TEMPLATE/publish-request.yml`. dc-choreo-factory's intake reads it at `v1` to find each answer by its field id (`summary`, `audience`, `notes`), so those ids and the title are fixed and the wording is free. Not enforced by the files check |
| `actions/check/` | The file checks (passport, license, tier, files) as one composite action, so a run always uses the scripts from its own version |
| `actions/secrets/` | Installs gitleaks (pinned, checksum verified), scans the full history and explains what it finds |
| `actions/build/` | For every app: the dependency, runtime and code checks. For paved-road apps: `npm ci`, the audit, unused dependencies, `npm run build`, then indexing and accessibility (WCAG 2.1 AA) on the built site, in the runner's Chrome. Other stacks skip the build with a warning |
| `test/` | Tests for the checks, run with `npm test`, `test/fixtures/app`, a sample container app that passes the file checks, and `test/fixtures/pages-app`, a sample Pages site that builds and passes indexing |
| `.github/dependabot.yml` and `.claude/skills/dependabot-review/` | Dependabot's weekly updates for the pinned actions and the root lockfile, each held 7 days, and the skill that reviews one of its pull requests before a merge and before `v1` moves |
| `.github/workflows/checks.yml` | The reusable workflow every app calls. Each check is its own job |
| `.github/workflows/required.yml` | Calls `checks.yml` on pull requests. The `lifecycle: hosted` ruleset requires it |
| `.github/workflows/deploy.yml` | The reusable deploy workflow for container apps: builds the image and its SBOM on a standard runner, pushes from the hub runner, attests the SBOM to the image's digest, and points the app at that digest. Names come from the passport's `app`, except the container app's, `dc-<azure-name>-app`, which uses the repository's `azure-name` custom property (at most 18 characters, falling back to `app`); the registry from the organization's `CHOREO_REGISTRY` variable |

The remaining checks and rubrics arrive here as the build goes on.

## Published schemas

Each schema's `$id` is its address. A published version never changes, so these URLs are stable:

- Passport, version 1: `https://raw.githubusercontent.com/DavidsonChoreo/dc-choreo-workflows/main/schemas/passport/v1.schema.json`
- Report, version 1: `https://raw.githubusercontent.com/DavidsonChoreo/dc-choreo-workflows/main/schemas/report/v1.schema.json`
- Control map, version 1: `https://raw.githubusercontent.com/DavidsonChoreo/dc-choreo-workflows/main/schemas/control-map/v1.schema.json`
- Official sites, version 1: `https://raw.githubusercontent.com/DavidsonChoreo/dc-choreo-workflows/main/schemas/official-sites/v1.schema.json`

## The assessor

`assess` runs at the publish request, called by dc-choreo-factory's `publish-review` so the report and screenshots of a still-private app stay private (pipeline.md, decision 39). It can also run by hand here (Actions → assess → Run workflow, with the app's `owner/name`), but its artifacts are then public, so do that only for hosted apps or test apps. It runs every check against the app, saving each result, then sends the app's passport, check results and source to Claude with the security rubric and the control map. **Claude returns judgments only**: flags with file-and-line evidence, and a met or not-met decision for each `flag` control. Code then assembles `report.json`:

- `platform` controls are met, `check` controls follow the checks they name, `attested` ones are pending until the ready call, and `flag` ones take Claude's decision, or stay pending if it made none;
- security says block on a high flag or a failed check; a control Claude marks not met takes the severity of its highest flag (high blocks, medium or no flag asks for review, low stays in the report without holding the app up); a medium flag or a pending check asks for review; otherwise approve. PE says review until its rubric exists;
- the app's open CodeQL, Dependabot and secret-scanning alerts join the security flags, one per kind and severity (`alert-code-scanning`, `alert-dependabot`, `alert-secret-scanning`), medium at worst: critical and high (or a CodeQL error) as medium, the rest low (decisions 40 and 41); an open secret is always high (decision 35). Alerts it can't read, usual for a private repository, leave a low `alerts-unreadable` flag. The reader app needs read access to all three kinds of alert;
- the whole history goes public at the flip, so the assessor reads all of it: `assessor/history.js` lists documents, images, Office and data files from every commit and finds Social Security numbers, Davidson ID numbers (nine digits starting with 8 or 9), Davidson addresses beyond the passport's, private IPs and internal hostnames in every version of every text file. Those are leads Claude judges under `real-data-in-repository`. `assessor/documents.js` sends PDFs and images from any commit to Claude, converting Office files with LibreOffice, up to 100 pages, 20 images and 15 MB; anything left out, or that the API can't read, is named in a medium `documents-unread` flag for a person to open. The log shows counts only;
- College Communications' section follows its Site Passport proposal. Claude judges `rubrics/comms.yml` (College marks on an unbranded app, overlap with a site in `official-sites.yml`, competing with davidson.edu in search when indexable, content that doesn't match the stated audience); every Comms flag is medium and asks for review, never blocks. Code decides whether Comms reviews at all: public-branded always, campus-branded on the Pages tier, anything indexable or on a custom domain, and any Comms flag; otherwise their step auto-completes. At the publish request the accessibility check also saves a PNG of each page it loads (up to 8000 pixels tall), only when `CHOREO_SCREENSHOT_DIR` is set, which only `assess.yml` does; they're the run's `screenshots` artifact, linked from `sections.comms.screenshots`, and up to 10 go to Claude so the Comms rubric judges the rendered pages;
- the overall recommendation follows the report schema's rule, and the report must validate against the schema or nothing is written.

The model, `claude-opus-5-5` at effort `low`, is named once, in `assessor/assess.js`. The rubric and control map form a cached prompt prefix shared by every app on a tier. A safety decline falls back to another model server-side; if every model declines, the report says so and asks for a human review. The report is uploaded as the run's `report` artifact. It uses the `ANTHROPIC_API_KEY` organization secret (selected repositories: this one and dc-choreo-factory) and the reader app to check out private apps. A caller passes both as secrets. It checks out this repository by name at the caller's `workflows_ref` (`v1` by default; run by hand, its own commit) and uses the actions by local path, so the checks and the assessor are always one version.

## The app inventory

Every Choreo app, hosted or incubating, is listed on the `inventory` branch, regenerated daily:

- `inventory/index.json`: one line per app (name, repository, lifecycle, tier, department, business owner, purpose, and whether its passport is valid, invalid or missing). Hosted apps also list their app owners; incubating apps don't name their builders until the app is hosted, since they may be students who haven't published anything yet. Read it at `https://raw.githubusercontent.com/DavidsonChoreo/dc-choreo-workflows/inventory/inventory/index.json`.
- `inventory/<app>.json`: each app's entry. The full monthly snapshot adds more to these later (DavidsonCollege/platform-engineering#91).

Platform repositories, repositories with the `sandbox` topic, and archived repositories aren't apps and aren't listed. The collector reads the org with the `davidson-choreo-reader` GitHub App (read-only: contents, metadata, custom properties, and code scanning, Dependabot and secret scanning alerts for the assessor), whose ID is the `CHOREO_READER_APP_ID` variable and whose key is the `CHOREO_READER_PRIVATE_KEY` secret. It writes with the workflow's own token, so the inventory lives on its own branch and `main` keeps its pull-request rule.

## When the checks run

Incubating apps are private, and their builders have full autonomy: nothing runs in an incubating repository. The checks run at two points:

- **The publish request.** A builder opens a "Publish request" issue in their app's repository (the form is `canonical/publish-request.yml`). dc-choreo-factory's hourly intake runs `assess.yml` from here against the private repository, in a private run, and answers on the issue (decisions 39 and 44). This is where the real scrutiny starts.
- **Every pull request on a hosted app.** The `lifecycle: hosted` ruleset requires `required.yml`, which calls `checks.yml`. Merges into `main` need the checks to pass, and a builder can't remove a required workflow.

## Versions

Apps call `@v1`, a tag that moves forward with each compatible release, so fixes reach every app without anyone editing their repository. A change that would break apps ships as `@v2`. The workflows inside this repository also reference `@v1`, so a change to an action takes effect for apps when `v1` moves, not when it merges. dc-choreo-factory calls `assess.yml@v1` and reads the publish-request form at `v1` too.

The `hosted-apps` ruleset names `required.yml` by commit SHA, not by tag: a required workflow named by tag never starts. So when a merge changes `required.yml`, the ruleset is pointed at the new commit as well as `v1` being moved.


## Working with the schemas

- **Dates are quoted strings.** YAML reads an unquoted `2026-10-12` as a date object, which fails the schema. Write `created: "2026-10-12"`.
- **The fields Information Security and College Communications care about** are listed in the passport schema's `x-ready-call-fields`. They once re-ran the ready call; since decision 42 a change to any passport field after go-live needs Platform Engineering's approval on its pull request instead. A validator in strict mode, such as Ajv, needs that keyword allowed.
- **One passport rule lives outside the schema.** The business owner can't also be an app owner. JSON Schema can't compare two fields, so the passport check (`checks/passport.js`) enforces it.
- **The passport hash** in a report is the SHA-256 of `PASSPORT.yml`'s bytes.
- **Control IDs** in a report's security section are item numbers from Information Security's review standard, such as `4.3` for server-side authorization or `5.1.4` for testing that a lower role can't act as a higher one. Platform Engineering numbers the items in its copy of the standard.

## Canonical governance files

`AGENTS.md` and `CLAUDE.md` belong to Platform Engineering, and every app carries a copy written by the package. An app passes when its copy matches **any** released version, so apps scaffolded with an older package still pass until they update.

Hosted container apps also carry the deploy stub at `.github/workflows/deploy.yml`, checked the same way against its hashes. Builders merge their own pull requests once the checks pass (decision 25), so this check is what keeps every deploy going through the reviewed workflow here. The package writes no stub, since the `restrict-workflow-files` ruleset refuses workflow files from a builder in a private repository; Platform Engineering adds it in the deploy pull request at go-live, from the canonical copy in the `davidson-dev-ops` skill in DavidsonCollege/choreo-hosting-monorepo (DavidsonCollege/platform-engineering#134). So a container app without the stub passes, and an edited one fails. A Pages site has no stub and isn't checked for one.

`CODEOWNERS` is checked by what it says, not by hash, so builders can add owners for their own files. The check reads the **last** line matching each governed file, since that's the line GitHub applies, and fails when it leaves out the PE team. The same goes for `.github/workflows/`, and for any later line naming a workflow inside it: on a hosted, public app any workflow on `main` can sign in as the deploy identity, so every workflow change waits for PE. The team needs write access to the repository for GitHub to honor it; repository creation grants it.

When a package release changes any of these files, its release adds an entry to `canonical/hashes.json` in a pull request here, with the file's SHA-256 after converting line endings to `\n` and a `from` naming the release. A change to the deploy stub's canonical copy, in the hosting monorepo, adds its new hash here first, merged with `v1` moved, and only then changes the template. `hashOf` in `checks/files.js` computes it.

## Working on the checks

Node 22 or later. `npm ci`, then `npm test`. Dependencies are pinned to exact versions, and CI runs the tests on every pull request.

Check messages are read by builders, most of them not developers. Each one names the field, says what's wrong, and says how to fix it, in plain words. Raw validator output never reaches a builder.

## Changes

Every change needs a pull request and an approving review. A new schema version gets a new file, and a published version never changes.
