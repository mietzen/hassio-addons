# Changelog:

## Version 0.1.3

- Replace the deprecated `all_addon_configs` map type with `all_app_configs`
- Mount other apps' configs at `/app_configs` and keep them reachable at the legacy `/addon_configs` path

## Version 0.1.2

- Fix CSS `[hidden]` override causing the Missing badge and hidden panels to render

## Version 0.1.1

- Preserve custom YAML tags (`!env_var`, `!secret`) when updating `appdaemon.yaml`

## Version 0.1.0

- Initial release
- Manage AppDaemon apps from GitHub repositories via Ingress Web UI
- Auto-detect AppDaemon configuration directory on Home Assistant OS
- Support standalone Docker Compose mode via environment variables
