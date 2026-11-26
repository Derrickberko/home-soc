# 07 — Incident Response Process

## 1. Objective

Use the Home SOC to practice a repeatable, evidence-based incident-response workflow. Each alert is triaged before it is called an incident. Controlled tests are documented as simulations, not real attacks.

## 2. Workflow

1. **Detect:** Identify a Wazuh alert and preserve its alert ID, timestamp, rule, agent, and full log.
2. **Triage:** Determine whether the alert is a test, expected activity, suspicious behavior, or a likely incident.
3. **Scope:** Identify affected host(s), source/destination IPs, accounts, processes, and related alerts.
4. **Investigate:** Review Wazuh alert details and the original source logs on the originating system.
5. **Assess impact:** Determine what could be affected and whether there is evidence of successful access or execution.
6. **Contain:** Choose a proportionate response. Do not automatically block or isolate systems based solely on one unverified alert.
7. **Eradicate and recover:** Remove the cause, restore safe operation, and verify system health.
8. **Document:** Record evidence, decisions, actions, and lessons learned.

## 3. Evidence handling

For each case, record:

- Exact timestamp and timezone (include UTC and local time when possible).
- Wazuh alert JSON or a sanitized relevant excerpt.
- Agent ID, agent name, and address.
- Wazuh rule ID, level, description, and groups.
- Original source log path and relevant log line(s).
- Source/destination addresses and ports, where present.
- Commands used to investigate and their outputs.
- Whether the event was synthetic, expected, or unverified.

Do not include passwords, API tokens, session cookies, private keys, or full unredacted logs in a public repository.

## 4. Incident report template

Copy [incident-reports/TEMPLATE.md](../incident-reports/TEMPLATE.md) for each new case.

Recommended classification:

- **Simulation:** deliberately generated test event.
- **Benign event:** expected activity that generated an alert.
- **Suspicious activity:** requires more evidence before a conclusion.
- **Confirmed incident:** validated unauthorized or harmful activity.

## 5. Initial case queue

- `TEST-001`: Pi-hole blocked-domain event — live filtering event; benign filtering behavior unless further evidence changes the assessment.
- `TEST-002`: Proxmox authentication-failure message — synthetic `logger` event; detection-path test only.
- `TEST-003`: SSH invalid-user message — synthetic `logger` event; detection-path test only.
- `TEST-004`: Suricata HTTP signature events — controlled lab HTTP traffic; detections were allowed, not blocked.

These cases and their limitations are recorded in the `incident-reports/` directory.
