# TEST-001 — Pi-hole Gravity blocked-domain event

> Classification: Benign DNS filtering event / telemetry validation  
> Status: Closed (detection path verified)  
> Date: 2026-11-25

## 1. Executive summary

Pi-hole Gravity blocked a DNS request for `googleads.g.doubleclick.net`. The Raspberry Pi log showed a Gravity response of `0.0.0.0`, and Wazuh generated custom alert `100102` from Agent `002`. This demonstrates end-to-end DNS block event collection. It does not, by itself, show that the client or domain was compromised.

## 2. Detection details

| Field | Value |
|---|---|
| Wazuh rule | `100102` |
| Wazuh level | `5` |
| Agent | `raspberry-pi` (`002`) |
| Host address | `192.168.68.55` |
| Domain | `googleads.g.doubleclick.net` |
| Gravity response | `0.0.0.0` |
| Source log | `/home/pi/docker/pihole/logs/pihole.log` |
| Wazuh alert timestamp | `2026-11-25T07:27:44.792+0000` |

## 3. Source evidence

```text
Nov 25 02:27:43 dnsmasq[52]: query[A] googleads.g.doubleclick.net from 192.168.68.55
Nov 25 02:27:43 dnsmasq[52]: gravity blocked googleads.g.doubleclick.net is 0.0.0.0
```

The DNS lookup from the Pi returned `0.0.0.0` for the blocked domain.

## 4. Wazuh result

- Decoder: `pihole-gravity-block`
- Parsed fields: `data.url=googleads.g.doubleclick.net`, `data.extra_data=0.0.0.0`
- Rule: `100102`
- Agent: `002`, `raspberry-pi`
- Source location: `/home/pi/docker/pihole/logs/pihole.log`

## 5. Assessment

The observed behavior is consistent with Pi-hole's configured DNS filtering. No evidence of compromise was established by this event alone.

## 6. Response

No containment or remediation was required. The event was retained as evidence that Pi-hole logging, the custom decoder/rule, and central Wazuh delivery functioned.

## 7. Recommendations

- Review repeated blocked-domain activity if a client begins requesting unusual domains at high volume.
- Correlate DNS events with endpoint and network events before declaring an incident.
- Do not classify every Gravity block as malicious activity.
