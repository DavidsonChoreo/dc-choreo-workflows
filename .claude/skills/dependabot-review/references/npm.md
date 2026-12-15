# Reviewing an npm bump

What this repo is, as far as npm is concerned: one lockfile at the root that Dependabot tracks; `save-exact` in
`.npmrc`, so every direct dependency is an exact version; `engines.node >=22`; `"type": "module"`; plain
JavaScript with `node --test`. All 7 direct dependencies are in `dependencies`. `test/fixtures/pages-app` has a
lockfile with no packages in it, which Dependabot does not track; a PR that touches it is NEEDS ATTENTION.

**`npm ci` runs lifecycle scripts here**, and mostly in other repositories' jobs: the three composite actions and
`assess.yml` install the root lockfile with `npm ci --omit=dev` wherever they are called. In `assess.yml` that
install runs in the step that holds `ANTHROPIC_API_KEY` and the reader app's token. So an install script in a new
version runs with those, and a compromised package also runs at `import` time inside every check.

Groups: `npm-security` (any security update), `npm-minor-patch` (minor and patch). A major arrives as its own PR.

Run `node .claude/skills/dependabot-review/scripts/lockfile-changes.mjs <N>` first. It diffs the lockfile at the
merge base against the head, lists declared changes, lists every lockfile entry that moved, and for each new
version asks the npm registry for publish time, publisher, provenance and the repository the attestation names,
install scripts, size, dependencies and engines, then asks OSV about the old and new versions. The flags at the
bottom are the starting list. The verdict is yours.

## Reading the registry facts

| Column or flag | Means | Weight |
|---|---|---|
| age < 7 d | Published this week. The cooldown skips transitives and security updates | NEEDS ATTENTION until it is 7 days old; give the date |
| publisher changed, absent from the maintainer list | A version published by an unknown account | NEEDS ATTENTION until explained (inspect the tarball) |
| publisher changed, is a current maintainer | Handover between co-maintainers | Note |
| publisher "GitHub Actions" with provenance | Trusted publishing from the project's CI. fastify moved `fast-uri` to it in 3.1.9 | Fine when the attested repository is the project's own; the script flags a mismatch |
| provenance lost | The old version had an attestation and the new one has none | NEEDS ATTENTION until explained |
| install script introduced | `preinstall`, `install` or `postinstall` appeared | **NEEDS ATTENTION until the tarball is read**: it runs in every caller's job |
| has install script (unchanged) | A package that already had one. The lockfile has none on 2026-12-15 (`grep -c hasInstallScript package-lock.json` is 0) | It runs in every caller's job; say which package |
| new dependencies in a minor or patch | A package gained dependencies without a major | Look each one up: `npm view <dep> time.created maintainers repository` |
| unpacked size x1.5 | The tarball grew a lot | Inspect: a bundled payload is the usual cause |
| resolved from <host> | A lockfile entry served from somewhere other than `registry.npmjs.org` | NEEDS ATTENTION, no exceptions |
| newer than dist-tag latest | `latest` points back at an older version | Find out why before merging |
| not in registry | The version was unpublished | NEEDS ATTENTION |
| OSV advisories on the new version | Known vulnerability | NEEDS ATTENTION |
| OSV advisories on the old version | The bump fixes something | List them |
| engines.node changed | The package declares a new Node range | Must still include 22 |

### Inspecting a tarball

Do it whenever the publisher changed and the new version has no provenance, an install script appeared,
dependencies were added in a minor or patch, the size grew 1.5 times, or a package is new to the tree with
maintainers that differ from the direct dependency that pulled it in. `npm pack` downloads without installing and
without running scripts. Each archive goes into its own empty directory under the scratchpad, and nothing from it
is ever executed.

```bash
mkdir -p "$S/old" "$S/new"
npm pack <pkg>@<old> --pack-destination "$S/old" --silent && tar -xzf "$S"/old/*.tgz -C "$S/old"
npm pack <pkg>@<new> --pack-destination "$S/new" --silent && tar -xzf "$S"/new/*.tgz -C "$S/new"
diff -rq "$S/old/package" "$S/new/package"
diff -r  "$S/old/package" "$S/new/package" | grep -E '^> ' | grep -nE 'https?://|child_process|process\.env|eval\(|atob\(|base64' | head -40
```

A file the project's repository does not have and its build does not explain, minified code where the old version
had none, or a network endpoint missing from the project's source: NEEDS ATTENTION, and say what you saw.

## Breaking changes

For a minor or patch, the `test` and `build-action` jobs are the broad test. Skim each package's release notes for
"breaking", "drop", "remove", "deprecat" and "default". For a major, read the release notes and map every breaking
item to a usage here, or state that no usage touches it:

```bash
grep -rnE "from ['\"]<pkg>|import\(['\"]<pkg>|resolve\(['\"]<pkg>" --include='*.js' checks assessor collector scripts test
npm view <pkg>@<new> engines peerDependencies exports --json      # against @<old>
```

Packages with their own rules here:

- **`ajv`** and **`ajv-formats`**: every schema check goes through them (`checks/passport.js`,
  `assessor/report.js`, `assessor/assess.js`), with draft 2020-12 imported as `ajv/dist/2020.js`. A removed
  subpath or a strict-mode change breaks the passport check for every app. `ajv` brings `fast-uri`.
- **`yaml`**: parses every `PASSPORT.yml`. The checks rely on `parseDocument` and on `linePos` in its errors
  for annotations.
- **`playwright-core`** and **`axe-core`**: the accessibility check drives the runner's own Chrome
  (`checks/cli.js`), and no browser is downloaded. A `playwright-core` version that drops support for the
  runner's Chrome, or an `axe-core` version that adds WCAG 2.1 A or AA rules, changes which hosted apps pass. The
  `build-action` job proves only that the sample site still passes. For an `axe-core` minor or major, list the
  new or changed rules from its release notes: a new rule can fail apps that passed yesterday.
- **`knip`**: run as `node_modules/.bin/knip --dependencies --reporter json`; `checks/cli.js` reads its JSON
  report. A changed report shape turns into a missing warning with no failure. Its `engines` must include Node 22.
- **`@anthropic-ai/sdk`**: `assessor/run.js` and `assessor/assess.js` use `client.beta.messages.stream`. No PR
  check calls the API, so tests prove the request's shape and nothing about the response. A major, or any 0.x
  minor, needs the "Needs a person" step in SKILL.md before `v1` moves.
