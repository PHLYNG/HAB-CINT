# Flight Readiness Review (FRR) Matrix — HAB CINT Guide

This Flight Readiness Review (FRR) Matrix translates the Verification and Validation (V&V) baseline into a user-facing, binary **Go / No-Go** gate checklist for student teams and faculty reviewers. Every item below must record an objective, measurable result and receive a **GO** before launch commitment—verbal waivers are not permitted.

---

## Mission & Payload Identification

| Field | Entry |
| :--- | :--- |
| **Team / Course (e.g., AE-150)** | |
| **Payload Name / ID** | |
| **Target Launch Date** | |
| **Total BOM Cost (Cap: <= $100.00)** | $ |
| **Total Wet Payload Mass** | g |
| **Student Lead / Reviewer** | / |

---

## Gate 1: Sensor Calibration & Timekeeping

Complete all benchtop calibrations and load offset corrections into flight firmware prior to final enclosure assembly.

| Gate ID | Req Ref | Check Item | How to Verify | Pass / Fail Threshold (GO Criteria) | Measured Value | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1.1** | REQ-CAL-100 | Calibration Tables Loaded | Inspect flight firmware & bench calibration logs | Offset/drift curves documented and compiled into flight code | | `[ ] GO` / `[ ] NO-GO` |
| **1.2** | REQ-CAL-110 | Thermal Sensor Accuracy | Dry-ice thermal rig vs. calibrated reference probe | Readings within **±1.0°C** across **-60°C to +25°C** | °C max error | `[ ] GO` / `[ ] NO-GO` |
| **1.3** | REQ-CAL-120 | Barometric Pressure Baseline | Benchtop read vs. regional NWS METAR baseline | Measured pressure within **±1.5 hPa** of NWS baseline | hPa delta | `[ ] GO` / `[ ] NO-GO` |
| **1.4** | REQ-CAL-130 | IMU Static Alignment | Level surface plate & 6-position static check | 3-axis vector sum = **1.00 g ± 0.05 g**; null-rate bias zeroed | g | `[ ] GO` / `[ ] NO-GO` |
| **1.5** | REQ-CAL-140 | Real-Time Clock (RTC) Drift | 4.0-hour continuous run vs. UTC network time | Timestamp drift **<= ±1.0 second** over 4.0 hours | s drift | `[ ] GO` / `[ ] NO-GO` |

---

## Gate 2: Hardware, Power, & Workmanship Integration

Verify electrical integrity, endurance, storage reliability, and mechanical robustness before environmental stress screening.

| Gate ID | Req Ref | Check Item | How to Verify | Pass / Fail Threshold (GO Criteria) | Measured Value | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **2.1** | REQ-INT-200 | Budget & Mass Compliance | Audit itemized BOM receipts & weigh on calibrated gram scale | Total BOM **<= $100.00**; mass within launch provider / FAA limits | $ / g | `[ ] GO` / `[ ] NO-GO` |
| **2.2** | REQ-INT-210 | Electrical Continuity & Logic | Multimeter & oscilloscope bench probing | **Zero** line-to-line shorts; clean **3.3V / 5.0V** logic transitions | V | `[ ] GO` / `[ ] NO-GO` |
| **2.3** | REQ-INT-220 | Battery Endurance (Under Load) | Continuous discharge test under full active payload load | Regulated rails hold nominal voltage for **>= 4.0 hours** (>= 150% flight time) | min / V | `[ ] GO` / `[ ] NO-GO` |
| **2.4** | REQ-INT-230 | Endurance Data Logging | 4.0-hour bench run + eject MicroSD and inspect on PC | **>= 14,400** consecutive frames (**>= 1 Hz**); zero bus lockups, resets, or FAT32 corruption | frames | `[ ] GO` / `[ ] NO-GO` |
| **2.5** | REQ-INT-240 | Soldering & Structural QA | Optical magnification check & calibrated pull-force gauge | **100%** solder joints pass visual QA; harnesses pass **10 N** pull test without detachment | N | `[ ] GO` / `[ ] NO-GO` |

---

## Gate 3: Environmental Stress Screening

Mandatory ground-simulation gates confirming payload survival in stratospheric conditions.

| Gate ID | Req Ref | Check Item | How to Verify | Pass / Fail Threshold (GO Criteria) | Measured Value | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **3.1** | REQ-ENV-310 | Cold-Soak Survival | Insulated dry-ice thermal test rig with internal/external probes | Continuous valid telemetry logging for **60 minutes** at **-60°C** external ambient; zero brownouts or lockups | min @ °C | `[ ] GO` / `[ ] NO-GO` |
| **3.2** | REQ-ENV-320 | Low-Pressure Stability | Vacuum bell jar chamber with calibrated pressure gauge | Stable sensor operation down to **0.26 hPa**; zero enclosure rupture, delamination, arcing, or outgassing damage | hPa | `[ ] GO` / `[ ] NO-GO` |

---

## Gate 4: Launch-Day Pad Readiness & Recovery Prep

Complete at the launch site immediately prior to sealing the enclosure and committing to balloon inflation.

| Gate ID | Req Ref | Check Item | How to Verify | Pass / Fail Threshold (GO Criteria) | Measured Value | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **4.1** | REQ-ENV-330 / CMP-3122 | Pad-Side Battery Load Voltage | Inline voltage check while all avionics/sensors are actively powered | Under-load bus voltage meets nominal charged floor (no open-circuit-only checks) | V under load | `[ ] GO` / `[ ] NO-GO` |
| **4.2** | REQ-ENV-330 / CMP-3122 | Live Telemetry & SD Init | Power on payload, confirm active stream, verify freshly formatted FAT32 SD card | Sensors streaming at **>= 1 Hz**; SD card initialized and writing clean log file | Hz / File OK | `[ ] GO` / `[ ] NO-GO` |
| **4.3** | REQ-ENV-330 / CMP-3122 | Emergency Field Kit Contents | Physical inventory inspection of launch-day field kit | All required tools, spare batteries, fasteners, and sealing supplies present | Kit Verified | `[ ] GO` / `[ ] NO-GO` |
| **4.4** | REQ-ENV-340 | Recovery & Post-Flight Readiness | Verify recovery tracking gear and post-flight extraction workflow | Tracking/recovery equipment operational; team briefed on SD extraction and data integrity check | Verified | `[ ] GO` / `[ ] NO-GO` |

---

## Final Flight Clearance Sign-Off

**Clearance Rule:** Flight clearance is granted **only** if 100% of gates above are marked **GO** with zero unmitigated **NO-GO** items. Any **NO-GO** item must be resolved, re-verified, and documented before launch commitment.

- **Final Verdict:** `[ ] FLIGHT CLEARED (GO)` | `[ ] LAUNCH HOLD (NO-GO)`
- **Unmitigated Issues / Notes:** ________________________________________________________
- **Student Team Lead Signature:** _________________________ **Date / Time:** ____________
- **Faculty / Launch Director Signature:** ____________________ **Date / Time:** ____________