# Home Assistant add-on repository

This repository ships the **IPMItool server** add-on: `ipmitool` behind a
small web server, exposing a JSON API and a web UI for monitoring and
controlling IPMI-capable servers. It is a fork of
[ateodorescu/home-assistant-addons](https://github.com/ateodorescu/home-assistant-addons)
that builds `ipmitool` 1.8.19 from source. Companion integration:
[home-assistant-ipmi](https://github.com/ateodorescu/home-assistant-ipmi).

- Add-on usage: [ipmi-server/README.md](ipmi-server/README.md)
- Release process: [RELEASING.md](RELEASING.md)
- CI / Deploy and the `DISPATCH_TOKEN` setup: [ACTIONS.md](ACTIONS.md)

## CI / Deploy

CI and Deploy use the Home Assistant shared workflows
(`hassio-addons/workflows`): CI lints and build-tests both
architectures; Deploy pushes `ghcr.io/marc4s/ipmi-server/{arch}` on
successful CI (`:edge`) and on GitHub releases (`:X.Y.Z`, `:stable`).
Deploy needs a `DISPATCH_TOKEN` secret (PAT) in this repo — see
[ACTIONS.md](ACTIONS.md) for creating it and adding it.
