# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- [#39] added `app_version` to Dogu response objects; it is empty for V2 dogus

## [v1.11.0] - 2026-12-21
### Added
- [#37] Backup API describes unit-based backups and restores
  - `BackupResponse`: `outcome`, `backup_coverage`, `legacy`, `compatibility`, `incompatibility_reasons` and per-unit
    `units`
  - `RestoreResponse`: restore `id`, `outcome`, `restore_coverage`, `backup_coverage`, `end_time` and per-unit
    `units` with the restored versions
  - `CreateRestoreRequest`: `selection` restores only the picked units, absent restores the whole backup
  - `UnitSelection`: picks V3 dogus, components, the global config and the V2 dogus
  - Enums `Outcome`, `Compatibility`, `Coverage`, `UnitType`, `UnitState`

### Deprecated
- [#37] `BackupResponse.restorable`: use `compatibility` and `outcome`; now true only for compatible backups with outcome succeeded, so partially succeeded or partially compatible backups
  are not `restorable == true`
- [#37] `RestoreResponse.success`: use `outcome`

## [v1.10.0] - 2026-09-17
### Added
- [#35] added Category to Dogu response objects

## [v1.9.0] - 2026-09-10
- [#32] add errormessage to debugmode response

## [v1.8.0] - 2026-05-21
### Added
- [#27] added API for backup timeout

## [v1.7.0] - 2025-12-17
### Changed
- [#27] extend support archive api for multinode

## [v1.6.0] - 2025-11-07
### Added
- [#14] Extend Backup api to get backups and restores
- [#15] get & set backup-schedule
- [#15] get retention-policy 
- [#17] create backups
- [#20] create restores
- [#21] delete restores

## [v1.5.0] - 2025-08-01
### Changed
- `CreateSupportArchiveRequest` now has two formats (Legacy and Common) (#11)
  - Legacy is the old format used by `cesappd` in Classic CES
  - Common is the new more general format supported by Multinode as well as hopefully future generations of the EcoSystem

## [v1.4.0] - 2024-09-18
### Changed
- Relicense to AGPL-3.0-only

## [v1.3.0] - 2024-05-21
### Added
- Add log level to api (#7)

## [v1.2.0] - 2024-05-21
### Added
- Add rpc to set log level for specific dogu in logging API which also restarts the dogu when changed (#5)

## [v1.1.0] - 2024-05-02
### Added
- Add new query API for logs (#3)

## [v1.0.0] - 2024-04-25
### Changed
- extracted grpc api definitions from k8s-ces-control and cesappd (#1)
