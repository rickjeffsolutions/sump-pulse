# SumpPulse Enterprise — System Architecture Overview

> last updated: 2026-03-04 (probably outdated already, ask Renata if something looks wrong)
> version: 2.3.1 (the changelog says 2.3.0 but I bumped a thing, whatever)

---

## Overview

ok so the basic idea is: sensor in basement → we know before you do → claim filed → money moves.
Simple in theory. An absolute disaster in practice because carrier APIs were apparently designed by people
who hate other people.

This doc covers the happy path and the three main failure modes we've actually hit in prod.
There are probably more. Theo found a new one last Tuesday (#CR-2291, still open as of this writing).

---

## High-Level Data Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CUSTOMER PREMISES                                │
│                                                                         │
│   ┌──────────────┐     ┌──────────────┐     ┌──────────────────────┐   │
│   │  SumpNode v3 │────▶│  Edge Hub    │────▶│  LTE/WiFi Gateway    │   │
│   │  (moisture)  │     │  (filters,   │     │  (heartbeat every    │   │
│   │              │     │   debounce)  │     │   47s — don't ask)   │   │
│   └──────────────┘     └──────────────┘     └──────────┬───────────┘   │
│                                                         │               │
└─────────────────────────────────────────────────────────────────────────┘
                                                          │ TLS 1.3
                                                          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         INGESTION LAYER                                 │
│                                                                         │
│   ┌──────────────────┐     ┌────────────────────┐                       │
│   │  MQTT Broker     │────▶│  Event Normalizer  │                       │
│   │  (Mosquitto,     │     │  (Go service,      │                       │
│   │   clustered x3)  │     │   sump-normalize)  │                       │
│   └──────────────────┘     └─────────┬──────────┘                       │
│                                      │                                   │
└──────────────────────────────────────┼──────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        CORE PIPELINE                                    │
│                                                                         │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────────────────┐   │
│   │  Risk Engine │──▶│  Claims      │──▶│  Carrier Router          │   │
│   │  (Python,    │   │  Assembler   │   │  (the cursed one)        │   │
│   │   cringe but │   │  (Go)        │   │  see: carrier_router.go  │   │
│   │   it works)  │   │              │   │                          │   │
│   └──────────────┘   └──────────────┘   └──────────────┬───────────┘   │
│                                                         │               │
└─────────────────────────────────────────────────────────────────────────┘
                                                          │
                          ┌───────────────────────────────┼───────────────┐
                          │                               │               │
                          ▼                               ▼               ▼
                   ┌────────────┐                  ┌────────────┐  ┌────────────┐
                   │ Nationwide │                  │  Travelers │  │  Zurich    │
                   │  API v4.1  │                  │  SOAP :(   │  │  REST      │
                   │            │                  │            │  │  (alpha)   │
                   └────────────┘                  └────────────┘  └────────────┘
```

---

## Component Breakdown

### SumpNode v3 (Hardware)

ESP32-based sensor pod. Measures:
- moisture (capacitive, 3 probes at different heights)
- sump pump duty cycle
- ambient temp/humidity (for false positive reduction — cold pipes sweat, yes we learned this the hard way)
- battery voltage

Firmware is in `/firmware/sumpnode/`. Vasek owns this. Don't touch the calibration constants
without talking to him first. The 847 offset in `moisture_cal.c` is calibrated against something
real I just can't remember what anymore.

> **NOTE**: v2 nodes are still deployed at ~18% of customer sites. They speak a slightly different
> MQTT schema. The normalizer handles this. Sort of. See JIRA-8827.

### Edge Hub

Raspberry Pi 4 running our edge daemon (`sump-edge`, Rust). Does:
- local deduplication (the sensor sends duplicates, always has, unclear why)
- first-pass anomaly detection (simple threshold, not the fancy model)
- buffers up to 72h if internet drops

The 72h number came from a requirements doc that Fatima wrote in 2024. I think it was arbitrary.
It's fine.

### Event Normalizer (`sump-normalize`)

Converts both v2 and v3 sensor schemas into our internal `SensorEvent` protobuf. Also enriches
with policy data via a synchronous call to the Policy Service. Yes, synchronous. I know. It's on
the list. (#441, open since forever)

```
SensorEvent {
  device_id: string
  customer_id: string
  event_type: MOISTURE_THRESHOLD | PUMP_FAULT | BATTERY_LOW | ...
  severity: 0-100
  timestamp_utc: int64
  raw_payload: bytes
  policy_snapshot: PolicySnapshot  // добавили в v2.1, не убирать
}
```

### Risk Engine

Python (FastAPI). Wraps an XGBoost model trained on ~4 years of claims data.
Model version: `sump_risk_v7_2025Q4.pkl`

Takes a `SensorEvent`, returns a `RiskScore` with a confidence interval and a recommended action:
`FILE_NOW | MONITOR | ALERT_ONLY | IGNORE`

> The model was trained without data from Texas. Long story. Don't demo it to Texas customers until
> we fix this — Priya knows the details.

Threshold for `FILE_NOW` is currently 0.73. This was tuned in a meeting I was not in.
There's a feature flag `RISK_THRESHOLD_OVERRIDE` if you need to change it per-customer.

### Claims Assembler

Takes `RiskScore + SensorEvent + PolicySnapshot` and builds a carrier-specific claim payload.
Each carrier has its own template (see `/templates/carriers/`). This is painful. It will always
be painful.

Implements idempotency via a `claim_fingerprint` (SHA-256 of device_id + event_ts + policy_id).
Duplicate events within a 6-hour window are collapsed. We used to use 4 hours but State Farm had
a thing. Don't ask.

### Carrier Router

The fun part (it is not fun).

```
┌─────────────────────────────────────┐
│         Carrier Router              │
│                                     │
│  ┌─────────┐   retry w/ exp backoff │
│  │ Queue   │──────────────────────▶ carrier API
│  │ (Redis) │                        │
│  └─────────┘   on 4xx: dead-letter  │
│                on 5xx: retry x5     │
│                on timeout: cry      │
└─────────────────────────────────────┘
```

Travelers still uses SOAP. I have accepted this. The `travelers_adapter.go` file has a comment
from 2024 that says "TODO: they're moving to REST next quarter" — spoiler, they did not.

Zurich REST integration is in alpha. Works in staging. Mildly terrifying in prod. Monitoring
dashboard: `https://grafana.internal/d/zurich-alpha` (ask Dmitri for access).

---

## Failure Modes We've Actually Hit

### 1. Sensor Flood (heh) During Storm Events

When a storm hits a metro area, hundreds of nodes fire simultaneously. The MQTT broker handles
this fine. The Policy Service does not. We added a local cache in the normalizer after the
incident on 2025-11-03. See post-mortem in Confluence (lol good luck finding it).

### 2. Carrier API Brownouts

Nationwide's v4 API has a... quirk... where it returns 200 with an error body. The adapter
now checks for `"status": "REJECTED"` inside a 200 response. это не моя вина.

### 3. Duplicate Claims

The fingerprint window (see above) usually prevents this. Usually. There's a known edge case
when the clock on a v2 node drifts. Ticket CR-2291 open since March 14. Blocked on firmware
update rollout.

---

## Observability

- **Metrics**: Prometheus + Grafana. Main dashboard: `sump-prod-overview`
- **Traces**: Jaeger. Service names are inconsistent (sorry, we named things at different times)
- **Logs**: Loki. Structured JSON except for the firmware logs which are... a journey
- **Alerts**: PagerDuty. On-call rotation in Notion. Theo is primary this week, good luck Theo

---

## Security Notes

All sensor comms are TLS 1.3. Device certs rotated annually (automated, mostly).
API keys for carriers are in Vault at `secret/carriers/`. Do NOT hardcode them.

<!-- TODO: audit the old config files, I think there might be some keys in /config/legacy/ still -->

The customer PII handling is covered in a separate doc (`docs/pii_handling.md`) that I keep
meaning to update. It's mostly accurate.

---

## What This Doc Doesn't Cover

- Billing pipeline (talk to Renata)
- The mobile app (entirely separate repo, `sump-pulse-app`, entirely separate chaos)
- Compliance stuff — SOC 2 audit notes are in the Google Drive folder nobody can find
- The "premium prediction" feature that marketing keeps demoing and engineering keeps saying is
  "almost ready" (블록됨, has been for a while)

---

*se hai domande, chiedi in #sump-backend — non rispondo alle DM dopo mezzanotte (è mezzanotte)*