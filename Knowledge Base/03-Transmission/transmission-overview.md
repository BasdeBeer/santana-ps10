# Transmission Overview (Service Manual Section 7)

Short summary only. Details, procedures and torque tables are in the files listed at the bottom.

## Driveline Summary

| Item | Value | Source |
|------|-------|--------|
| Gearbox | LT-85, manual, 5 forward speeds (all synchronised) + reverse | Service Manual 7A-2; Owner's Manual 11-3 |
| Transfer box | Two ranges, "high" and "low" (not synchronised). High: rear-wheel drive or 4WD; low: 4WD only | Service Manual 7D-2; Owner's Manual 11-3 |
| Differentials | Hypoid, front and rear, ratio 43:11 (3.909) | Service Manual 7E-2; Owner's Manual 11-3 |
| Clutch | Dry single plate, diaphragm spring, hydraulic operation | Service Manual 7C-2 |

## Ratios

Gearbox (Service Manual 7A-2, total reduction ratio): R 3.820, 1st 3.647, 2nd 2.179, 3rd 1.435, 4th 1.000, 5th 0.795.
The Owner's Manual (11-3) lists 1st 3.650, 2nd 2.181, 3rd 1.436, 4th 1, 5th 0.795, R 3.718.

Transfer box: high range 1.192 : 1, low range 3.320 : 1 (Owner's Manual 11-3). The Service Manual table on 7D-2 gives the same two values (1.192 and 3.319) but prints them under swapped "HIGH"/"LOW" headings; see `Transfer-Case/training-transfer.md`.

## Oils and Capacities (Service Manual Section 0B)

| Unit | Oil | Quantity | Source |
|------|-----|----------|--------|
| Gearbox | SAE 75W-90, API GL-4 (0B-15); fluids table 0B-33 says API-GL-5, ref. 791004 | 3,120 c.c. | 0B-15, 0B-33 |
| Transfer box | SAE 75W-90, API GL-4 (0B-16); fluids table 0B-33 says API-GL-5, ref. 791004 | 2,800 c.c. | 0B-16, 0B-33 |
| Front differential | SAE 80W-90, API GL-5, hypoid gear oil, ref. 791006 | 1,750 c.c. | 0B-17, 0B-33 |
| Rear differential | SAE 80W-90, API GL-5, hypoid gear oil, ref. 791006 | 2,500 c.c. | 0B-17, 0B-33 |
| Clutch hydraulic circuit | DOT-4, ref. 791007 | not given in the manual | 0B-19, 0B-33, 7C-15 |

The GL-4 / GL-5 contradiction for gearbox and transfer box oil is in the Service Manual itself (procedure pages vs. fluids table).

## Maintenance Schedule, Transmission Items (Service Manual 0B-2)

Normal driving conditions. I = inspect (correct, lubricate, clean, purge or tighten if necessary), R = replace. Intervals by km or months, whichever comes first (15,000 km = 12 months). The schedule repeats after 120,000 km.

| Item | 15 | 30 | 45 | 60 | 75 | 90 | 105 | 120 (x1000 km) |
|------|----|----|----|----|----|----|-----|-----|
| 3-1 Gearbox oil (I only after the first 15,000 km) | I | - | R | - | - | R | - | - |
| 3-2 Transfer box oil | I | - | I | - | - | I | - | - |
| 3-3 Differential groups oil (R only after the first 15,000 km) | R or I | - | I | - | - | I | - | - |
| 3-4 Transmission (propeller) shafts | - | - | I | - | - | I | - | - |
| 3-5 Clutch liquid | - | I | - | I | - | I | - | I |
| 3-6 Clutch pedal | - | I | - | I | - | I | - | I |
| 3-7 Visual control and operation | I | I | I | I | I | I | I | I |

Severe driving conditions (0B-3):
- Gearbox oil, transfer box oil, differential groups oil and rotating pivots (items 3-1, 3-2, 3-3, 4-5): replace every 30,000 km / 18,000 miles / 24 months (severe codes B, E, H, I).
- Propeller shafts (item 3-4): inspect every 15,000 km / 9,000 miles / 12 months (severe codes B, D, E, H, I).

## Detail Files

- Gearbox, Section 7A: `ZF-Gearbox/manual-transmission.md`
- Clutch, Section 7C: `Clutch/clutch.md`
- Transfer box, Section 7D: `Transfer-Case/training-transfer.md`
- Differentials, Section 7E: `Differentials/training-differentials.md`
- Front/rear axle shafts and propeller shafts, Section 4: `../06-Propeller-Shafts/propeller-shafts.md`
