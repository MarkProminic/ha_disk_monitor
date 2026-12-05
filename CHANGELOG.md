# Changelog

## [0.3.2](https://github.com/MarkProminic/ha_disk_monitor/compare/v0.3.1...v0.3.2) (2026-12-05)


### Bug Fixes

* remove stale disk and pool devices at start and use the current device registry calls ([7f4ca76](https://github.com/MarkProminic/ha_disk_monitor/commit/7f4ca7654543eb87413f847ac88befb0b1c3714f))

## [0.3.1](https://github.com/MarkProminic/ha_disk_monitor/compare/v0.3.0...v0.3.1) (2026-10-26)


### Bug Fixes

* discover an agent at the address that answers ([e9897d3](https://github.com/MarkProminic/ha_disk_monitor/commit/e9897d347c4bd0b107552c1f695c258aedb3e826))

## [0.3.0](https://github.com/MarkProminic/ha_disk_monitor/compare/v0.2.1...v0.3.0) (2026-10-26)


### Features

* discover agents over mDNS and receive reports over their stream ([b92a50a](https://github.com/MarkProminic/ha_disk_monitor/commit/b92a50a3a152f64e6beec2848a56ee3b0b90a40d))


### Bug Fixes

* resolve the manifest merge, keep 0.2.1 with zeroconf discovery ([62b12c3](https://github.com/MarkProminic/ha_disk_monitor/commit/62b12c35be0a3ea2231fba72ae7847fabfc9acd9))

## [0.2.1](https://github.com/MarkProminic/ha_disk_monitor/compare/v0.2.0...v0.2.1) (2026-10-26)


### Bug Fixes

* keep devices through failed collections and re-add returning rows ([02c5486](https://github.com/MarkProminic/ha_disk_monitor/commit/02c54867099ca7df7acd1d05cfe081f4859b5315))

## [0.2.0](https://github.com/MarkProminic/ha_disk_monitor/compare/v0.1.0...v0.2.0) (2026-10-26)


### Features

* disk monitor integration polling disk-agent ([01c5c27](https://github.com/MarkProminic/ha_disk_monitor/commit/01c5c27b41f1a04dada7e93965f0920da95c9edc))
* one API key field, reconfigure, notifications in the entry, hyperweaver-agent pipeline ([02a964c](https://github.com/MarkProminic/ha_disk_monitor/commit/02a964cf39655afa0eac9c6257f03422e61e6255))


### Bug Fixes

* bump workflow actions ([7791fc8](https://github.com/MarkProminic/ha_disk_monitor/commit/7791fc828320a2a5d4897b9fdb5b3f25e86f9520))
* take one API key made on the host, drop the bootstrap fallback ([5744d12](https://github.com/MarkProminic/ha_disk_monitor/commit/5744d122f826a384d99d001c4a3dcf0f16e7f02b))
