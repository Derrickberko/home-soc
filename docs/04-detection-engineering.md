# 04 — Detection Engineering and Rule Catalog

This document distinguishes custom local rules from Wazuh built-in rules.

## 1. Custom local rules

### Rule `100100` — Auditd persistence-related activity

Configured to match the Auditd decoder/parent rule `80700` when the Auditd key is `persistence`.

```xml
<rule id="100100" level="10">
  <if_sid>80700</if_sid>
  <field name="audit.key">persistence</field>
  <description>Security Alert: Persistence-related file activity detected by Auditd.</description>
  <group>auditd,persistence,</group>
</rule>
```

### Rule `100101` — Linux group added

The rule was updated to match the decoded Auditd event type `ADD_GROUP`.

```xml
<rule id="100101" level="10">
  <if_sid>80700</if_sid>
  <field name="audit.type">ADD_GROUP</field>
  <description>Security Alert: Linux group added to the system.</description>
  <group>auditd,account_changes,</group>
</rule>
```

Both custom rules were included in `local_rules.xml`, and Wazuh rule syntax validation passed. Because the earlier group-add test had a matching issue during development, rerun a current `wazuh-logtest` and live endpoint test before claiming these two rules as fully end-to-end verified.

### Pi-hole decoder — `pihole-gravity-block`

File: `/var/ossec/etc/decoders/local_decoder.xml` on the Wazuh Manager.

```xml
<decoder name="pihole-gravity-block">
  <prematch type="pcre2">gravity blocked</prematch>
  <regex type="pcre2" offset="after_prematch">^\s+(\S+)\s+is\s+(\S+)</regex>
  <order>url, extra_data</order>
</decoder>
```

The decoder extracts:

- `url`: blocked domain
- `extra_data`: Gravity response such as `0.0.0.0` or `NODATA`

### Rule `100102` — Pi-hole blocked-domain alert

File: `/var/ossec/etc/rules/local_rules.xml` on the Wazuh Manager.

```xml
<rule id="100102" level="5">
  <decoded_as>pihole-gravity-block</decoded_as>
  <description>Pi-hole: DNS request blocked by Gravity.</description>
  <group>pihole,dns,blocked_domain,</group>
</rule>
```

Validated with `wazuh-logtest`: the decoder extracted the domain and response and Phase 3 matched rule `100102`, level `5`. A live Pi-hole log entry was subsequently observed in `alerts.json` from Agent `002`.

## 2. Built-in Wazuh rules verified

| Rule | Decoder / source | Description | Level observed | Validation |
|---:|---|---|---:|---|
| `87201` | `pvedaemon` / Proxmox journald | Proxmox VE authentication failed | 6 | Synthetic event reached manager from Agent `003` |
| `5710` | `sshd` / journald | Attempt to log in using a nonexistent user | 5 | Synthetic event reached manager from Agent `003` |
| `86601` | JSON / Suricata EVE | Suricata alert | 3 | HTTP test events reached manager from Agent `001` |

The Suricata alert used EVE signatures including:

- `CYBER LAB TEST - HTTP traffic detected` (Suricata signature ID `1000001`)
- `ET INFO Python SimpleHTTP ServerBanner` (Suricata signature ID `2034636`)

## 3. Temporary rule removed

Rule `100103` and its temporary `proxmox-journal-test` decoder were used only to prove that Proxmox journald events reached the Wazuh Manager. The test passed and both temporary objects were removed. They are not part of the current detection catalog.

## 4. Rule validation commands

On the Wazuh Manager:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo /var/ossec/bin/wazuh-logtest
```

`wazuh-analysisd -t` checks manager rule/decoder configuration. `wazuh-logtest` can test a supplied sample event against decoders and rules. A logtest result alone does not prove live collection; end-to-end validation requires a real source event or a clearly labelled synthetic event to arrive in the manager's alert store.

## 5. Severity interpretation

Wazuh rule levels are not a standalone statement that an incident is confirmed. A rule level describes the configured alert priority. Analysts must inspect the source event, context, asset, and whether the event was a test, benign activity, or suspicious behavior before declaring an incident.
