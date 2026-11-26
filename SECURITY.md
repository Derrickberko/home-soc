# Security and public-repository hygiene

Before publishing this repository publicly:

- [ ] Confirm there are no passwords, API tokens, Wazuh registration/enrollment passwords, session cookies, or private keys.
- [ ] Do not commit `/var/ossec/etc/client.keys`, TLS private keys, certificates with private material, or Wazuh installation archives containing credentials.
- [ ] Do not commit raw `/var/log/*` files, full `alerts.json`, `archives.json`, `eve.json`, or complete audit logs.
- [ ] Review screenshots for browser address bars, tokens, usernames, email addresses, internal hostnames, and other identifying details.
- [ ] Decide whether to keep the private RFC1918 lab addresses (`192.168.68.x`) in a public repository or replace them with placeholders.
- [ ] Keep the documentation-only test address `203.0.113.25` labelled as synthetic.
- [ ] Confirm any custom rules or configuration excerpts contain no secrets and do not replace full live configuration files.
- [ ] Review commit history before making the repository public; deleting a secret from the latest commit does not remove it from earlier commits.

## Reporting

Do not publish exploitable vulnerabilities, credentials, or sensitive production data. For an issue involving this public documentation, open a repository issue without including secrets or sensitive log data.
