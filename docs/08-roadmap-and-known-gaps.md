# 08 — Roadmap and Known Gaps

## Completed / verified

- [x] Stable private lab addresses configured for the main nodes.
- [x] Wazuh all-in-one server deployed (version observed: `4.14.10`).
- [x] Wazuh Agents active on `firstvm`, Raspberry Pi, and Proxmox.
- [x] Pi-hole blocked-domain decoder/rule `100102` tested end to end.
- [x] Suricata EVE JSON collection configured on `firstvm` and verified in Wazuh.
- [x] Proxmox journald collection verified.
- [x] Built-in Proxmox authentication rule `87201` tested end to end with a synthetic event.
- [x] Built-in SSH invalid-user rule `5710` tested end to end with a synthetic event.
- [x] Suricata alert rule `86601` observed in Wazuh.
- [x] Five actual visualization objects created.
- [x] HOME SOC dashboard created.

## Follow-up validation

- [ ] Validate every dashboard panel renders correctly with current data.
- [ ] Re-test Auditd custom rules `100100` and `100101` end to end.
- [ ] Verify successful SSH login detection; the seven-day query previously returned no matches.
- [ ] Identify and confirm the owner/purpose of `192.168.68.52`, which performed periodic Proxmox web ticket requests.
- [ ] Decide whether to collect `/var/log/pveproxy/access.log` centrally. It is not confirmed as a Wazuh localfile source at present.
- [ ] Check that Suricata signatures and rules are current and document the update procedure.
- [ ] Build incident playbooks and complete simulated incident investigations.

## Future enhancements

- [ ] Improve Proxmox management/API monitoring, including access-log parsing.
- [ ] Add alert-thresholding/correlation for repeated failed logins.
- [ ] Consider network traffic mirroring or sensor placement if broader LAN visibility is required.
- [ ] Add controlled notifications for selected high-priority detections.
- [ ] Document backup and recovery for Wazuh configuration and index data.
- [ ] Add dashboard screenshots after redacting internal details that should not be public.
- [ ] Develop a final project report and portfolio write-up.

## Important constraints

- Suricata sees only traffic available to `firstvm`'s `ens18` interface; current design is not a full-LAN packet sensor.
- Suricata alert records observed `action: allowed`; the current use is IDS/monitoring, not proof of inline blocking.
- Wazuh Manager `logall` and `logall_json` were both `no`; raw event archiving was intentionally left disabled.
- The device at `192.168.68.52` has not been conclusively identified.
- Some Auditd custom rules were syntax-validated but need a fresh end-to-end alert test.
