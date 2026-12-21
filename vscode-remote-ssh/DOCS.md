# Home Assistant Add-on: Visual Studio Code Remote SSH Server

Enables you to connect to Home Assistant via Visual Studio Code Remote SSH.

## Configuration Options

### Option: `ssh_keys`

List of ssh keys that are allowed to connect

### Option: `persist_ssh_host_keys` (Optional)

If set to `true`, the add-on will store the SSH host keys in a persistent location (`/data`). This prevents the host key from changing after an add-on update or restart, avoiding "REMOTE HOST IDENTIFICATION HAS CHANGED" errors on the client. Defaults to `false`.

## Mapped Directories

The add-on mounts `homeassistant_config:rw` (`/homeassistant`) and `all_app_configs:rw` (`/app_configs`) so the files can be edited from the VS Code terminal or by a remote session.

For backwards compatibility the add-on also creates the legacy symlinks `/config` → `/homeassistant` and `/addon_configs` → `/app_configs` at startup, so existing workspaces, scripts and habits keep working.
