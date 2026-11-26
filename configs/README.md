# Configuration excerpts

This directory contains **sanitized excerpts** from the lab configuration, not complete replacement configuration files.

- `wazuh/pihole-decoder.xml`: local decoder for Pi-hole Gravity block log lines.
- `wazuh/pihole-rule.xml`: custom rule `100102` for Pi-hole blocked-domain events.
- `wazuh/auditd-custom-rules.xml`: custom Auditd rules `100100` and `100101`.
- `wazuh/firstvm-suricata-localfile.xml`: Wazuh Agent localfile entry for Suricata EVE JSON.
- `wazuh/proxmox-journald-localfile.xml`: Wazuh Agent journald collection entry.

## Safety and deployment notes

1. Review the target file before editing it.
2. Back up the current configuration before changes.
3. Merge the snippets into the appropriate existing XML file; do not overwrite the entire `ossec.conf`, decoder file, or rules file with a snippet.
4. Ensure XML elements are placed inside the correct parent element and there are no duplicate localfile entries.
5. Validate manager-side changes with `wazuh-analysisd -t` and test sample records with `wazuh-logtest`.
6. Restart the relevant component only after validation.
7. Do not commit credentials, enrollment passwords, certificates, private keys, tokens, or complete local config exports.

These snippets reflect the configuration described in the project notes. Re-check them against the current live configuration before deployment.
