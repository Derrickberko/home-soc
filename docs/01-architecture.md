# 01 — Architecture

## 1. Overview

The Home SOC uses Wazuh as the central SIEM and investigation interface. Three remote systems send selected logs to the Wazuh Manager:

- Proxmox host (`192.168.68.50`) sends systemd journal events through Agent `003`.
- Raspberry Pi (`192.168.68.55`) sends Pi-hole DNS log events through Agent `002`.
- Ubuntu endpoint `firstvm` (`192.168.68.56`) sends Auditd, system, and Suricata EVE JSON events through Agent `001`.

The Wazuh server (`192.168.68.57`) hosts the manager, indexer, and web dashboard. Its local identity is Agent `000` in the manager's agent listing.

## 2. Logical architecture

```mermaid
flowchart TB
    LAN[Home LAN / Internet traffic]
    PVE[Proxmox VE 8.4 host<br/>192.168.68.50<br/>Wazuh Agent 003]
    PI[Raspberry Pi 5<br/>192.168.68.55<br/>Wazuh Agent 002]
    VM[Ubuntu firstvm<br/>192.168.68.56<br/>Wazuh Agent 001]
    WAZUH[Wazuh server<br/>192.168.68.57<br/>Manager + Indexer + Dashboard]
    DASH[HOME SOC Dashboard<br/>Saved visualizations]

    PVEVM[Hosted VMs]
    PVE --> PVEVM
    LAN --> PI
    LAN --> VM
    LAN --> PVE
    PVE -->|journald| WAZUH
    PI -->|Pi-hole pihole.log| WAZUH
    VM -->|Auditd + system logs| WAZUH
    VM -->|Suricata eve.json over Agent 001| WAZUH
    WAZUH --> DASH
```

## 3. Physical and virtual inventory

| Node | Address | Operating system / version | Role |
|---|---:|---|---|
| Proxmox host (`derrick`) | `192.168.68.50` | Proxmox VE `8.4.0`, Debian GNU/Linux 12 (Bookworm), amd64 | Hypervisor and host security telemetry |
| Raspberry Pi (`pi`) | `192.168.68.55` | Raspberry Pi OS / Debian 12 Bookworm, aarch64 | Pi-hole Docker service, DNS security logs |
| `firstvm` | `192.168.68.56` | Ubuntu Server `22.04.5 LTS` | Linux endpoint, Auditd, Suricata sensor |
| `wazuh-server` | `192.168.68.57` | Ubuntu Server (version not restated in the current build log) | Wazuh Manager, Indexer, Dashboard |

Wazuh version observed on the manager: `4.14.10`. The Proxmox agent was installed as package `4.14.10-1` to match the manager.

## 4. Telemetry sources

| Source | Host | Collection mechanism | Example event |
|---|---|---|---|
| Proxmox system journal | Proxmox | Wazuh Agent `journald` localfile | `pvedaemon` authentication event |
| SSH journal events | Proxmox | Same `journald` collector | `sshd` failed password / invalid user |
| Pi-hole log | Raspberry Pi | Wazuh Agent localfile | `gravity blocked <domain> is <answer>` |
| Linux Auditd | `firstvm` | Wazuh Agent `audit` localfile | `ADD_GROUP`, watched-file activity |
| Suricata EVE JSON | `firstvm` | Wazuh Agent `json` localfile | `event_type: alert`, `flow`, `dns`, etc. |

## 5. Network visibility limitation

Suricata is configured on `firstvm` interface `ens18`. The sensor inspects traffic visible to that interface. It should not be described as full-LAN monitoring unless traffic from the other network segments is intentionally mirrored or routed through the sensor. Current validation included HTTP traffic between the Raspberry Pi (`192.168.68.55`) and `firstvm` (`192.168.68.56:8080`).

## 6. Alert processing path

1. A device or application emits a log record.
2. Its local Wazuh Agent reads the configured source.
3. The agent sends the event to the Wazuh Manager.
4. Wazuh decoders parse the record and rules evaluate it.
5. Alerts meeting the configured threshold are written to `alerts.json` and indexed for the dashboard.
6. An analyst uses Threat Hunting / dashboard panels to investigate the alert.

Raw event archiving was not enabled globally during this project (`logall=no`, `logall_json=no`). Consequently, an event that does not trigger an alert may not be found in `archives.json`.
