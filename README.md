# Home SOC — Centralized Security Monitoring Lab

A hands-on home Security Operations Center (SOC) built with **Wazuh, Suricata, Pi-hole, Auditd, Proxmox VE, and a Raspberry Pi 5**. The project brings endpoint, network, DNS, and virtualization-host telemetry into one Wazuh platform for detection, alert review, and incident-response practice.

> **Project status:** Core integrations and several end-to-end detection tests are complete. The HOME SOC dashboard has been created. Dashboard data validation, additional detections, and incident-response exercises are ongoing.

## Project goals

- Centralize security events from multiple lab systems.
- Monitor Linux endpoint activity and account changes.
- Detect selected network events with Suricata.
- Record DNS filtering events from Pi-hole.
- Monitor Proxmox host authentication and system-journal activity.
- Correlate alerts in Wazuh and practice evidence-based incident response.
- Document implementation decisions, validation, limitations, and future work.

## Architecture at a glance

![Home SOC architecture](docs/assets/home-soc-architecture.png)

The image is an overview illustration. The Mermaid diagram in [Architecture](docs/01-architecture.md) is the text-based reference for system relationships and data flows. The editable Visio source for the diagram is at [docs/assets/Home-SOC-Architecture.vsdx](docs/assets/Home-SOC-Architecture.vsdx).

## Lab photos

![Lab dashboards: Pi-hole, Portainer, Uptime Kuma, and the Wazuh HOME SOC dashboard on the ultrawide monitor](docs/assets/lab-dashboards-wide.jpg)

_Pi-hole, Portainer, and Uptime Kuma (left and center) alongside the Wazuh HOME SOC dashboard (right)._

![Raspberry Pi desktop with Suricata and Wazuh server terminals](docs/assets/lab-pi-terminals.jpg)

_Raspberry Pi desktop with terminals into `firstvm` (reviewing Suricata `eve.json` alert types and HTTP test signatures) and the Wazuh server._

### Lab inventory

| System | Address | Platform / role | Wazuh identity |
|---|---:|---|---|
| Proxmox host | `192.168.68.50` | Proxmox VE 8.4.0 / Debian 12 | Agent `003`, `proxmox-host` |
| Raspberry Pi 5 | `192.168.68.55` | Debian 12, Docker, Pi-hole | Agent `002`, `raspberry-pi` |
| Ubuntu endpoint (`firstvm`) | `192.168.68.56` | Ubuntu Server 22.04.5, Auditd, Suricata 6.0.4 | Agent `001`, `firstvm` |
| Wazuh server | `192.168.68.57` | Wazuh 4.14.10 all-in-one server | Agent `000` is the local manager |

The systems use private `192.168.68.x` addresses. The Proxmox/Ubuntu interface details showed a `/22` prefix during setup; confirm the active subnet mask in your own environment before reusing this addressing plan.

## Main components

| Component | Purpose | Current state |
|---|---|---|
| Wazuh Manager, Indexer, Dashboard | Central event processing, indexing, alerting, and UI | Installed and operational |
| Wazuh Agent | Collects endpoint and application logs | Three remote agents active |
| Suricata | Network IDS on `firstvm` interface `ens18` | Running; EVE JSON collected by Wazuh |
| Pi-hole | DNS filtering and Gravity blocklists on Raspberry Pi | Running; blocked-domain events forwarded |
| Auditd | Linux audit events on `firstvm` | Configured; account/persistence monitoring rules added |
| Proxmox journald integration | Host system and authentication events | Running; test detections verified |
| HOME SOC dashboard | Collection of saved Wazuh visualizations | Created; panel-by-panel data validation remains a follow-up task |

## Verified detections

| Rule ID | Detection | Test / evidence |
|---:|---|---|
| `100100` | Auditd persistence-related activity | Custom rule configured; rule syntax validated. Re-run a current end-to-end test before claiming operational alerting. |
| `100101` | Linux group addition (`ADD_GROUP`) | Custom rule configured; rule syntax validated. Re-run a current end-to-end test before claiming operational alerting. |
| `100102` | Pi-hole Gravity blocked-domain event | Decoder and rule tested; live alert observed from Agent `002`. |
| `87201` | Proxmox VE authentication failure | Synthetic journald event reached Wazuh from Agent `003`. |
| `5710` | SSH attempt using a nonexistent user | Synthetic journald event reached Wazuh from Agent `003`. |
| `86601` | Suricata alert event | HTTP test alerts reached Wazuh from Agent `001`. |

Rule `100103` was used only as a temporary Proxmox journald transport test and was removed after successful validation.

## Repository guide

- [Architecture and data flows](docs/01-architecture.md)
- [Infrastructure inventory](docs/02-infrastructure-inventory.md)
- [Implementation log and commands](docs/03-implementation-log.md)
- [Detection engineering and rule catalog](docs/04-detection-engineering.md)
- [Validation and test results](docs/05-validation-and-evidence.md)
- [Wazuh dashboard configuration](docs/06-soc-dashboard.md)
- [Incident-response workflow](docs/07-incident-response.md)
- [Known gaps and next steps](docs/08-roadmap-and-known-gaps.md)
- [Sanitized configuration excerpts](configs/README.md)
- [Incident/test report records](incident-reports/README.md)

## Important scope and safety notes

1. This is a learning and portfolio lab, not a production SOC or a substitute for a professionally managed security service.
2. Suricata currently observes traffic visible to `firstvm` on `ens18`. It does **not** automatically see every packet on the whole home network. Network-wide visibility would require a suitable traffic mirror/TAP, bridge placement, or another sensor design.
3. Suricata detections observed in this lab had `alert.action: allowed`. Suricata is being used in IDS/monitoring mode in the documented tests; alerting does not mean traffic was blocked.
4. Synthetic events created with `logger` or `wazuh-logtest` are labeled as simulations. They are not evidence that an actual attacker attempted access.
5. The sample IP `203.0.113.25` is from a documentation-only address range and was used as a test value, not as a real attacker IP.
6. Do not commit passwords, API tokens, private keys, Wazuh enrollment credentials, raw logs, full configuration exports, or screenshots containing secrets. See [SECURITY.md](SECURITY.md).
7. `logall` and `logall_json` on the Wazuh Manager were both set to `no` during this work. Raw event archiving was intentionally not enabled globally.

## Reproducing the lab

This repository documents the configuration and tests performed in one existing lab. It is **not** a one-click installer. Review each command and adapt hostnames, addresses, package versions, interface names, paths, and firewall rules to your environment. See the implementation log and configuration notes before making changes.

## Learning outcomes

The project demonstrates practical work with SIEM deployment, endpoint log collection, Linux auditing, network IDS telemetry, DNS security logging, custom Wazuh decoders/rules, alert validation, dashboard construction, and incident documentation.

## References

- [Wazuh documentation](https://documentation.wazuh.com/current/)
- [Suricata documentation](https://docs.suricata.io/)
- [Pi-hole documentation](https://docs.pi-hole.net/)
- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/)
