# DARKSTAR-NOSTROMO

**Network Intelligence · Operational Visibility · Access Management**

![Status](https://img.shields.io/badge/status-modernization%20planned-64748b?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

NOSTROMO is the successor to my original [NET-WATCH project](https://github.com/scott-renny/netwatch). What began as a household screen-time project grew into a network visibility and DNS policy application. I am preserving that complete engineering history in its original repository while developing the successor separately.

Named after the spacecraft in Alien (1979), NOSTROMO reflects the nautical role of overseeing equipment and operations.

## Project status

Repository foundation established; application modernization and redeployment are planned. No NOSTROMO release, live deployment or completed security remediation is claimed.

## Intended capabilities

- Authorized device discovery and inventory.
- Household profiles, schedules and DNS activity budgets.
- Profile-scoped Pi-hole policy reconciliation and manual access controls.
- Bandwidth visibility and Wazuh security telemetry.
- Private authenticated management interface, accurate health reporting and recoverable configuration.

DNS enforcement is not network isolation, and DNS activity is not literal screen time.

## Engineering approach

Keep the design simple, use free and open-source dependencies, reuse existing infrastructure and validate changes in isolation. DARKSTAR-NET owns network boundaries; DARKSTAR-GRC owns governance and recovery requirements. AUTO-01 may support repeatable deployment and health checks through [selected Kestra Core OSS](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md), after AUTO-01 commissioning, without duplicating application scheduling. Future AI-assisted SOC may consume scoped read-only visibility where justified; NOSTROMO is not a SOC, and no BISHOP integration is deployed. [HOST-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/host-01-scope.md) is the planned centralized SOC/security and shared-service host; NOSTROMO workload placement is not yet decided. Lab definitions, procedures and sanitized evidence such as NET-07 and SOC visibility exercises belong in [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs/blob/main/docs/lab-catalogue.md), not in a duplicated NOSTROMO lab catalogue.

## Documentation

- [Architecture](ARCHITECTURE.md)
- [Modernization and acceptance](ROADMAP.md)
- [Security](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Historical NET-WATCH source and evidence](https://github.com/scott-renny/netwatch)
- [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs)
- [Engineering dashboard](https://scott-renny.github.io/dashboard/)

## License

[MIT](LICENSE) · Scott Renny
