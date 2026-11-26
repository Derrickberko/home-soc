# 03 — Implementation Log

This log records the major implementation steps completed in the lab. Commands are shown as they were used where available. Review each command and adapt it before running in another environment.

## Step 1 — Assign stable lab addresses

Reserved/configured the following private addresses:

- Proxmox: `192.168.68.50`
- Raspberry Pi: `192.168.68.55`
- Ubuntu `firstvm`: `192.168.68.56`
- Wazuh server: `192.168.68.57`

This reduced ambiguity caused by DHCP address changes and allowed the agents to use stable manager/endpoint addresses.

## Step 2 — Deploy Wazuh server

Installed the Wazuh all-in-one stack on the Ubuntu server using the Wazuh installation assistant with the `-a` all-in-one option. Wazuh version observed afterward was `4.14.10`.

Components observed:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Filebeat

The dashboard was available over HTTPS on port `443`. The exact installer download command and initial credentials are intentionally not included; do not publish credentials or generated passwords.

## Step 3 — Configure the Ubuntu endpoint (`firstvm`)

Platform recorded:

```text
Ubuntu 22.04.5 LTS (Jammy)
Host address: 192.168.68.56
Wazuh Agent ID: 001
Agent name: firstvm
```

The Wazuh Agent was installed and pointed to the Wazuh Manager. The manager address was updated from an earlier DHCP address to the reserved address `192.168.68.57`. The agent service was confirmed active and the endpoint appeared as active in `agent_control -l`.

## Step 4 — Configure Auditd on `firstvm`

Auditd was enabled and rules were added to monitor sensitive account and privilege files.

Audit keys/files observed during the project:

| Audit key | Watch / purpose |
|---|---|
| `user_accounts` | `/etc/passwd`, `/etc/group`, `/etc/shadow` |
| `privilege_changes` | `/etc/sudoers`, `/etc/sudoers.d` |
| `ssh_config` | `/etc/ssh/sshd_config` |
| `persistence` | Persistence-related file activity (custom watch/rule set) |

Wazuh Agent configuration included an Auditd localfile collector:

```xml
<localfile>
  <log_format>audit</log_format>
  <location>/var/log/audit/audit.log</location>
</localfile>
```

Test activity included adding a test group and creating a test persistence-related file. Auditd records were inspected with `ausearch`. Custom Wazuh rules `100100` and `100101` were added; see [Detection Engineering](04-detection-engineering.md). Their syntax was validated with `wazuh-analysisd -t`. A fresh end-to-end test of these two custom rules should be repeated before treating both as fully verified detections.

## Step 5 — Install and configure Suricata on `firstvm`

Suricata version recorded: `6.0.4`.

Configuration issues corrected during setup:

1. The capture interface in the AF-PACKET section was changed from `eth0` to the actual interface `ens18`.
2. The default rule path was corrected from `/etc/suricata/rules` to `/var/lib/suricata/rules`, where `suricata.rules` was present.
3. `suricata -T` then passed configuration validation.
4. `suricata.service` was enabled and confirmed active.

Representative configuration values:

```yaml
af-packet:
  - interface: ens18

default-rule-path: /var/lib/suricata/rules
```

The EVE log was written to:

```text
/var/log/suricata/eve.json
```

At the recorded check, the file was approximately `7.9 MB`. Suricata statistics showed `kernel_drops: 0`, approximately 19,472 captured kernel packets, and 53,499 rules loaded with zero failed rules. These are point-in-time measurements, not permanent guarantees.

## Step 6 — Configure Wazuh to collect Suricata EVE JSON

The `firstvm` agent configuration contained:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

The agent log confirmed:

```text
wazuh-logcollector: INFO: (1950): Analyzing file: '/var/log/suricata/eve.json'.
```

A controlled HTTP test produced EVE `alert` records. Those records arrived in Wazuh under Agent `001`, with the alert source path `/var/log/suricata/eve.json` and built-in Wazuh rule `86601`.

## Step 7 — Deploy Pi-hole on Raspberry Pi

Pi-hole was deployed using Docker on the Raspberry Pi 5.

Recorded details:

- Address: `192.168.68.55`
- Container image tag: `pihole/pihole:latest`
- DNS ports: `53/tcp` and `53/udp`
- Web interface ports: `80` and `443`
- Persistent project directory: `/home/pi/docker/pihole/`
- Log file used by the Wazuh alert: `/home/pi/docker/pihole/logs/pihole.log`

