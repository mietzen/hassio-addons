# Changelog:
## Version 1.3.13
- Replace the deprecated `config` map option with `homeassistant_config`
- Home Assistant's config is mounted at `/homeassistant` and stays reachable at the legacy `/config` path
## Version 1.3.12
- Replace the deprecated `all_addon_configs` map type with `all_app_configs`
- Mount other apps' configs at `/app_configs` and keep them reachable at the legacy `/addon_configs` path
## Version 1.3.11
- Updated base image to debian:trixie-20260824-slim
## Version 1.3.10
- Updated base image to debian:trixie-20260803-slim
## Version 1.3.9
- Updated base image to debian:trixie-20260713-slim
## Version 1.3.8
- Updated base image to debian:trixie-20260623-slim
## Version 1.3.7
- Updated base image to debian:trixie-20260610-slim
## Version 1.3.6
- Updated base image to debian:trixie-20260518-slim
## Version 1.3.5
- Updated base image to debian:trixie-20260505-slim
## Version 1.3.4
- Updated base image to debian:trixie-20260421-slim
## Version 1.3.3
- Updated base image to debian:trixie-20260406-slim
## Version 1.3.2
- Updated base image to debian:trixie-20260316-slim
## Version 1.3.1
- Updated base image to debian:trixie-20260223-slim
## Version 1.3.0
- Fixed missing ha token
## Version 1.2.0
- Fixed .ssh permissions
## Version 1.1.1
- fixing docker manifest
## Version 1.1.0
- Updated base image to debian:trixie-20260202-slim
- Removed i368, armv6, armv7
## Version 1.0.55
- Updated base image to debian:bookworm-20260202-slim
## Version 1.0.54
- Updated base image to debian:bookworm-20260112-slim
## Version 1.0.53
- Updated base image to debian:bookworm-20251229-slim
## Version 1.0.52
- Updated base image to debian:bookworm-20251208-slim
## Version 1.0.51
- Updated base image to debian:bookworm-20251117-slim
## Version 1.0.50
- Updated base image to debian:bookworm-20251103-slim
## Version 1.0.49
- Updated base image to debian:bookworm-20251020-slim
## Version 1.0.48
- Updated base image to debian:bookworm-20250929-slim
## Version 1.0.47
- Updated base image to debian:bookworm-20250908-slim
## Version 1.0.46
- Updated base image to debian:bookworm-20250811-slim
## Version 1.0.45
- Updated base image to debian:bookworm-20250721-slim
## Version 1.0.44
- Updated base image to debian:bookworm-20250630-slim
## Version 1.0.43
- Updated base image to debian:bookworm-20250610-slim
## Version 1.0.42
- Updated base image to debian:bookworm-20250520-slim
## Version 1.0.41
- Updated base image to debian:bookworm-20250428-slim
## Version 1.0.40
- Updated base image to debian:bookworm-20250407-slim
## Version 1.0.39
- Updated base image to debian:bookworm-20250317-slim
## Version 1.0.38
- Updated base image to debian:bookworm-20250224-slim
## Version 1.0.37
- Updated base image to debian:bookworm-20250203-slim
## Version 1.0.36
- Updated base image to debian:bookworm-20250113-slim
## Version 1.0.35
- Updated base image to debian:bookworm-20241223-slim
## Version 1.0.34
- Updated base image to debian:bookworm-20241202-slim
## Version 1.0.33
- Updated base image to debian:bookworm-20241111-slim
## Version 1.0.32
- Updated base image to debian:bookworm-20241016-slim
## Version 1.0.31
- Updated base image to debian:bullseye-20240904-slim
## Version 1.0.30
- Updated base image to debian:bullseye-20240812-slim
## Version 1.0.29
- Updated base image to debian:bullseye-20240722-slim
## Version 1.0.28
- Updated base image to debian:bullseye-20240701-slim
## Version 1.0.27
- Updated base image to debian:bullseye-20240612-slim
## Version 1.0.26
- Updated base image to debian:bullseye-20240513-slim
## Version 1.0.25
- Updated base image to debian:bullseye-20240423-slim
## Version 1.0.24
- Updated base image to debian:bullseye-20240408-slim
## Version 1.0.23
- Updated base image to debian:bullseye-20240311-slim
## Version 1.0.22
- Updated base image to debian:bullseye-20240211-slim
## Version 1.0.21
- Updated base image to debian:bullseye-20240130-slim
## Version 1.0.20
- Added configuration to allow access to addons folders
## Version 1.0.19
- Updated base image to debian:bullseye-20240110-slim
## Version 1.0.18
- Updated base image to debian:bullseye-20231218-slim
## Version 1.0.17
- Updated base image to debian:bullseye-20231120-slim
## Version 1.0.16
- Updated base image to debian:bullseye-20231030-slim
## Version 1.0.15
- Updated base image to debian:bullseye-20231009-slim
## Version 1.0.14
- Updated base image to debian:bullseye-20230919-slim
## Version 1.0.13
- Updated base image to debian:bullseye-20230904-slim
## Version 1.0.12
- Updated base image to debian:bullseye-20230814-slim
## Version 1.0.11
- Updated base image to debian:bullseye-20230725-slim
## Version 1.0.10
- Updated base image to debian:bullseye-20230703-slim
## Version 1.0.9
- Updated base image to debian:bullseye-20230612-slim
## Version 1.0.8
- Updated base image to debian:bullseye-20230522-slim
## Version 1.0.7
- Updated base image to debian:bullseye-20230502-slim
## Version 1.0.6
- Updated base image to debian:bullseye-20230411-slim
## Version 1.0.5
- Updated base image to debian:bullseye-20230320-slim
## Version 1.0.4
- Updated base image to debian:bullseye-20230227-slim
## Version 1.0.3
- Updated base image to debian:bullseye-20230208-slim
## Version 1.0.2
- Updated base image to debian:bullseye-20230202-slim
## Version 1.0.1
- Updated base image to debian:bullseye-20230109-slim
## Version 1.0.0
- Added documenation
## Version 0.3.2
- Added Tests and option to run without supervisor
## Version 0.3.1
- fixed zshrc
## Version 0.3.0
- added vi and nano
## Version 0.2.1
- Updated base image to debian:bullseye-20221219-slim
## Version 0.2.0
- added zsh python and rsync
- made $HOME persistent
