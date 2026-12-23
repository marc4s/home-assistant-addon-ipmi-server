# Add-on Release Workflow (Shared hassio-addons Pipeline)

This repository uses the Home Assistant (hassio-addons) shared workflows:

- CI: `.github/workflows/ci.yaml` → `hassio-addons/workflows/.github/workflows/addon-ci.yaml@main`
- Deploy: `.github/workflows/deploy.yaml` → `hassio-addons/workflows/.github/workflows/addon-deploy.yaml@main`

Deploy builds and pushes `ghcr.io/marc4s/ipmi-server/{arch}` for `amd64` and `aarch64` and creates the
multi-arch manifest. It needs a `DISPATCH_TOKEN` secret (personal access
token with `repo` scope) in this repo's Settings → Secrets and variables →
Actions. All three repository inputs point at this repo (single-repo
layout), so the publish jobs dispatch `update` events to this repo itself
rather than to separate `repository` / `repository-edge` / `repository-beta`
repos.

`ipmi-server/config.yaml` on `main` always carries `version: "dev"`: the shared
app linter (`community: true`) rejects any other value. The real version
comes from the GitHub release tag. `IpmiController::ADDON_VERSION` keeps the
last released semver.

---

## 1. Development

- Push to `main` (or open a PR). CI lints and builds both architectures
  without pushing.
- Successful CI on `main` triggers Deploy: images tagged `:edge` and
  `:<short-sha>`. Released tags are never overwritten.

## 2. Release

1. Move the `Unreleased` section in `ipmi-server/CHANGELOG.md` under
   `## X.Y.Z` and update `ADDON_VERSION` in
   `ipmi-server/rootfs/app/src/Controller/IpmiController.php`. Do not change
   `config.yaml` `version` from `"dev"`.
2. Commit and push to `main`.
3. Publish a GitHub release: tag `vX.Y.Z` (leading `v` — **no dot** after
   it: `v.2.7.10` makes the shared deploy strip only the `v` and build
   the invalid image tag `:.2.7.10`), title
   `home-assistant-addons vX.Y.Z`, description from the new CHANGELOG
   section. Leave "pre-release" unchecked for stable releases.
4. Deploy builds `:X.Y.Z` and `:stable` (`:beta` for pre-releases).

There is no post-release step.

## Known issue

The shared CI Shellcheck job checks the execline `services.d/*/finish`
scripts as bash and fails with parse errors. Until that is fixed upstream
or the finish scripts are converted (and s6 shutdown behaviour tested),
expect the Shellcheck job to be red. The `sync/upstream-2.7.10` branch
keeps the local CI, which ignores `finish`.
