# TEST-002 — Proxmox authentication-failure detection simulation

> Classification: Synthetic detection test (not a real login attempt)  
> Status: Closed (end-to-end rule verified)  
> Date: 2026-11-25

## 1. Executive summary

A synthetic Proxmox `pvedaemon` authentication-failure message was written to the host journal with `logger`. Wazuh Agent `003` collected it, and the manager generated built-in rule `87201`, level `6`. The test validated the journald collection and rule path; it did not attempt to authenticate to Proxmox.

## 2. Detection details

| Field | Value |
|---|---|
| Wazuh rule | `87201` |
| Description | Proxmox VE authentication failed. |
| Wazuh level | `6` |
| Agent | `proxmox-host` (`003`) |
| Host address | `192.168.68.50` |
| Parsed username | `root` (from `root@pam`) |
| Test source address | `203.0.113.25` (documentation-only test address) |
| Source | `journald` |
| Wazuh timestamp | `2026-11-25T08:23:25.655+0000` |

## 3. Synthetic event

```text
Nov 25 08:23:24 derrick pvedaemon[336037]: authentication failure; rhost=::ffff:203.0.113.25 user=root@pam msg=authentication error
```

The message was written with a `logger` command. No login was attempted and no account was locked.

## 4. Wazuh result

- Decoder: `pvedaemon`
- Rule: `87201`
- Parsed source: `::ffff:203.0.113.25`
- Parsed user: `root`
- Agent: `003`, `proxmox-host`
- Manager: `wazuh-server`

## 5. Assessment and response

The test passed. It verifies telemetry transport and rule matching only. No containment or recovery action was applicable.

## 6. Recommendations

- For real authentication alerts, compare the source with an approved administrative-device inventory.
- Correlate failed attempts with successful logins and Proxmox access logs.
- Identify the owner of internal client `192.168.68.52`, which appeared in periodic successful Proxmox ticket requests during a separate review.
