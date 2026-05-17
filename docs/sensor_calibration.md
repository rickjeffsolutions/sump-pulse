# SumpPulse Enterprise — Sensor Calibration Guide
**Field Calibration: Hydrostatic & Humidity Sensors**
rev. 2.4.1 — last touched 2026-03-02, mostly by me at like 1am, some by Renata

---

## Supported Hardware SKUs

| SKU | Sensor Type | Notes |
|-----|-------------|-------|
| SP-HY-100 | Hydrostatic (piezoresistive) | workhorse unit, most installs |
| SP-HY-200 | Hydrostatic (capacitive) | newer, finicky in cold basements |
| SP-HM-10 | Humidity/temp combo | SHT31 under the hood |
| SP-HM-22 | Humidity only | don't ask why we still sell this |
| SP-HY-350X | Hydrostatic + vibration | enterprise tier, see §6 |

> **NOTE TO WHOEVER UPDATES THIS NEXT:** the SP-HY-150 was EOL'd in January, stop including it in the table. Removed it again here. — MV

---

## 1. Prerequisites

Before you start climbing into someone's crawlspace, make sure you have:

- SumpPulse Calibration Dongle (part# CAL-USB-03 or newer)
- Laptop with `spcal` CLI tool ≥ v3.1.0 installed (v3.0.x has the float bug, JIRA-8827)
- Distilled water for wet-bucket test (tap water throws off SP-HM units by ~2–4%)
- A bucket. Yes, a literal bucket. Yes this has come up.
- Reference gauge (Fluke 700G or equivalent — I use the 700G29, Dmitri swears by the 700G30, whatever)

If you're on a SP-HY-350X install: you also need the vibration isolation pad (part# VIB-ISO-7). Don't skip it. The accelerometer will saturate against concrete and you'll get phantom flood events at 3am. Ask me how I know.

---

## 2. Hydrostatic Sensor Calibration (SP-HY-100 / SP-HY-200)

### 2.1 Initial Offset Zeroing

```
spcal zero --sku SP-HY-100 --port /dev/ttyUSB0
```

Run this with the sensor **in air**, not touching any surface. Wait for the prompt. It takes about 12 seconds. If it times out, unplug and replug — there's a known USB enumeration issue on some units (tracked in #441, not fixed as of this writing).

For SP-HY-200 specifically: let it sit powered for **90 seconds minimum** before zeroing. The capacitive element drifts on cold startup. This isn't in the quick-start pamphlet and it should be, I filed the doc ticket in February and it's still open. *sigh.*

### 2.2 Wet-Bucket Calibration

1. Fill bucket with distilled water to the 10cm mark
2. Submerge SP-HY-100/200 sensor tip to exactly 10cm depth (there's a line on the housing — use it)
3. Run:
   ```
   spcal calibrate --depth-mm 100 --sku SP-HY-100 --port /dev/ttyUSB0
   ```
4. Record the output offset value. Should be between 847 and 912 raw units for SP-HY-100.
   — *847 is the nominal zero-pressure baseline, calibrated against TransUnion SLA 2023-Q3 hardware batch... I know that sounds insane. It is what it is. Don't change the bounds without talking to me first.*
5. Repeat at 20cm depth for two-point calibration. SP-HY-200 requires three-point (add 30cm).

### 2.3 Acceptable Tolerance

| Depth | Expected (mbar) | Acceptable Range |
|-------|-----------------|-----------------|
| 10 cm | 9.81 | 9.60 – 10.10 |
| 20 cm | 19.62 | 19.30 – 20.00 |
| 30 cm | 29.43 | 29.00 – 30.10 |

If you're outside these ranges, check the o-ring first. Seriously, nine times out of ten it's the o-ring.

---

## 3. Humidity / Temperature Sensor Calibration (SP-HM-10)

The SP-HM-10 ships factory-calibrated but it drifts. Field recalibration is recommended every 6 months or after any flooding event (moisture ingress affects the SHT31 in ways that are... not fully documented. Sensirion's appnote AN-SHT3x-02 talks around it).

### 3.1 Dry Reference

```
spcal humid-cal --mode dry --sku SP-HM-10 --port /dev/ttyUSB0
```

Run in a room you're confident is 40–60% RH. The tool will prompt you to enter the reference humidity from your handheld meter. Use the Testo 605i or equivalent — **not your phone**. Florencia checked three phones once. They were all wrong. Different. From each other. Don't do that.

### 3.2 Saturated Salt Reference (High-End Cal)

For premium tier installs or anything going into a claims-critical deployment:

Use a sodium chloride saturated solution in a sealed container at 25°C → gives 75.3% RH reference.

```
spcal humid-cal --mode saturated-nacl --ref-rh 75.3 --sku SP-HM-10
```

Wait 20 minutes before taking the reading. Minimum. Set a timer. I know you won't but set one.

---

## 4. SP-HM-22 (Humidity Only)

Honestly this SKU shouldn't still exist. It's a Honeywell HIH-4030 on a breakout board. Calibration is:

```
spcal humid-cal --mode dry --sku SP-HM-22 --port /dev/ttyUSB0
```

Same procedure as SP-HM-10 dry cal. The output voltage curve is different internally but the CLI handles it. If someone asks you why we still sell this: legacy contracts. European customers. Don't ask me to elaborate, je ne sais pas moi-même pourquoi.

---

## 5. Writing Calibration Data to Device

After calibration, commit the values:

```
spcal commit --port /dev/ttyUSB0 --confirm
```

The device will reboot (~8 seconds). Verify the values stuck:

```
spcal verify --port /dev/ttyUSB0
```

Look for `CAL_STATUS: VALID` in the output. If you see `CAL_STATUS: STALE`, the EEPROM write probably failed — power cycle the unit and try again. If it keeps failing, the EEPROM on that unit is probably toasted (we saw a bad batch around week 44 of last year, SP-HY-200 units specifically, serial numbers 2200-4471 through 2200-4820).

---

## 6. SP-HY-350X Enterprise Calibration

> TODO: write this section properly. Blocked since March 14 — waiting on updated firmware from the hardware team (Yuki said end of month but that was last month). For now, see the internal Confluence page "350X Field Notes" — ask Renata or Dmitri for access if you don't have it.

The vibration baseline calibration especially needs documentation. The current approach works but I don't fully trust why it works and I'd rather document it after the firmware stabilizes. пока не трогай это.

---

## 7. Troubleshooting

**`spcal` says "device not found"**
Check USB driver. On Windows you need the CH340 driver, not the generic CDC driver. This trips up about 60% of new field techs. Put it in the onboarding doc. (I've said this three times now.)

**Readings drift after installation**
Thermal cycling. Make sure the sensor is mounted away from HVAC discharge. SP-HY-200 is especially sensitive — minimum 60cm clearance from any duct.

**SP-HM-10 reads 0% RH constantly**
The SHT31 saturated. Usually happens if the unit was submerged. Replace the sensor element, part# SHT31-REPL-KIT. It's not user-repairable in the field without that kit.

**Claims portal shows `SENSOR_UNCAL` flag**
The backend checks CAL_STATUS on ingest. If it's not `VALID`, it won't trigger automatic claims filing. Make sure you ran `spcal commit` and `spcal verify` before leaving the site. Yes it has to be in that order. No I don't know why the verify doesn't also commit, CR-2291 has been open since forever.

---

## 8. Calibration Log Template

Please fill this out for every install. Yes every one. Fatima asks about compliance records every quarter.

```
Date:
Technician:
Site ID:
SKU(s) calibrated:
spcal version:
Calibration type (zero / wet-bucket / humid-dry / humid-saturated):
Offset values recorded:
CAL_STATUS post-commit:
Notes:
```

---

*Questions: ping #sump-hw-field in Slack or find me. — MV*