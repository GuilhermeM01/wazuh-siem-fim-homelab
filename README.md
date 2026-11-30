# SIEM & File Integrity Monitoring (FIM) Deployment with Wazuh

Home lab project simulating core Security Operations Center (SOC) workflows using **Wazuh** across an **Ubuntu Server** virtual machine (VirtualBox, Bridged Adapter) and a **Windows** endpoint.

## Architecture & Ports
- **Wazuh Server (Ubuntu VM):** Wazuh Manager, Indexer, and Dashboard (`TCP 443` HTTPS UI, `TCP 1514` agent events, `TCP 1515` agent enrollment).
- **Monitored Endpoint (Windows):** Wazuh Agent forwarding telemetry and real-time File Integrity Monitoring (`syscheck`) events over `TCP 1514`.

## Key Steps & Validation
- Deployed Wazuh central components on Ubuntu and verified listening services (`ss -tulnp`).
- Enrolled and authenticated the Windows agent (`manage_agents` + Wazuh Agent Manager) until reaching `active` status.
- Configured `<syscheck>` with `realtime="yes"` on a test directory and validated alerts for file creation (Rule `554`) and deletion (Rule `553`), plus JSON alert inspection (`sha1_after`, `mtime_after`).
- Scoped monitored paths tightly and cleaned up test files to reduce noise and alert fatigue.