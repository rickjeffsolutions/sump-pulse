# CHANGELOG

All notable changes to SumpPulse Enterprise will be documented here.

---

## [2.4.1] - 2026-04-30

- Fixed a race condition in the hydrostatic pressure threshold evaluator that was occasionally double-firing claim submissions to carrier APIs (#1337) — this was a bad one, apologies to anyone who got duplicate claim drafts
- Patched the sump pump failure state detector to handle the edge case where a pump reports `UNKNOWN` status instead of `FAULT`; turns out some older Zoeller units do this and we were just silently dropping those events
- Performance improvements

---

## [2.4.0] - 2026-03-14

- Rewrote the portfolio dashboard aggregation layer to stop timing out on property sets above ~300 units; humidity delta calculations were being done in the wrong place and it was killing the DB (#892)
- Added configurable claim auto-filing delay windows per carrier — some adjusters kept complaining that sub-60-second filings were getting flagged by their intake systems, so now you can dial that in per integration
- Intrusion data pipeline now retains raw sensor telemetry for 90 days instead of 30, mostly because someone asked and it wasn't actually that hard
- Minor fixes

---

## [2.3.2] - 2025-12-02

- Emergency patch for the Travelers and Zurich carrier API connectors after their auth token format changed with zero notice (#441); if you were seeing `401 - Unexpected token structure` in your logs around Nov 28th, this is why
- Tightened up the humidity delta baseline logic so it stops generating false-positive intrusion flags in buildings with indoor pools — this was way more common an edge case than I expected when I built that feature

---

## [2.3.0] - 2025-10-09

- Initial release of multi-carrier claim routing; you can now define fallback carriers per property if the primary API is unreachable, which honestly should have been in from the start
- Facility manager role now gets a per-sensor override panel so they can suppress noisy sensors during scheduled maintenance windows without bugging admins
- Rewired how the sump pump telemetry poller handles backpressure from slow IoT gateways — the old approach was just wrong and I'm not going to pretend otherwise
- Performance improvements