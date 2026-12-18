# Modernization and acceptance

All nine inherited findings remain open. The following review is carried forward from NET-WATCH as a development baseline, not evidence of remediation.

## Findings and acceptance gates

| ID | Source finding | Required before redeployment |
|---|---|---|
| NW-01 | web/index.html interpolates device/profile names and alert fields into innerHTML | Safe DOM rendering or context-specific escaping; regression tests for untrusted telemetry |
| NW-02 | Wazuh API requests use verify=False | Validate TLS using trusted CA; test failure on invalid certificates |
| NW-03 | Gunicorn runs as root; installer opens HTTP/HTTPS broadly and Nginx fallback uses HTTP | Dedicated least-privilege account, scoped discovery capability, private HTTPS, management-only firewall and secure cookies |
| NW-04 | Caddy config lacks login rate limiting; auth can be disabled | Mandatory authentication, login throttling and mutation/CSRF review |
| NW-05 | Installer upgrades unpinned Python packages; Chart.js loads from external CDN | Reproducible dependencies, vulnerability/license review, local frontend asset |
| NW-06 | CI uses unittest discovery but Pi-hole v6 test is a standalone pytest-style function | Convert to unittest or explicitly run pytest; verify discovery and expand policy/auth tests |
| NW-07 | Dashboard hardcodes some alert counts and equates no alerts with secure network | Distinguish unavailable, stale, simulated and live telemetry; derive counts from actual data |
| NW-08 | Installer changes existing proxy/firewall configuration and requires manual rollback on validation failure | Stage changes, preserve existing sites, verify rollback and restore |
| NW-09 | DNS policy is not full network isolation; usage is a DNS activity proxy | Verify group safety, bypass limitations, failure behavior and unaffected clients; avoid screen-time or internet cutoff guarantees |

## Integration

DARKSTAR-NET owns network boundaries and authorized discovery scope. NOSTROMO will retain household profiles and visibility. Evaluate AUTO-01 for repeatable deployment and health checks, not a second scheduler or dashboard. Host placement remains undecided. Use FOSS dependencies; verify licenses before selection. Keep operational data and secrets outside public Git.

## Acceptance

Use isolated test environment and synthetic data first. Validate authentication, TLS, least privilege, policy reconciliation, unaffected clients, telemetry accuracy, backup/restore, reboot and rollback. Reconcile current Pi-hole and Wazuh availability before enabling integrations. No live deployment or code remediation performed in this review.

Scope: targeted static source review of backend, frontend, installer, service, proxy, tests and documentation. No exhaustive security assessment, dependency scan or runtime test. Historical screenshots and build guide require publication and accuracy review before reuse.

## Delivery sequence

1. Select and review the minimum source baseline and dependencies; preserve MIT attribution.
2. Remediate inherited findings and add regression tests using synthetic data.
3. Validate integrations and failure behavior in isolation.
4. Select deployment host, verify recovery and obtain deployment acceptance.

No production installation before these gates pass.

## Security telemetry extension (2026-12-14)

Retain existing Wazuh integration direction. Evaluate read-only Suricata event visibility only after verifying runtime, sensor coverage and a demonstrated visibility gap. Reuse existing collectors and normalized events; avoid duplicating SIEM, threat intelligence or detection engines. Distinguish stale, unavailable, synthetic and live data. Validate privacy, authentication, least privilege and failure handling before deployment. Sigma/YARA validation belongs to ARES; no new NOSTROMO service or external intelligence dependency is approved.

## AI-assisted SOC boundary (2026-12-17)

[Planned cross-workstream integration](https://github.com/scott-renny/darkstar-labs/blob/main/docs/ai-assisted-soc.md): NOSTROMO retains read-only network/security visibility where justified; consume only authorized normalized event references if needed after modernization gates. No separate AI analysis service, duplicated SIEM, SOAR, or case management. Never render untrusted model text as executable markup or permit model-driven DNS changes. No new acceptance or scope expansion.
