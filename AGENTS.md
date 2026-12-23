# AGENTS.md

Guidance for AI agents working in this repository.

## Project overview

Home Assistant add-on repository that ships an **IPMItool HTTP server**. The server wraps `ipmitool`, exposes JSON endpoints, and is consumed by the companion integration [home-assistant-ipmi](https://github.com/ateodorescu/home-assistant-ipmi).

Fork of [ateodorescu/home-assistant-addons](https://github.com/ateodorescu/home-assistant-addons) at `v2.7.10`, synced via `upstream`. This fork ships only the Home Assistant add-on — no standalone image.

| Path           | Purpose                                                           |
| -------------- | ----------------------------------------------------------------- |
| `ipmi-server/` | Home Assistant add-on (hassio-addons base 21, s6, nginx, PHP-FPM) |

Published image:

- Add-on: `ghcr.io/marc4s/ipmi-server/{arch}`

`ipmitool` is built from source in the add-on `Dockerfile` (upstream 1.8.19, IANA patch, `lanplus` verified at build time). Do not switch this fork to the Alpine `ipmitool` package — that variant lives in the separate `home-assistant-addon-ipmi-server-native` repo.

## Backward compatibility (mandatory)

**Never break backward compatibility.** This is a hard rule, not a preference. The add-on JSON API is consumed by older [home-assistant-ipmi](https://github.com/ateodorescu/home-assistant-ipmi) releases, Ingress `/ui`, and any client already polling `GET /` and `GET /sensors`. A new add-on version must keep working with those existing clients. Do not require a matching integration upgrade for previously working sensors, power controls, or device info.

Compatibility means **behavior**, not only key names:

- Keep existing routes, query params, and JSON keys (`success`, `message`/`output`, `device`, `sensors`, `states`, `power_on`, `debug`). Additive keys (`api_version`, `capabilities`, `statuses`, …) are allowed; changing or removing old ones is not.
- Optional new query params (for example `sensor_types`) must be omitted-by-default = legacy full discovery. Unknown or unused params from old clients must be ignored.
- Do not change what `success: true` means. If SDR/sensor collection failed, do not report success with empty `sensors`/`states` in a way that makes a client skip fallback and drop entities. Empty buckets are not a substitute for a failed poll.
- Preserve interface auto-detection: when `interface` is empty, keep looping `$ipmiTypes` and do not stop on the first interface that merely connected if sensor collection still failed.
- New features (filters, metadata, best-effort FRU/DCMI) must not skip SDR, FRU, or DCMI on the default path used by old clients.
- Do not use a major version bump, a companion-integration release, or “clients should upgrade” as a way to ship a breaking change.

If a change cannot be made without breaking existing clients, do not ship it.

## Repository layout

```
.
├── repository.yaml              # HA add-on repository metadata
├── RELEASING.md                 # Release process
├── ipmi-server/
│   ├── config.yaml              # Add-on version, ports, options, image
│   ├── Dockerfile               # Multi-stage build; composer install at image build
│   ├── build.yaml               # Arch base images
│   ├── CHANGELOG.md
│   ├── DOCS.md / README.md
│   └── rootfs/
│       ├── app/                 # Symfony 6.3 application (source of truth for API)
│       └── etc/                 # nginx, php-fpm, s6 service run scripts
```

## Application stack

- **PHP**: `>=8.4` in Composer; runtime in Docker is **PHP 8.4**
- **Framework**: Symfony 8.1 (FrameworkBundle, Process, Routing, Console)
- **Entry point**: `ipmi-server/rootfs/app/public/index.php` → `App\Kernel`
- **Business logic**: almost entirely in `App\Controller\IpmiController`
- **Routes**: YAML in `ipmi-server/rootfs/app/config/routes.yaml` (not attributes)
- **Process execution**: `Symfony\Component\Process\Process` with 50s timeout
- **Vendor**: not committed; installed during Docker build (`composer install`)

PSR-4: `App\` → `ipmi-server/rootfs/app/src/`

## HTTP API

Default host port mapping (add-on): container `80` → host `9595`. Ingress is also enabled.

| Path                                                                    | Handler               | Role                                          |
| ----------------------------------------------------------------------- | --------------------- | --------------------------------------------- |
| `/ui`                                                                   | `WebUiController`     | Ingress web UI (form → fetch/display sensors) |
| `/`                                                                     | `index`               | Device info (bmc/fru/power) + sensors         |
| `/sensors`                                                              | `sensors`             | Sensors only (SDR + DCMI power reading)       |
| `/command`                                                              | `command`             | Raw `ipmitool` via `params` query string      |
| `/power_on` `/power_off` `/power_cycle` `/power_reset` `/soft_shutdown` | chassis power helpers |                                               |

Ingress Open Web UI entry: `ingress_entry: ui` in `ipmi-server/config.yaml` (opens `/ui`).

Common query params for IPMI connection: `host`, `port` (default `623`), `user`, `password`, `interface` (`lanplus`/`lan`/`imb`/`open`; empty = auto-try), `kg_key`, `privilege_level`, `extra`.

Optional secret headers (also supported): `X-Ipmi-Password`, `X-Ipmi-Kg-Key`.

Responses are JSON. The HA integration depends on this shape **and** on the meaning of `success` / populated `sensors`+`states`. See **Backward compatibility (mandatory)** — never break it.

## Coding conventions

- **Never break backward compatibility** (see the dedicated section above). Additive API changes only; default request/response behavior must match what older integrations already rely on.
- Always anonymize passwords in logs/error/`debug` output (`anonymizeSecrets`); never echo credentials back.
- Prefer `Process` over shell strings; pass argv arrays to avoid injection.
- Interface auto-detection loops over `$ipmiTypes` when `interface` is empty — preserve that behavior.
- Sensor parsing currently uses `sdr list full` (+ optional DCMI power). `extractFromSensorCommand` exists but is unused; do not remove without checking compatibility.
- Routes live in `config/routes.yaml`; wire new endpoints there and in `IpmiController`.
- Do not vendor-commit `ipmi-server/rootfs/app/vendor/`.
- Pin nginx/apk package versions carefully in the add-on `Dockerfile` (HA VM installs have broken on unpinned nginx before). Pin by upstream version with `~X.Y.Z`, not an exact `=X.Y.Z-rN`: Alpine keeps only the latest `-rN` of a stable-branch package, so exact pins vanish and break the build.
- This fork has no standalone image; all app changes live under `ipmi-server/rootfs/app`.

## YAML / yamllint / Prettier

CI runs both **yamllint** (`.yamllint`) and **Prettier** (`creyD/prettier_action` via hassio-addons CI). **All** YAML is checked, including Symfony files under `ipmi-server/rootfs/app/config/` (not only add-on `config.yaml` / workflows). Markdown and `composer.json` are also Prettier-checked.

When creating or editing YAML, follow these rules (errors fail CI):

- Start every document with `---` (`document-start: present`).
- Do **not** add a trailing `...` (`document-end: present: false`).
- Indent with **2 spaces**; sequence items under a key are indented (`indent-sequences: true`).
- Comments: space after `#` (`# comment`), at least 2 spaces from content when inline, and indent comments like the content they annotate (`comments` / `comments-indentation`).
- No trailing spaces; Unix newlines; file ends with a newline; at most one consecutive blank line.
- Colons: no space before, one space after. Hyphen lists: one space after `-`.
- Braces `{ }` allow 0–1 spaces inside; brackets `[ ]` allow **0** spaces inside.
- `truthy` is an error: bare `yes`/`no`/`on`/`off`/`true`/`false` as unquoted values are flagged in some contexts — quote them or use `# yamllint disable-line rule:truthy` (as in GitHub workflow `on:` keys).
- Line length is a **warning** at 120 chars (non-breakable words/inline mappings allowed).

Prettier reads `ipmi-server/rootfs/app/.editorconfig`. Keep `*.{yaml,yml}` at `indent_size = 2` there so Prettier and yamllint agree (PHP/JSON may stay at 4).

Validate locally before pushing:

```bash
yamllint -c .yamllint .
npx prettier@3.9.6 --check "**/*.{js,md,yaml,yml,json}"
# fix: npx prettier@3.9.6 --write <paths>
# .prettierignore excludes app vendor/ and var/
```

## Local Symfony work

App root: `ipmi-server/rootfs/app`

```bash
composer install
php bin/console
```

There is no test suite checked in yet (`App\Tests\` is reserved in Composer). If adding tests, place them under `ipmi-server/rootfs/app/tests/`.

## CI / release

- CI: `.github/workflows/ci.yaml` → shared `hassio-addons/workflows` `addon-ci.yaml@main` (app linter `community: true`, Hadolint, Shellcheck, YAMLLint, Prettier, zizmor, per-arch build test).
- Deploy: `.github/workflows/deploy.yaml` → shared `addon-deploy.yaml@main` (GHCR build/push + multi-arch manifest; `edge` on `main`, `stable`/`beta` on releases). Requires a `DISPATCH_TOKEN` secret (PAT, repo scope). Single-repo layout: all repository inputs point at this repo.

The `services.d/*/finish` scripts are bash (converted from execlineb, behaviour preserved) because the shared CI Shellcheck job checks them as bash. Do not revert them to execlineb, and do not change their exit-code conditions without testing s6 shutdown behaviour. See `ACTIONS.md` for the pipeline and `DISPATCH_TOKEN` setup.

Full workflow: `RELEASING.md`. Agents must follow the **version** rules below.

### Add-on `version` in `ipmi-server/config.yaml`

`main` always carries `version: "dev"` — the shared app linter (`community: true`) rejects any other value, and the real version is only set by a GitHub release tag. `IpmiController::ADDON_VERSION` keeps the last released semver (it is app-reported metadata, not the Supervisor version).

**Release checklist (agents):**

1. Update `ipmi-server/CHANGELOG.md` for the release (move `Unreleased` under `## X.Y.Z`).
2. Update `ADDON_VERSION` in `ipmi-server/rootfs/app/src/Controller/IpmiController.php`. Do **not** change `config.yaml` `version` from `"dev"`.
3. Commit and push to `main`.
4. Publish a GitHub release:
   - **Tag:** `vX.Y.Z` (with a leading `v`, e.g. `v2.6.0` — **not** bare `2.6.0`).
   - **Title:** `home-assistant-addons vX.Y.Z`.
   - **Description:** include the changes for this version (copy from the new `CHANGELOG.md` section).
   - Leave pre-release unchecked for stable releases.
5. Deploy builds `:X.Y.Z` and `:stable` (pre-releases: `:beta`). There is no post-release version reset.

## Security & secrets

- Treat IPMI credentials as sensitive; they arrive as query params today — do not log them.
- Do not commit real secrets, `.env.local`, or credentials. The committed `.env` is for Symfony defaults only.
- `/command` executes arbitrary `ipmitool` params; changes there have high security impact — be conservative.

## Docs to update when behavior changes

- `ipmi-server/README.md` / `DOCS.md` for user-facing usage
- `ipmi-server/CHANGELOG.md` for released changes
- `RELEASING.md` only if the release workflow itself changes
