# Reviewing a GitHub Actions bump

Every third-party `uses:` line here is pinned to a 40-character SHA with a `# vX.Y.Z` comment. Dependabot moves the
SHA and the comment together. The only tag references are this repository's own (`@v1`), which Dependabot ignores.

Run `node .claude/skills/dependabot-review/scripts/actions-changes.mjs <N> --fleet-dir ~/Sites` first. To look at
one bump with no PR, against `main`: `--pin <action>@<old-sha>:<old-ver>..<new-sha>:<new-ver>`.

## Call sites: read the ones other repositories run first

The script lists every call site in `.github/workflows` and in each `actions/*/action.yml`, each marked:

- `composite action: runs inside callers' jobs`: `actions/build`, `actions/check`, `actions/secrets`. Every hosted
  app's pull requests run these.
- `reusable workflow: other repositories call it`: `checks.yml`, `deploy.yml`, `assess.yml`.
- `this repository only`: `test.yml` and `inventory.yml`. `required.yml` and `runner-canary.yml` use no
  third-party action.

A bump that reaches the first two kinds runs with other repositories' tokens once `v1` moves. For those, do the
hostname comparison below whatever the trust tier, and name in the report which callers pick it up.

| Action | Where | What it holds there |
|---|---|---|
| `actions/checkout` | every workflow | the job's token; in `assess.yml`, the reader app's token for a private app |
| `actions/setup-node` | `test.yml`, `inventory.yml`, the three composite actions | the job's token |
| `actions/create-github-app-token` | `assess.yml`, `inventory.yml` | the reader app's private key |
| `actions/upload-artifact` | `assess.yml`, `deploy.yml` | the report and screenshots; the image and its SBOM |
| `actions/download-artifact` | `deploy.yml` (`push` on `dc-choreo-vnet`, `sbom`) | the image about to be pushed |
| `azure/login` | `deploy.yml` (`push` on `dc-choreo-vnet`, `deploy`) | the app's deploy identity, through `id-token: write` |
| `actions/attest-sbom` | `deploy.yml` (`sbom`) | `id-token: write` and `attestations: write` |

Recount with `grep -rhoE 'uses: [^ ]+@[0-9a-f]{40}' .github actions | sort | uniq -c`.

## What the script output means

**Tag -> SHA "matches".** The release tag resolves, through an annotated tag if there is one, to exactly the
pinned commit. "MISMATCH" means the tag moved after Dependabot opened the PR, or the SHA is not the release:
NEEDS ATTENTION, and read the tag's history (`gh api repos/<o>/<r>/git/ref/tags/<tag>`).

**Release age.** Under 7 days is NEEDS ATTENTION (SKILL.md, the seven-day rule). Where the script prints
"no release", use the commit date and say so. A commit dated after its release was published is flagged too.

**On default branch.** A "no" is a note. `azure/login` and some `actions/*` release from a `releases/*` branch.
Confirm the SHA is on one: `gh api repos/<o>/<r>/compare/<branch>...<sha> --jq .status` is `behind` or
`identical`.

**Contract diff.** The decisive check. If the input set is unchanged and nothing this repo passes was removed,
renamed or made required, the workflows cannot break on inputs; say so in those words. Weigh:

- an input we pass that was removed or renamed, an input now required that we do not pass, or an output we read
  that disappeared (`steps.reader.outputs.token`, `steps.screenshots.outputs.artifact-url`): NEEDS ATTENTION;
- a changed default for an input we leave unset: read what it does. `actions/checkout` `persist-credentials` and
  `actions/upload-artifact` `overwrite` are the usual ones;
- `runs.using` moved: the hosted runners follow GitHub, but nothing on a PR proves the new runtime on
  `dc-choreo-vnet`; say so;
- `runs.pre` or `runs.post` appearing: new code runs before or after the step; read it.

**Compare file list.** A `dist/` change with a `src/` change is normal. A `dist/` change with only `package.json`
and the lockfile moving is a dependency rebuild; look at what moved. A `dist/` change with no source and no
package change is the flag that matters.

Compare the set of hostnames in the built files, and confirm a pattern hit is new before calling it new. Do this
when that flag fires, when the action handles a secret (`create-github-app-token`, `azure/login`, `attest-sbom`),
and for every bump that reaches a composite action or a reusable workflow:

```bash
mkdir -p "$S/old" "$S/new"
for f in $(gh api repos/<o>/<r>/compare/<old>...<new> --jq '.files[] | select(.filename|startswith("dist/")) | .filename'); do
  mkdir -p "$S/old/$(dirname "$f")" "$S/new/$(dirname "$f")"
  gh api -H 'Accept: application/vnd.github.raw+json' "repos/<o>/<r>/contents/$f?ref=<old>" > "$S/old/$f"
  gh api -H 'Accept: application/vnd.github.raw+json' "repos/<o>/<r>/contents/$f?ref=<new>" > "$S/new/$f"
done
hosts() { grep -rhoE 'https?://[A-Za-z0-9._-]+' "$1" | sort -u; }
comm -13 <(hosts "$S/old") <(hosts "$S/new")        # hostnames only the new files have
```

A hostname the new files have and the old did not, which the release notes do not explain, is NEEDS ATTENTION.
Never execute anything you downloaded; read it.

## Majors

The `actions` group puts a major in the same PR as patches. For each major, say in one line why it was cut, from
the release notes the script prints. Check:

- `actions/upload-artifact` and `actions/download-artifact` must stay on one artifact API generation: `deploy.yml`
  uploads the image in `build` and downloads it in `push`.
- `azure/login`: the inputs we pass (`client-id`, `tenant-id`, `subscription-id`) still exist, `auth-type` still
  defaults to `SERVICE_PRINCIPAL`, and that sign-in still uses OIDC when no secret is passed.
- `actions/attest-sbom`: `subject-name`, `subject-digest` and `sbom-path` still exist.
- `test/deploy-workflow.test.js` reads `deploy.yml`; the `test` job fails if a bump breaks what it asserts.

## Trust tier

`actions/*` is GitHub-owned and `azure/*` is a verified creator. The organization's Actions policy allows only
those two tiers (`gh api repos/{owner}/{repo}/actions/permissions/selected-actions`). Anything else in a PR is
NEEDS ATTENTION: a workflow drifted.

## Fleet

Information only. The script lists how the repos under `--fleet-dir` pin the same action. A sibling on the new pin
is evidence only if a green run there carried it, on the same kind of runner:

```bash
gh run list -R <owner>/<repo> -L 5 --json workflowName,conclusion,headSha,createdAt,url
gh api "repos/<owner>/<repo>/contents/.github/workflows/<file>?ref=<headSha>" --jq .content | base64 -d | grep -n '<owner>/<action>@'
```

The other Choreo repositories and every hosted app call this repository at `v1`, so for the composite actions and
the reusable workflows this repository is the fleet's source: a pin proven here is what they all run.