A DNS reachability issue was traced to Pi-hole's local-only listening behavior; dnsmasq logged that it was ignoring requests from a non-local network. The listening configuration was adjusted so intended lab clients could use Pi-hole. DNS resolution/blocking was later verified.

## Step 8 — Integrate Pi-hole logs with Wazuh

The Raspberry Pi was registered as Agent `002`, name `raspberry-pi`.

A custom decoder was added for Pi-hole Gravity log lines, extracting the blocked domain and the response value. Rule `100102` was added to generate a level-5 alert.

The decoder was tested with `wazuh-logtest`; Phase 2 extracted `url` and `extra_data`, and Phase 3 matched rule `100102`.

A real Pi-hole Gravity event was then generated and observed in Wazuh. Example:

```text
Nov 25 02:27:43 dnsmasq[52]: gravity blocked googleads.g.doubleclick.net is 0.0.0.0
```

The corresponding Wazuh alert showed Agent `002`, address `192.168.68.55`, rule `100102`, and the source log path `/home/pi/docker/pihole/logs/pihole.log`.

## Step 9 — Install Wazuh Agent on Proxmox

Proxmox host details:

```text
Proxmox VE: 8.4.0
OS: Debian GNU/Linux 12 (Bookworm)
Architecture: amd64 / x86_64
Manager: 192.168.68.57
```

The Wazuh APT signing key and repository were configured:

```bash
apt update
apt install -y gnupg apt-transport-https curl

curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  gpg --no-default-keyring \
      --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  > /etc/apt/sources.list.d/wazuh.list

apt update
apt-cache policy wazuh-agent
```

The package candidate was confirmed as `4.14.10-1`. The agent was installed and configured:

```bash
WAZUH_MANAGER="192.168.68.57" WAZUH_AGENT_NAME="proxmox-host" \
  apt install -y wazuh-agent=4.14.10-1

systemctl enable --now wazuh-agent
systemctl is-active wazuh-agent
```

The service returned `active`. Agent `003` (`proxmox-host`) appeared as `Active` in the Wazuh Manager's agent list.

## Step 10 — Verify Proxmox journald collection

The Proxmox agent configuration already contained:

```xml
<localfile>
  <log_format>journald</log_format>
  <location>journald</location>
</localfile>
```

The agent log showed:

```text
wazuh-logcollector: INFO: (9203): Monitoring journal entries.
```

A synthetic test entry was generated with `logger`, collected from journald, and verified in Wazuh. Temporary test decoder/rule `100103` was removed after the end-to-end test.

## Step 11 — Verify Proxmox authentication detections

Wazuh's built-in `pvedaemon` decoder and rule `87201` were tested with a synthetic authentication-failure journal event. The event was generated with `logger` (it did not perform a real login attempt). It arrived from Agent `003` and created a level-6 alert.

The built-in SSH rule `5710` was similarly tested with a synthetic `sshd` message and arrived from Agent `003` as a level-5 alert.

## Step 12 — Review recurring Proxmox web authentication

Proxmox journal messages showed recurring successful `root@pam` authentication events approximately every 15 minutes. The `pveproxy` access log showed matching successful ticket endpoint requests from `192.168.68.52` at:

- `21:04:49`
- `21:19:49`
- `21:34:49`
- `21:49:49`

Each was a `POST /api2/json/access/ticket` with HTTP `200`.

This is consistent with a client refreshing a Proxmox authentication ticket, but the device at `192.168.68.52` has not yet been positively identified. Confirm ownership before treating it as trusted. The `pveproxy/access.log` file itself has not yet been configured as a Wazuh localfile source.

## Step 13 — Create Wazuh visualizations and dashboard

Five actual visualization objects were created using the Wazuh/OpenSearch visualization workflow (not Discover saved searches):

1. `SOC - Alerts by Agent`
2. `SOC - Security Alerts by Level`
3. `SOC - Top Authentication Source IPs`
4. `SOC - Top 10 Suricata Threat Signatures`
5. `SOC - Top 10 Pi-hole Blocked Domains`

The HOME SOC dashboard was then created and the five visualizations assembled. The dashboard was reported as created. Full data/content validation of every panel and saved time-range behavior is a remaining validation item.
