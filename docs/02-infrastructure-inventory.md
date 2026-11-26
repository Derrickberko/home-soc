# 02 — Infrastructure Inventory

## 1. Address plan

| Device | Reserved / configured address | Notes |
|---|---:|---|
| Proxmox | `192.168.68.50` | Hypervisor host |
| Raspberry Pi 5 | `192.168.68.55` | Docker and Pi-hole |
| `firstvm` | `192.168.68.56` | Ubuntu endpoint and Suricata sensor |
| Wazuh server | `192.168.68.57` | Central SOC services |

The lab uses the `192.168.68.x` private address range. The Ubuntu interface was observed with a `/22` prefix. The exact DHCP reservation configuration is managed in the home router and is not exported in this repository.

## 2. Wazuh agent inventory

Manager command used:

```bash
sudo /var/ossec/bin/agent_control -l
```

Observed output (sanitized):

```text
ID: 000, Name: wazuh-server (server), IP: 127.0.0.1, Active/Local
ID: 001, Name: firstvm, IP: any, Active
ID: 002, Name: raspberry-pi, IP: any, Active
ID: 003, Name: proxmox-host, IP: any, Active
```

The remote agent listing used `IP: any`; the actual host addresses were confirmed separately from the lab's network configuration and alert records.

## 3. Platform versions recorded

| Component | Version / details |
|---|---|
| Proxmox VE | `8.4.0` |
| Proxmox base OS | Debian GNU/Linux 12 (Bookworm) |
| Proxmox architecture | `amd64` / `x86_64` |
| Wazuh Manager | `4.14.10` |
| Wazuh Agent on Proxmox | `4.14.10-1` |
| `firstvm` OS | Ubuntu Server `22.04.5 LTS` |
| Suricata | `6.0.4` |
| Raspberry Pi OS family | Debian 12 Bookworm, aarch64 |
| Pi-hole container image | `pihole/pihole:latest` (tag was used; exact image digest not recorded) |
| Docker Compose | `5.8.0` was observed on Raspberry Pi |

Some versions may have changed since the lab was built. Re-check before reproducing the steps.

## 4. Hosted services

### Proxmox

- Proxmox VE web interface and management services.
- VM `firstvm`.
- VM `wazuh-server`.
- Wazuh Agent installed directly on the Proxmox host.

### Raspberry Pi

- Pi-hole in Docker, with DNS ports `53/tcp` and `53/udp`, and web interface ports `80` and `443` published.
- Portainer.
- Uptime Kuma directory noted at `~/cyber-lab/monitoring/uptime-kuma`.
- Pi-hole persistent data under `/home/pi/docker/pihole/`.

### Ubuntu `firstvm`

- Wazuh Agent `001`.
- Auditd.
- Suricata `6.0.4` on interface `ens18`.
- Suricata EVE JSON: `/var/log/suricata/eve.json`.

### Wazuh server

- Wazuh Manager.
- Wazuh Indexer.
- Wazuh Dashboard (HTTPS UI observed on port `443`).
- Filebeat service was present in the all-in-one installation.
