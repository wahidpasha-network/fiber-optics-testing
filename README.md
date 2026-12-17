<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:451A03,100:F59E0B&height=190&section=header&text=Fiber%20Optics%20Testing&fontSize=42&fontColor=ffffff&desc=OTDR%20%7C%20OSA%20%7C%20Fiber%20Microscope%20%7C%20LSPM&descSize=19&descAlignY=66&animation=fadeIn" width="100%"/>
</div>

# 🔦 Fiber Optics Testing — Technical Lab Notes

By **Wahid Pasha**, Network Engineer, Riyadh, Saudi Arabia.  
Practical notes on testing, inspecting and certifying optical fiber links. No client data or confidential configurations are included.

> ⚠️ **Safety first:** Never look directly into a fiber or connector. Live DWDM/transport fibers carry invisible infrared laser light that can permanently damage eyes. Always verify with a power meter, use proper caps, and follow laser safety procedures.

---

## 1. OTDR — Optical Time Domain Reflectometer

The OTDR sends light pulses into the fiber and measures backscattered/reflected light over time. From one end, it shows the complete fiber characterisation:

- **Total length** and distance to every event
- **Splice loss** and **connector loss** at each event
- **Reflectance** (connectors, breaks, mechanical splices)
- **Fiber attenuation** (dB/km) per section
- **Fault location** — break, bend, bad splice, dirty connector

### Key OTDR Settings
| Parameter | How to Choose |
|---|---|
| Wavelength | 1310 nm / 1550 nm for characterisation; **1625/1650 nm for live-fiber testing** (outside traffic band) |
| Pulse width | Short pulse = better resolution, short range. Long pulse = long range, larger dead zone |
| Range | Set slightly above total fiber length |
| Averaging time | Longer averaging = cleaner trace, lower noise |
| IOR (Index of Refraction) | Must match fiber type, otherwise distance measurement will be wrong |
| Launch / receive fiber | Removes OTDR dead zone at start/end; essential to measure first/last connector |

### Reading the Trace
- **Step down, no reflection** → splice or bend loss
- **Spike + step down** → connector or mechanical splice
- **Spike, then trace ends** → fiber break / open end
- **Higher loss at 1550 nm than 1310 nm** → macrobend (bend-sensitive)
- **Ghost event** → strong reflection repeating at multiples of distance; check connectors

### Typical Acceptance Values (reference)
- Fusion splice loss: **≤ 0.1 dB** (typical target)
- Connector pair loss: **≤ 0.5 dB**
- Single-mode attenuation: ~**0.35 dB/km @1310 nm**, ~**0.22 dB/km @1550 nm**

### OTDR Software
| Vendor | Software / Platform |
|---|---|
| EXFO | FastReporter / FTB / MaxTester — trace analysis, reporting |
| VIAVI | T-BERD / MTS, FiberCable-2, StrataSync — trace viewing & cloud reporting |
| Yokogawa | AQ-series OTDR viewer software |
| AFL / Fujikura | TRM / reporting software for Fujikura OTDRs |

Reports are saved in **.SOR (Telcordia)** format so traces can be opened and compared in different vendor software.

---

## 2. Fiber Inspection Microscope

A fiber microscope (inspection probe) magnifies the connector end-face (200x–400x) to check for dirt, scratches, pits and damage **before** connecting or testing.

**Golden rule: Inspect → Clean → Inspect again → Connect.**

- Dirty connector is the **No. 1 cause** of fiber link problems
- One mating with a dirty connector can permanently scratch both end-faces
- Cleaning: dry one-click cleaner first; if still dirty, wet-to-dry cleaning with approved fluid and lint-free wipes

### Pass/Fail Standard — IEC 61300-3-35
Automated probes analyse zones of the end-face (core, cladding, adhesive, contact zone) and give an automatic **PASS / FAIL** result based on defect size and count in each zone.

### Microscope Software
| Vendor | Probe + Software |
|---|---|
| EXFO | FIP-400B probe + **ConnectorMax2** (auto pass/fail, report saving) |
| VIAVI | FiberChek / P5000i probe + **FiberChekPRO** software |
| AFL | FOCIS Flex / FOCIS Duel + AFL inspection software |
| Senko / NTT-AT | Neocheck / FOCIS-type probes with vendor software |

Save inspection images with the test report as proof of connector condition at handover.

---

## 3. OSA — Optical Spectrum Analyzer

An OSA measures optical power **versus wavelength**. In DWDM networks it is the main tool to see every channel on the fiber at the same time.

### Uses of OSA
- **Channel count and wavelength** — verify each DWDM channel is on the correct ITU grid wavelength
- **Channel power** — power of every individual wavelength
- **OSNR (Optical Signal-to-Noise Ratio)** — signal quality; low OSNR = high BER risk
- **Channel flatness / tilt** — power difference between first and last channel after amplifiers
- **ASE noise floor** from optical amplifiers (EDFA)
- **Detecting** missing channels, extra/unwanted wavelengths, laser drift, and filter problems
- **Commissioning and acceptance** of DWDM links, and fault isolation during live troubleshooting

### Typical OSA Checks
1. Connect OSA to the monitor port (MON) of the amplifier / FIU — never disconnect live traffic to measure
2. Set span to cover C-band (approx. 1525–1565 nm), resolution bandwidth per vendor procedure
3. Record channel powers, OSNR per channel, and total power
4. Compare with design/commissioning values — investigate any channel with abnormal power or OSNR

Common OSA platforms: **EXFO FTB-5240 / OSA**, **VIAVI OSA-500**, **Yokogawa AQ6370 series**, **Anritsu MS9740**.

---

## 4. LSPM — Light Source & Power Meter

- Measures **end-to-end insertion loss** of a fiber link (the true loss the system sees)
- Reference (zero) the meter with reference cords first, then measure
- Test at 1310 nm and 1550 nm, both directions where required
- Compare result with **loss budget**: fiber loss + splice loss + connector loss + margin

## 5. VFL — Visual Fault Locator
Red laser (650 nm) for short-distance fault finding: breaks, bad splices, tight bends and connector problems glow red. Useful in patch panels and ODFs. Not for long-distance or live traffic fibers.

---

## 6. Complete Fiber Test Workflow
1. **Inspect** all connectors with microscope → clean → re-inspect (PASS)
2. **LSPM** end-to-end loss at 1310/1550 nm → compare with loss budget
3. **OTDR** trace both directions, with launch/receive fiber → analyse events
4. For DWDM/live links: **OSA** channel power + OSNR from monitor port
5. Save reports: .SOR traces, inspection images, loss results, OSA screenshots
6. Document fiber ID, route, length, loss, events and pass/fail result

## Author
**Wahid Pasha** — Network Engineer, Riyadh, Saudi Arabia  
GitHub: [@wahidpasha-network](https://github.com/wahidpasha-network)
