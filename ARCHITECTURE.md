# Proposed architecture

NOSTROMO is a logical application, not a new physical host. Reuse existing infrastructure where practical.

```text
Authorized network scope (DARKSTAR-NET)
  -> discovery and telemetry adapters
  -> NOSTROMO application and profile state
  -> private authenticated browser interface
  -> scoped Pi-hole policy adapter
  <- Wazuh and bandwidth telemetry
```

The predecessor used Python, Flask, Gunicorn, JSON state, arp-scan, Nmap, vnStat, Pi-hole v6 and Wazuh. These are candidates for reuse, not finalized successor dependencies. Keep one application and one policy scheduler unless evidence justifies separation. Separate privileged discovery from the web process; validate TLS, scope credentials and keep operational state outside Git. Host placement, storage and integration availability remain open. AUTO-01 may automate deployment; DARKSTAR-GRC owns acceptance and recovery.
