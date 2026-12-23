# GitHub Actions: CI, Deploy and the `DISPATCH_TOKEN`

This repository uses the Home Assistant (hassio-addons) shared workflows:

| Workflow | File                            | What it does                                                                                                                                                                                                                                                                                                           |
| -------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CI       | `.github/workflows/ci.yaml`     | Calls `hassio-addons/workflows/.github/workflows/addon-ci.yaml@main`: app linter (`community: true`), Hadolint, JSON lint, Shellcheck, YAMLLint, Prettier, zizmor, and a build test for every architecture (`amd64`, `aarch64`). Runs on pushes, PRs and manual dispatch.                                              |
| Deploy   | `.github/workflows/deploy.yaml` | Calls `hassio-addons/workflows/.github/workflows/addon-deploy.yaml@main`: builds and pushes `ghcr.io/marc4s/ipmi-server/{arch}` and creates the multi-arch manifest. Runs after successful CI on `main` (tags `:edge` and `:<short-sha>`) and on GitHub releases (tags `:X.Y.Z` and `:stable`; pre-releases: `:beta`). |

The build and manifest jobs use the built-in `GITHUB_TOKEN`. Only the
`publish-edge` / `publish-beta` / `publish-stable` jobs use
`DISPATCH_TOKEN` (they send `repository_dispatch` events via
[peter-evans/repository-dispatch](https://github.com/peter-evans/repository-dispatch)).
All three repository inputs point at this repo (single-repo layout), so
those dispatches go to this repo itself and are harmless no-ops — but
the secret must still exist: a missing required secret makes the
reusable workflow fail validation before any job runs.

`ipmi-server/config.yaml` on `main` always carries `version: "dev"`
(the shared app linter rejects anything else). The real version comes
from the GitHub release tag. See `RELEASING.md`.

## 1. Create the PAT (fine-grained, recommended)

The token is shown **only once** — copy it before leaving the page.
Never paste it into chat, issues, or commits.

1. Click your avatar (top right) → **Settings** → **Developer settings**
   → **Personal access tokens** → **Fine-grained tokens** →
   **Generate new token**.
2. Fill in:
   - **Token name:** e.g. `hassio-addons dispatch`
   - **Expiration:** 90 days (set a reminder — an expired token breaks
     the publish jobs; the build jobs keep working)
   - **Resource owner:** `marc4s`
   - **Repository access:** _Only select repositories_ → check
     `home-assistant-addon-ipmi-server` **and**
     `home-assistant-addon-ipmi-server-native` (one token serves both)
   - **Permissions → Repository permissions → Contents:** **Read and
     write** (`Metadata: read` is selected automatically). Nothing else.
3. Click **Generate token** and copy the value.

### Classic PAT alternative

Avatar → **Settings** → **Developer settings** → **Personal access
tokens** → **Tokens (classic)** → **Generate new token (classic)**.
Check only the **`repo`** scope, generate, and copy. Broader than the
fine-grained option, but simpler.

## 2. Add the secret to each repository

The secret name must be exactly `DISPATCH_TOKEN` (uppercase). Do this
in **both** repositories:

- `https://github.com/marc4s/home-assistant-addon-ipmi-server/settings/secrets/actions`
- `https://github.com/marc4s/home-assistant-addon-ipmi-server-native/settings/secrets/actions`

Or, in each repo: **Settings** → **Secrets and variables** → **Actions**
→ **New repository secret** → Name: `DISPATCH_TOKEN`, Secret: paste the
token → **Add secret**.

Verify: under **Settings → Secrets and variables → Actions** each repo
lists `DISPATCH_TOKEN` (value masked).

## 3. Push and verify

Add the secrets **before** pushing `deploy.yaml` to `main`. Then:

1. Push a commit to `main` — CI runs first.
2. On CI success, Deploy runs and pushes `:edge` / `:<sha>` images to
   GHCR.
3. Publish a GitHub release (`vX.Y.Z`) to get `:X.Y.Z` / `:stable`.

## Troubleshooting

- **Workflow fails at validation / "Invalid secret"** — `DISPATCH_TOKEN`
  is missing in that repo, or the name is misspelled.
- **Publish jobs fail, build jobs pass** — token expired or revoked, or
  it lacks `Contents: read & write` on the target repo. Regenerate and
  re-add the secret in both repos.
- **Deploy does not run after a push** — Deploy triggers on
  `workflow_run` of CI on `main` only, and only when CI succeeded.
  Pushes to other branches run CI only.
- **Leaked token** — avatar → **Settings** → **Developer settings** →
  **Personal access tokens** → select it → **Revoke**, then generate a
  replacement and update the secret in both repos.
