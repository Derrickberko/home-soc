# 06 — HOME SOC Dashboard

## 1. Dashboard purpose

The HOME SOC dashboard is intended to provide a single Wazuh view of alert volume, severity, authentication sources, Suricata detections, and Pi-hole blocked domains.

Dashboard name used:

```text
HOME SOC - Security Operations Center
```

Index pattern used for visualizations:

```text
wazuh-alerts-*
```

Default review time range used during setup: Last 24 hours.

## 2. Saved visualizations

These five objects were recreated using the actual Visualize workflow and saved as visualization objects. Earlier attempts saved Discover searches with similar names; those saved searches were left intact and should not be confused with the actual visualization objects.

### Panel 1 — SOC - Alerts by Agent

- Visualization: horizontal bar
- Metric: Count
- Bucket: Terms on `agent.name`
- Order: Count descending
- Size: 10

### Panel 2 — SOC - Security Alerts by Level

- Visualization: vertical bar
- Metric: Count
- Bucket: Terms on `rule.level`
- Order: Count descending
- Size: 16

### Panel 3 — SOC - Top Authentication Source IPs

- Query: `rule.groups: authentication_failed`
- Visualization: horizontal bar
- Metric: Count
- Bucket: Terms on `data.srcip`
- Order: Count descending
- Size: 10

### Panel 4 — SOC - Top 10 Suricata Threat Signatures

- Query: `rule.groups: suricata`
- Visualization: horizontal bar
- Metric: Count
- Bucket: Terms on `data.alert.signature`
- Order: Count descending
- Size: 10
- If the selected field is not aggregatable in the installed dashboard mapping, inspect whether a `.keyword` field is available.

### Panel 5 — SOC - Top 10 Pi-hole Blocked Domains

- Query: `rule.id:100102`
- Visualization: horizontal bar
- Metric: Count
- Bucket: Terms on `data.url`
- Order: Count descending
- Size: 10
- If the selected field is not aggregatable in the installed dashboard mapping, inspect whether a `.keyword` field is available.

## 3. Assembly workflow

The actual workflow used was:

1. Create and save each chart from the Visualize application.
2. Verify the saved object has type `Visualization` in Dashboard Management → Saved Objects.
3. Open Dashboards and create/edit the HOME SOC dashboard.
4. Use Add / Add existing to select the saved visualization objects.
5. Arrange the panels and save the dashboard.

A saved Discover search is a different object type and may not appear as an addable visualization panel. Confirm the object type before troubleshooting panel selection.

## 4. Validation checklist

The dashboard was reported as created. The following checks should still be completed and recorded:

- [ ] All five panels are visible on the dashboard.
- [ ] Each panel renders without a field-mapping or aggregation error.
- [ ] Time picker is set to an appropriate range (for example, Last 24 hours).
- [ ] Dashboard refresh behavior is understood and does not create unnecessary load.
- [ ] `agent.name` chart shows the expected endpoint/manager identities when alerts exist in the selected time period.
- [ ] Authentication IP panel is filtered to `authentication_failed` events and handles missing `data.srcip` values.
- [ ] Suricata panel displays actual alert signatures, not non-alert EVE event types.
- [ ] Pi-hole panel displays domains from rule `100102`.
- [ ] Dashboard is saved after layout changes.

## 5. Interpretation notes

- Counts represent alerts in the selected time range, not necessarily unique incidents.
- A single network flow can create multiple Suricata events.
- Repeated DNS block events may be ordinary ad/tracker filtering, not evidence of compromise.
- A higher Wazuh level should prompt investigation; it is not proof by itself that a host was compromised.
