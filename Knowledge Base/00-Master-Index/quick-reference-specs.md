# Santana PS10 - Quick Reference Specifications

Lookup values for vehicle 24-BX-HS, VIN VSFPSW20V00102375: common rail engine (plate 8140.43P; the Service Manual calls it 8140.43S), Bosch EDC MS6.3, ZF gearbox.

**Reading this file**

- Page references use the manuals' own notation. No prefix = Service Manual (e.g. 0B-2). OM = Owner's Manual. TM = Training Manual.
- "a to b" is a range (the manual prints "a ÷ b"). "±" is used only where the manual prints a tolerance.
- Where the manual has mechanical-injection and common-rail columns, the common rail value is given.
- Where the manuals contradict themselves, both values are shown with their pages. Nothing has been chosen for you.
- KB column = the file holding the value and its context, relative to `Knowledge Base/`:

| Key | File |
|---|---|
| MNT | `01-Maintenance-and-Lubrication/service-manual-maintenance.md` |
| ENG | `02-Engine/Engine-Repair/engine-repair.md` |
| GEN | `02-Engine/General-Info/engine-general-info.md` |
| COOL | `02-Engine/Cooling-System/cooling-system.md` |
| LUB | `02-Engine/Lubrication/lubrication.md` |
| EXH | `02-Engine/Exhaust/exhaust-system.md` |
| FUEL | `02-Engine/Fuel-and-Emissions/fuel-system.md` |
| CLU | `03-Transmission/Clutch/clutch.md` |
| GBX | `03-Transmission/Gearbox/lt85-gearbox.md` |
| TRF | `03-Transmission/Transfer-Case/transfer-box.md` |
| DIF | `03-Transmission/Differentials/differentials.md` |
| STS | `04-Steering-Suspension-Wheels/steering-suspension.md` |
| BRK | `05-Brakes/brakes.md` |
| AXL | `06-Propeller-Shafts/propeller-shafts.md` |
| ELE | `08-Electrical/electrical.md` |
| TEC | `10-Technical-Data/technical-data.md` |
| OWN | `11-Owner-Guide/Driving-and-Maintenance/owner-maintenance.md` |
| SPC | `11-Owner-Guide/specifications.md` |
| TOW | `11-Owner-Guide/Towing/towing-rules.md` |

> **GEARBOX CAVEAT (applies to every row marked LT-85).** This vehicle has the **ZF** gearbox (Parts Catalogue: ZF from chassis VSFPSW20V00101808; this vehicle is 102375). The Service Manual and Owner's Manual describe only the **LT-85** gearbox. The manuals give no ZF oil grade, oil capacity, ratios or torques. Every gearbox, clutch-release and transfer box value below is an LT-85 value and is **not confirmed for this vehicle**.

---

## 1. Maintenance intervals

Interval is km or months, whichever comes first. The table runs to 120,000 km and then repeats (0B-2). R = replace, I = inspect/correct/lubricate/clean/tighten.

### 1.1 Normal conditions (0B-2) - KB: MNT

| Item | Operation and interval | Page |
|---|---|---|
| Engine oil and filter | R at 15,000 / 45,000 / 75,000 / 105,000 km. Printed note: "For short yearly mileage or < 15.000 km, change every 12 months" (TM ch.1 p.2 prints "< 30.000 Km" in the same note) | 0B-2 |
| Timing belt | R at 90,000 km / 72 months | 0B-2 |
| Timing belt, re-use rule | A belt that has exceeded 30,000 km must be replaced whenever it is removed; also replace it if the front crankshaft oil seal leaks | 6A-28 |
| Accessory belts | I at 30,000 and 60,000 km; R at 90,000 km | 0B-2 |
| Engine coolant | I at 30,000 and 90,000 km; R at 60,000 and 120,000 km (48 / 96 months) | 0B-2 |
| Water radiator, intercooler | I every 30,000 km | 0B-2 |
| Air filter | I at 15,000 / 45,000 / 75,000 / 105,000 km; R every 30,000 km | 0B-2 |
| Exhaust system, engine visual control | I every 30,000 km | 0B-2 |
| Fuel filter | R every 30,000 km | 0B-2 |
| Fuel prefilter (common rail) | R every 30,000 km | 0B-2 |
| Drain water from fuel filter | Every 10,000 km | 0B-2 |
| Fuel lines and connections | I every 30,000 km | 0B-2 |
| Fuel tank | I at 60,000 and 120,000 km | 0B-2 |
| Gearbox oil (LT-85) | I at 15,000 km (first 15,000 only); R at 45,000 and 90,000 km | 0B-2 |
| Transfer box oil (LT-85) | I at 15,000 / 45,000 / 90,000 km; no scheduled R | 0B-2 |
| Differential oil | R at the first 15,000 km only (otherwise I); I at 45,000 and 90,000 km | 0B-2 |
| Propeller shafts | I at 45,000 and 90,000 km | 0B-2 |
| Clutch fluid, clutch pedal | I every 30,000 km | 0B-2 |
| Brake discs and pads | I every 15,000 km | 0B-2 |
| Brake fluid | R every 30,000 km / 24 months | 0B-2 |
| Parking brake | I at 15,000 / 45,000 / 75,000 / 105,000 km | 0B-2 |
| Steering mechanical system | I every 30,000 km | 0B-2 |
| Power steering oil filter | R at 60,000 and 120,000 km | 0B-2 |
| Power steering oil level | I every 15,000 km | 0B-2 |
| Dampers, silent-blocks, springs | I every 30,000 km | 0B-2 |
| Tyres, wheels and wheel nuts | I every 15,000 km | 0B-2 |
| Tyre rotation | Every 15,000 km | OM 5-23 (KB: OWN) |
| Locks and hinges | I every 30,000 km | 0B-2 |
| Chassis and body silent-block supports | I at 60,000 and 120,000 km | 0B-2 |
| Lights, horn, wiring | I every 15,000 km | 0B-2 |

### 1.2 Severe conditions (0B-3) - KB: MNT

Codes: A short frequent trips; B mud; C dust; D very cold / salted roads; E short frequent trips in cold weather; G town driving, towing, high speed, above 40 °C, low quality fuel or lubricants; H towing; I hired vehicles.

| Item | Codes | Operation and interval | Page |
|---|---|---|---|
| Accessory belt | B C D I | I 15,000 km / 12 months; R 60,000 km / 48 months | 0B-3 |
| Timing belt | A C D E G I | R 60,000 km / 48 months | 0B-3 |
| Engine oil and filter | A C D E G I | R 15,000 km / 12 months | 0B-3 |
| Water radiator, intercooler | B C I | I 10,000 km / 8 months | 0B-3 |
| Air filter | C I | I 2,500 km / 2 months; R 30,000 km / 24 months (more often if necessary) | 0B-3 |
| Exhaust system | B I | I 15,000 km / 12 months | 0B-3 |
| Fuel filter | C G I | R 10,000 km / 8 months | 0B-3 |
| Fuel prefilter | C G I | R 10,000 km / 8 months | 0B-3 |
| Drain water from fuel filter | C G I | 2,500 km / 2 months | 0B-3 |
| Gearbox (LT-85), transfer box (LT-85), differential and swivel pivot oils | B E H I | R 30,000 km / 24 months | 0B-3 |
| Propeller shafts | B D E H I | I 15,000 km / 12 months | 0B-3 |
| Steering mechanical system and axle housing | B C D H I | I 15,000 km / 12 months | 0B-3 |
| Dampers, silent-blocks, springs | B C H I | I 15,000 km / 12 months | 0B-3 |

What has been done on this vehicle and what is due: `01-Maintenance-and-Lubrication/maintenance-history.md`.

---

## 2. Fluids, grades and capacities

| Fluid | Grade / product (Santana ref.) | Capacity | Page | KB |
|---|---|---|---|---|
| Engine oil | **Contradiction:** SAE 10W/40, API SJ/CF on 0B-2, 0B-6, 0B-33, OM 5-12 (ref. 791003; schedule names Shell Super Plus 10W/40). SAE 15W-40, API SJ/CF on 6L-4 | Change with filter 7.0 l; without filter 5.9 l. Dry engine: 7.3 l (0B-6, OM 5-12) vs 7.2 l (6L-4, 6A-15) | 0B-6, 6L-4, 6A-15 | MNT, LUB |
| Coolant | 50 % demineralised water + 50 % Dinagel 9103 (Dinamic), ref. 791008. Protection: about -38 °C (0B-9) vs -35 °C (0B-33). Replace if below 40 % protector (0B-8) | 12 l total circuit | 0B-8, 0B-9, 0B-33 | MNT |
| Gearbox oil (LT-85, not confirmed for the ZF gearbox) | **Contradiction:** SAE 75W-90 API GL-4 (0B-15) vs SAE 75W-90 API GL-5 (0B-33), ref. 791004 | 3,120 cc | 0B-15, 0B-33 | GBX, MNT |
| Transfer box oil (LT-85 installation, not confirmed for this vehicle) | **Contradiction:** SAE 75W-90 API GL-4 (0B-16) vs SAE 75W-90 API GL-5 (0B-33), ref. 791004 | 2,800 cc | 0B-16, 0B-33 | TRF, MNT |
| Front differential oil | SAE 80W-90, API GL-5, hypoid gear oil, ref. 791006 | 1,750 cc | 0B-17, 0B-33 | DIF, MNT |
| Rear differential oil | SAE 80W-90, API GL-5, hypoid gear oil, ref. 791006 | 2,500 cc | 0B-17, 0B-33 | DIF, MNT |
| Swivel (turning pivot) oil | VALVULINA 140, ref. 791005 | not stated | 0B-33 | MNT |
| Brake fluid | DOT-4, ref. 791002 | not stated | 0B-23, 0B-33, 5-36 | BRK, MNT |
| Clutch fluid | DOT-4, ref. 791007 | not stated | 0B-19, 0B-33, 7C-15 | CLU, MNT |
| Power steering oil | ATF DEXRON-II, ref. 791001 | Level mark on the filter: 6 cm min, 7 cm max, engine idling (rises 1 to 2 cm with engine stopped) | 0B-26, 0B-33 | MNT |
| Grease: propeller shaft joints and splines, bearings, oil seals, ball joints | AGUILA 95 (Brugarolas), ref. 790999 | CV joint of front drive shaft: 250 g (4A-19) | 0B-18, 0B-33 | MNT, AXL |
| Fuel | Diesel | 100 l tank | OM 11-2 | SPC |
| Plug thread sealant (gearbox, transfer, differential, swivel plugs) | TB 1215 / QUIMILOCK, ref. 791000 | - | 0B-33 | MNT |
| Mating-face sealant / thread lock (axles, gearbox, transfer, differentials) | TB 1215 ref. 790997 / LOCTITE 573 ref. 790998 | - | 4A-23, 7A-39, 7D-36, 7E-17 | AXL, GBX, TRF, DIF |
| Engine thread sealant (water pump bolts etc.) | ref. 790961 | - | 6A-148 | ENG |

Oil actually used by the owner: `Owner/engine-oil.md` and `01-Maintenance-and-Lubrication/maintenance-history.md`.

---

## 3. Torques

### 3.1 Service items

| Fastener | Nm | kg-m | Page | KB |
|---|---|---|---|---|
| Engine oil drain plug (new seal) | 30 to 40 | 3 to 4 | 0B-5, 0B-33 | MNT |
| Engine oil filter | 25 | 2.5 | 0B-7, 0B-33 | MNT |
| Wheel nuts (M12x1.25), crosswise | 110 to 170 | 11 to 17 | 3F-7, 3B-15, 4A-22, 4B-12, 5-35, 0B-28, OM 5-23 | STS |
| Gearbox drain plug (LT-85) | 45 | 4.5 | 7A-8, 7A-38 | GBX |
| Transfer box drain plug (LT-85 installation) | 23 | 2.3 | 7A-8, 7D-35 | TRF |
| Gearbox / transfer / differential level and drain plugs per section 0B | "tighten moderately", no figure | - | 0B-15 to 0B-17 | MNT |
| Propeller shaft flange nuts (new self-locking nuts) | 28 to 35 | 2.8 to 3.5 | 0B-18, 4C-8 | AXL |

Wheel nut misprint: pages 3F-4, 4A-4 and 4A-9 print "11÷17 Kg-m (110÷117 Nm)". All torque tables and the Owner's Manual give 110 to 170 Nm.

### 3.2 Engine (6A-148 to 6A-152) - KB: ENG

| Fastener | Nm | kg-m | Page |
|---|---|---|---|
| Cylinder head bolts, step 1 | 60 ± 5 | 6 ± 0.5 | 6A-148 |
| Cylinder head bolts, step 2 (repeat) | 60 ± 5 | 6 ± 0.5 | 6A-148 |
| Cylinder head bolts, step 3 | 180° ± 10° | - | 6A-148 |
| Cylinder head bolt minimum thread diameter (else replace) | 11.5 mm | - | TM engine p.14 |
| Lower to upper block bolts (main bearings), step 1 | 50 ± 5 | 5 ± 0.5 | 6A-148 |
| Lower to upper block bolts, step 2 | 90° ± 5° | - | 6A-148 |
| Connecting rod cap bolts (always new), step 1 | 50 ± 5 | 5 ± 0.5 | 6A-148 |
| Connecting rod cap bolts, step 2 | 63° ± 2° | - | 6A-148 |
| Flywheel bolts, step 1 | 30 ± 3 | 3 ± 0.3 | 6A-148 |
| Flywheel bolts, step 2 | 90° ± 2° | - | 6A-148 |
| Crankshaft pulley bolt | 200 | 20 | 6A-148, 6A-29 |
| Timing belt tensioner nut | 40 | 4 | 6A-148, 6A-29 |
| Timing belt tensioner bracket bolt | 25 | 2.5 | 6A-149 |
| Timing cover bolts, upper and lower | 7.5 | 0.75 | 6A-148, 6A-29 |
| Sound-proofing upper cover nuts | 5 | 0.5 | 6A-29 |
| Camshaft drive gear bolts | 25 | 2.5 | 6A-149 |
| Camshaft cover nuts | 18 | 1.8 | 6A-151 |
| Cylinder head cover bolts | 10 | 1.0 | 6A-149 |
| Auxiliary organs group pulley bolts | 100 | 10 | 6A-150 |
| Fan hub to water pump nut (left-hand thread) | 40, then 110° ± 10° | 4 | 6A-148 |
| Fan to hub bolts | 6 | 0.6 | 6A-148 |
| Water pump to block bolts (sealant 790961) | 50 | 5 | 6A-148 |
| Thermostat box screws / cover nuts | 18 | 1.8 | 6A-149, 6B-7 |
| Coolant temperature transmitter to thermostat box (sealant) | 30 | 3.0 | 6A-151 |
| Generator belt tensioner bolt | 45 | 4.5 | 6A-148 |
| Generator front bracket bolts | 50 | 5 | 6A-148 |
| Starter motor bolts | 41 | 4.1 | 6A-149 |
| Intake and exhaust manifold nuts | 25 | 2.5 | 6A-149 |
| Turbocharger to exhaust manifold nuts | 25 | 2.5 | 6A-150, 6A-63 |
| Exhaust elbow to turbocharger bolts | 25 | 2.5 | 6A-150 |
| Turbo oil inlet pipe union | 25 | 2.5 | 6A-149 |
| Turbo oil drain union bolts / drain adapter to block | 25 / 40 | 2.5 / 4.0 | 6A-150 |
| Oil pressure switch | 40 | 4.0 | 6A-149 |
| Oil pressure switch adapter / turbo oil inlet connection to block | 80 | 8.0 | 6A-150 |
| Oil pan bolts | 18 | 1.8 | 6A-151 |
| Oil strainer bolts | 25 | 2.5 | 6A-151 |
| Piston cooling oil injector bolts | 40 | 4.0 | 6A-151 |
| Oil pressure regulating valve plug | 65 | 6.5 | 6A-150 |
| Vacuum pump bolts M8 / M6 | 18 / 12 | 1.8 / 1.2 | 6A-150 |
| Power steering pump nuts | 35 | 3.5 | 6A-150 |
| Electro-injector clamp bolts | 40 | 4.0 | 6A-148 |
| High pressure pump nuts | 25 | 2.5 | 6A-149 |
| High pressure pump splined hub nut M12 / M14 | 55 / 80 | 5.5 / 8.0 | 6A-149 |
| High pressure pipe union nuts: pump outlet, rail inlet, rail outlet, injector inlet | 20 | 2.0 | 6A-152 |
| Fuel return multiple connector union | 27 | 2.7 | 6A-152 |
| Rail fixing nuts | 25 | 2.5 | 6A-152 |
| Rail pressure sensor | 35 | 3.5 | 6A-152 |
| Rail flow limiters / pressure limiter valve | 45 | 4.5 | 6A-152 |
| Engine mounting bolts M12 | 74 to 90 | 7.4 to 9.0 | 6A-151 |
| Silent-blocks to engine mounting nuts | 49 | 4.9 | 6A-151 |
| Gearbox to engine nuts and bolts | 40 to 60 | 4 to 6 | 6A-151 |
| Flywheel housing bolts | 70 to 100 | 7 to 10 | 6A-151 |

Full table (about 100 fasteners): ENG section 8. Common rail high pressure pipes should be replaced after dismantling; rail flow limiter and pressure limiter valve stand 5 fittings (6-2-2, KB: GEN).

### 3.3 Clutch, gearbox, transfer box - LT-85 values, see the gearbox caveat

| Fastener | Nm | kg-m | Page | KB |
|---|---|---|---|---|
| Clutch pressure plate screws (crosswise) | 27.5 to 37.5 | 2.75 to 3.75 | 7C-11, 7C-15 | CLU |
| Clutch master cylinder control rod nuts | 20 to 25 | 2 to 2.5 | 7C-15 (7C-4 misprints "20 ÷ 50 Nm") | CLU |
| Clutch slave cylinder fixings | 22 to 25 | 2.2 to 2.5 | 7C-7, 7C-15 | CLU |
| Clutch housing to flywheel housing: screws / nuts | 40 to 60 / 45 to 55 | 4 to 6 / 4.5 to 5.5 | 7A-11, 7A-38 | GBX |
| Gearbox support plates; silent-block bolts | 70 to 100 | 7 to 10 | 7A-11, 7A-38 | GBX |
| Transfer box to gearbox screws | 50 | 5 | 7A-38 | GBX |
| Transfer box support; silent-block support nuts | 70 to 100 | 7 to 10 | 7D-35 | TRF |
| Gear lever guide screw / lever plate screw | 17 / 6 | 1.7 / 0.6 | 7A-7, 7A-38 | GBX |
| 4WD switch | 20 | 2 | 7A-38, 7D-35 | TRF |
| Reverse gear screws | 45 | 4.5 | 7A-38 | GBX |
| Speedometer case to transfer box | 35 to 40 | 3.5 to 4 | 7A-38 | GBX |
| Transfer front output flange nut | 146 to 197 | 14.6 to 19.7 | 7D-35 | TRF |
| Transmission brake drum and flange nuts | 117.5 | 11.75 | 7D-35 | TRF |
| Transmission brake shoe-holder plate | 20 to 25 | 2 to 2.5 | 7D-35, 7A-38 | TRF |
| CV joint to transfer box fixings | **Contradiction:** 28 to 35 (4C-6, 7D-35) vs 30 to 40 (7A-11, 7A-38) | 2.8 to 3.5 vs 3 to 4 | as shown | AXL, GBX |

Internal gearbox and transfer torques: GBX (7A-38) and TRF (7D-35).

### 3.4 Axles, hubs, differentials, propeller shafts

| Fastener | Nm | kg-m | Page | KB |
|---|---|---|---|---|
| Propeller shaft flange screws/nuts (new self-locking nuts) | 28 to 35 | 2.8 to 3.5 | 4C-8, 4A-22, 4B-12 | AXL |
| Differential group to axle housing nuts, front and rear (new self-locking nuts) | 35 to 42.5 | 3.5 to 4.25 | 4A-22, 4B-12 | AXL, DIF |
| Drive flange screws (front and rear) | 35 to 42.5 | 3.5 to 4.25 | 4A-22, 4B-12 | AXL |
| Swivel housing (hemisphere) flange and spindle flange fixings | 35 to 42.5 | 3.5 to 4.25 | 4A-22 | AXL |
| Rear flange and caliper support flange fixings | 35 to 42.5 | 3.5 to 4.25 | 4B-12 | AXL |
| Hub lock nut (key ref. 161950) | 120 to 140 | 12 to 14 | 4A-21, 4A-22 | AXL |
| Upper and lower swivel pin fixings | 70 | 7 | 4A-22 | AXL |
| Swivel oil seal retainer screws | 8 to 11 | 0.8 to 1.1 | 4A-22 | AXL |
| Pinion flange nut, front differential | 117.5 (7E-12 step 13 prints 112.4) | 11.75 | 4A-22, 7E-17 | DIF, AXL |
| Pinion flange nut, rear differential (new cotter pin) | 140 to 200 | 14 to 20 | 4B-12, 7E-17 | DIF, AXL |
| Crown wheel screws, front / rear | 55 to 65 / 120 to 140 | 5.5 to 6.5 / 12 to 14 | 7E-17 | DIF |
| Differential bearing cap screws, front / rear | 80 to 85 / 120 to 140 | 8 to 8.5 / 12 to 14 | 7E-17 | DIF |
| Differential half-casing screws (reinforced groups) | 50 to 60 | 5 to 6 | 7E-17 | DIF |

### 3.5 Steering, suspension, wheels - KB: STS

| Fastener | Nm | kg-m | Page |
|---|---|---|---|
| Wheel nuts | 110 to 170 | 11 to 17 | 3F-7, 3B-15 |
| Rod end ball joint nuts to steering arms (drag rod, tie rod) | 40 | 4 | 3B-15, 4A-22 |
| Rod end lock nuts on the rod | 70 to 80 | 7 to 8 | 3B-15 |
| Power steering box fixings | 70 to 100 | 7 to 10 | 3B-15 |
| Lower shaft to steering box screw | 20 to 30 | 2 to 3 | 3B-15, 3C-12 |
| Steering column to lower shaft screw (always new) | 20 to 30 | 2 to 3 | 3C-12 |
| Steering wheel nut | 25 to 40 | 2.5 to 4 | 3C-12 |
| Steering column to body, upper and lower screws | 18 to 28 | 1.8 to 2.8 | 3C-12 |
| Steering lock / ignition switch screw | 13 to 15 | 1.3 to 1.5 | 3C-12 |
| Pressure connector at steering box | 40 to 50 | 4 to 5 | 3B-15 |
| Return connector to tank; pump inlet and outlet connectors | 30 to 40 | 3 to 4 | 3B-15 |
| Power steering pump nuts | 35 | 3.5 | 3B-15 |
| Leaf spring end bolts and nuts (tighten with weight on wheels) | 95 | 9.5 | 3D-8, 4A-22 |
| U-bolt nuts | 70 | 7 | 3D-8, 4A-22, 4B-12 |
| Rear shock absorber lower nuts | 40 to 60 | 4 to 6 | 3E-6, 4B-12 |
| Front shock absorber nuts; rear shock absorber upper nut | no figure in the manual ("tighten till reaching the top", 3D-5) | - | 3D-5, 3E-4 |

### 3.6 Brakes - KB: BRK

| Fastener | Nm | kg-m | Page |
|---|---|---|---|
| Caliper screws (caliper to support) | 31 to 35 | 3.1 to 3.5 | 5-35, 4A-22 |
| Caliper support screws | 65 to 75 | 6.5 to 7.5 | 5-35, 4A-22, 4B-12 |
| Brake disc to hub screws | 35 | 3.5 | 5-35 |
| Brake hose to caliper | 20 to 25 | 2 to 2.5 | 5-35 |
| Brake pipe unions at master cylinder and at LSPV | 14 to 18 | 1.4 to 1.8 | 5-35 |
| Master cylinder nuts | 10 to 16 | 1 to 1.6 | 5-35 |
| Brake booster to support nuts | **Contradiction:** 11 to 13 (table 5-35) vs 10 to 16 (5-12, 5-32) | 1.1 to 1.3 vs 1 to 1.6 | as shown |
| Stop light switch lock nut | 10 to 15 | 1 to 1.5 | 5-35 |
| LSPV to frame; LSPV spring support; LSPV adjustment nut | 18 to 28 | 1.8 to 2.8 | 5-35 |
| LSPV bleed screw | 10 to 13 | 1 to 1.3 | 5-35 |
| Caliper bleed screws | no figure ("tighten moderately", 5-18) | - | 5-18 |

---

## 4. Clearances, settings and wear limits

### 4.1 Brakes - KB: BRK

| Item | Standard | Service limit | Page |
|---|---|---|---|
| Front disc thickness | 20 mm | 18 mm (5-14, 5-30, 0B-22). The summary table on 5-35 prints "8 mm", a misprint | 5-14, 5-30, 5-35 |
| Rear disc thickness | 10 mm | 9 mm | 5-14, 5-30, 5-35 |
| Disc run-out | - | 0.15 mm | 5-14, 5-35 |
| Front pad thickness incl. backing plate | 15.30 mm | 8 mm | 5-14, 0B-22 |
| Rear pad thickness incl. backing plate | 15.60 mm | 8.2 mm | 5-14, 0B-22 |
| Brake pedal free height | about 105 mm | - | 5-12, 5-35 |
| Pedal height when braking (about 30 kg, engine running) | about 71 mm | - | 5-13, 5-35 |
| Stop light switch play | 0.5 to 1 mm | - | 5-13, 5-35 |
| Booster fork length | 147.5 mm, tolerance ± 0.5 mm (5-12, 5-35) vs ± 0.05 mm (5-32) | - | as shown |
| LSPV spring length | 150 ± 1 mm | - | 5-34, 5-35 |
| Vacuum at 1000 rpm | about 850 mbar | - | 5-20 |
| Parking (transmission) brake | holds at ratchet point 6 or 7; maximum point 7 | - | 0B-23, 5-15, 5-35 |

### 4.2 Steering, suspension, wheels - KB: STS

| Item | Value | Page |
|---|---|---|
| Toe-in, unloaded | 2 to 4 mm | 3A-2, 3A-4 |
| Camber / caster / kingpin inclination (not adjustable) | 1° 30' / 3° / 7° | 3A-2 |
| Turning radius | 7.3 m | 3A-5, OM 11-3 |
| Steering wheel play | 10 to 30 mm | 3B-10, 3B-15, 0B-24 |
| Steering effort at the rim, engine idling, oil at 50 to 60 °C | below 5 kg | 3B-10, 3B-15 |
| Power steering back pressure | below 10 kg/cm² | 3B-13, 3B-15 |
| Power steering relief pressure at about 1500 rpm | 60 to 80 kg/cm² | 3B-13, 3B-15 |
| Full lock / gauge valve closed | 10 seconds maximum | 3B-11, 3B-13 |
| Steering lower shaft minimum length | 345 mm | 3C-11, 3C-12 |
| Leaf spring free height, front / rear | 120 mm / 190 mm | 3D-8, 3E-6 |
| Tyre size | 235/85R16 | OM 11-2 |
| Tyre pressures | not printed in either manual; use the label at the driver's door opening | OM 5-21, 3F-3 |
| Minimum tread depth | 1.6 mm | OM 5-22 |
| Tyre bead seating pressure, do not exceed | 2.4 kg/cm² | 3F-5 |

### 4.3 Axles, hubs, differentials, propeller shafts

| Item | Value | Page | KB |
|---|---|---|---|
| Hub end play, front and rear | 0.05 to 0.10 mm | 4A-22, 4B-12 | AXL |
| Front drive shaft end play | 0.12 to 0.25 mm | 4A-22 | AXL |
| Swivel pin bearing preload (without oil seal) | 2 to 2.5 kg | 4A-22 | AXL |
| Propeller shaft spline play, maximum | 0.10 mm | 4C-8, 0B-18 | AXL |
| Crown wheel / pinion backlash, front and rear | 0.2 to 0.25 mm | 7E-17 | DIF |
| Crown wheel run-out, maximum | 0.1 mm | 7E-17 | DIF |
| Pinion turning resistance without oil seal, front / rear | 13 to 15.2 / 12.3 to 14.3. Unit printed as "Kg" in the 7E-17 table and as "Kg-m (130 ÷ 152 Nm)" / "(123 ÷ 143 Nm)" in the text on 7E-11 and 7E-16. Read the PDF before setting preload | 7E-17, 7E-11, 7E-16 | DIF |

### 4.4 Clutch (pedal values apply; release parts differ on ZF, see caveat) - KB: CLU

| Item | Value | Page |
|---|---|---|
| Pedal height | 140 mm | 7C-4, 7C-15, 0B-20 |
| Pedal free travel | 15 to 20 mm | 7C-4, 7C-15, 0B-20 |
| Play between push rod and master cylinder piston | 1.5 mm | 7C-4, 7C-15 |
| Disc facing wear limit | 3.04 mm | 7C-15 |
| Disc warp limit | 0.25 mm | 7C-15 |
| Pressure plate contact surface wear limit | 0.25 mm | 7C-15 |
| Diaphragm / release bearing contact wear limit | 0.50 mm | 7C-15 |

### 4.5 Engine

| Item | Value | Page | KB |
|---|---|---|---|
| Valve clearance, inlet and exhaust, hot or cold | 0.5 ± 0.05 mm | 6A-14, 6A-49 | GEN, ENG |
| Valve adjusting plates | 3.25 to 4.45 mm in 0.05 mm steps | 6A-22 | ENG |
| Valve order from the front | exhaust-inlet for each cylinder | 6A-13 | GEN |
| Firing order (cylinder 1 at the timing end) | 1-3-4-2 | 6-2-2 | GEN |
| Valve timing | inlet opens 8° BTDC, closes 37° ABDC; exhaust opens 48° BBDC, closes 8° ATDC | 6A-14 | GEN |
| Compression at TDC, cranking, oil at 40 to 50 °C | 20 ± 2.6 bar; minimum 16 bar | 6A-13 | GEN |
| Idle speed / maximum no-load speed | 800 ± 25 rpm / 4200 ± 50 rpm | 6A-13 | GEN |
| Cylinder head thickness | 150 ± 0.1 mm; maximum removal 0.4 mm | TM engine p.11 | ENG |
| Piston protrusion and head gasket | 0.40 to 0.60 mm: gasket 1.20 mm fitted; 0.61 to 0.80 mm: gasket 1.40 mm fitted; spread between pistons below 0.2 mm | TM engine p.17 | ENG |
| Valve recess, inlet / exhaust | 1.2 to 1.5 mm / 1.0 to 1.3 mm | TM engine p.12 | ENG |
| Injector protrusion, common rail | 3.7 to 4.3 mm (6A-21). TM prints only the mechanical-injection value 2.230 to 2.690 mm | 6A-21 | ENG |
| Cylinder bore, standard | 94.402 to 94.432 mm | TM engine p.15 | ENG |
| Piston diameter, standard (10 mm from skirt base) | 94.306 to 94.320 mm | TM engine p.28 | ENG |
| Piston to cylinder play | 0.082 to 0.126 mm | TM engine p.28 | ENG |
| Ring end gap, 1st / 2nd / 3rd | 0.20 to 0.35 / 0.30 to 0.50 / 0.30 to 0.55 mm | TM engine p.31 | ENG |
| Main journals 1-4 / journal 5 | 80.182 to 80.208 mm / 86.182 to 86.208 mm | 6A-19 | ENG |
| Crankpin journals | 56.515 to 56.538 mm | 6A-19 | ENG |
| Main bearing clearance | 0.032 to 0.102 mm | 6A-19 | ENG |
| Big-end bearing clearance | 0.035 to 0.083 mm | 6A-132, 6A-133 | ENG |
| Crankshaft end play | 0.060 to 0.310 mm | TM engine p.25 | ENG |
| Crankshaft undersizes | 0.254 and 0.508 mm | TM engine p.22 | ENG |
| Gudgeon pin diameter | **Contradiction:** 31.994 to 32.000 mm (TM p.29, 6A-104/106) vs 31.990 to 31.996 mm (6A-17) | as shown | ENG |
| Camshaft journal / radial play | 33.934 to 33.950 mm / 0.035 to 0.081 mm | 6A-21 | ENG |
| Turbocharger shaft play, radial / axial (no unit printed) | 0.396 to 0.602 / 0.034 to 0.106 | 6A-15 | EXH |

More engine tolerances (valve guides, seats, springs, rings, rods): ENG sections 4 to 7.

### 4.6 Gearbox and transfer box internals - LT-85 values, see the gearbox caveat

| Item | Value | Page | KB |
|---|---|---|---|
| Gear end play 1st, 2nd, 3rd, 5th | 0.075 to 0.125 mm; limit 0.190 mm | 7A-39 | GBX |
| Synchro and bearing plays | 0.00 to 0.08 mm | 7A-39 | GBX |
| Transfer main shaft gear end play (no unit printed) | 0.05 to 0.15 | 7D-36 | TRF |
| Transfer bearing preload shim range (no unit printed) | 0.025 to 0.076 | 7D-36 | TRF |

---

## 5. Pressures and temperatures

| Item | Value | Page | KB |
|---|---|---|---|
| Oil pressure, engine hot, idle | at least 0.8 bar | 6L-4, 6A-15 | LUB |
| Oil pressure, engine hot, maximum rpm | at least 3.5 bar | 6L-4, 6A-15 | LUB |
| Oil heat exchanger safety valve opening | 0.82 to 1.03 bar | 6L-4 | LUB |
| Wastegate actuator, pressure at minimum lift (1 mm), common rail, Mitsubishi | **Contradiction:** 1.29 ± 0.019 bar (6A-15, same for both engines) vs 1.21 ± 0.02 bar (6C-52, common rail column; 1.29 ± 0.019 is its mechanical-injection column) | 6A-15, 6C-52 | EXH, GEN |
| Wastegate actuator, pressure at maximum lift (5 mm) | 1.45 ± 0.039 bar (6A-15); 1.45 ± 0.04 bar (6C-52) | 6A-15, 6C-52 | EXH, GEN |
| Rail pressure | 150 to 1350 bar; maximum 1350 bar | 6C-19 | FUEL |
| Electric feed pump | 2.5 bar delivery; more than 155 l/h; internal relief above 5 bar | 6C-28 | FUEL |
| High pressure pump minimum supply pressure | 0.5 bar | TM fuel p.19 | FUEL |
| Fuel filter | 5 micron; internal working pressure 0.6 bar | 6C-29 | FUEL |
| Fuel temperature limits | above 75 °C rail pressure reduced; above 90 °C power reduced to 60 % | TM fuel p.13 | FUEL |
| Thermostart (intake pre/post heating) active | coolant, intake air or fuel below 0 °C (6C-4); Owner's Manual says below 2 °C, lamp on about 35 to 40 s | 6C-4, OM 4-2 | FUEL |
| Thermostat starts to open, common rail | 82 ± 2 °C (6A-15). The running data on 6B-7 and the description on 6B-2 say 79 ± 2 °C (the 6A-15 figure for mechanical injection) | 6A-15, 6B-7 | COOL, GEN |
| Thermostat fully open | 110 °C; travel at least 7 mm at 97 °C, at most 10.5 mm at 110 °C | 6A-15, 6B-7 | COOL |
| Electromagnetic fan on / off | 94 ± 2 °C / 80 ± 2 °C | 6B-2 | COOL |
| Normal coolant working temperature | 94 to 110 °C | 0B-10 | MNT |
| Expansion tank cap, outlet valve | 1 ± 0.1 kg/cm² | 6B-2 | COOL |
| Expansion tank cap test (must hold) | 0.7 kg | 0B-8 | MNT |
| Coolant fill rate | about 8 l/min; purge at about 3,500 rpm until no bubbles | 0B-10 | MNT |

## 6. Belt tensions (frequency meter ref. 00000A01484)

| Belt | Value | Page | KB |
|---|---|---|---|
| Timing belt (HSN), at point D, after 2.8 to 3.0 kg-m applied to the crankshaft in the direction of rotation | 88 to 112 Hz | 6A-29 | GEN, ENG |
| Alternator / water pump belt | 140 ± 5 Hz (0B-4, 6A-26). The table on 6A-22 prints "140 ± 50 Hz" | 0B-4, 6A-26, 6A-22 | MNT, ENG |
| A/C compressor belt | 160 ± 10 Hz | 0B-4, 6A-22 | MNT, ENG |

---

## 7. Electrical

### 7.1 Fuses - KB: ELE (and OWN)

| Fuse | Rating | Page |
|---|---|---|
| Main / primary fuses, engine compartment (electronic injection) | 80 A, 60 A, 80 A, 50 A | OM 5-25 |
| 80 A feeds | generator; starting heater relay | Electrical Diagrams-2 |
| 60 A feeds | ignition switch, ECM supply relay (No. 11), fuel pump relay, cooling fan clutch relay, diagnosis | Electrical Diagrams-2 |
| 50 A feeds | instrument panel fuse box; fuel heater relay | Electrical Diagrams-2 |
| Fuse cable on battery + | 50 A, headlight relay and headlight/sidelight fuses | Electrical Diagrams-2 |
| A (two fuses) Head R. / Head L. | 10 A + 10 A | OM 5-26 |
| B Dome | 10 A | OM 5-26 |
| C Stop, Horn | 15 A | OM 5-26 |
| D Hazard | 15 A | OM 5-26 |
| E Rear defog | 15 A | OM 5-26 |
| F Heater | 20 A | OM 5-26 |
| G License | 10 A | OM 5-26 |
| H Tail R. / I Tail L. | 10 A / 10 A | OM 5-26 |
| J Cigar, Radio | 20 A | OM 5-26 |
| K Ig coil, meter | 15 A | OM 5-26 |
| L Turn, back | 10 A | OM 5-26 |
| LL Wiper, wash | 15 A | OM 5-26 |
| In-line fuses, main harness | ECM supply 25 A and 10 A; fuel pump relay 10 A; fuel heater relay 15 A; starting heater valve relay 10 A; diagnosis 5 A (+IG) and 5 A (battery +) | Electrical Diagrams-2 |
| In-line fuse, instrument panel harness | rear fog relay 10 A | Electrical Diagrams-2 |
| Relay box at left wing (injection) | 25 A, 10 A, 5 A; circuits not stated in the Owner's Manual | OM 5-27 |
| Micro-relay box on bulkhead (injection) | 10 A, 5 A, 10 A, 15 A; circuits not stated in the Owner's Manual | OM 5-27 |

Fuse box positions, top row left to right: A, A, B, C, D, E, F; bottom row: G, H, I, J, K, L, LL. The manuals contain no relay table and no alternator or starter ratings.

### 7.2 Bulbs (OM 11-4) - KB: ELE

| Lamp | Bulb |
|---|---|
| Headlights | 12 V 60/55 W |
| Turn signals front and rear, brake, reverse, rear fog | 12 V 21 W |
| Rear parking (tail) | 12 V 2 x 10 W |
| Number plate, interior | 12 V 5 W |
| Instrument panel | 12 V 3 x 3 W |
| Warning and indicator lights | 12 V 12 x 1.2 W |

### 7.3 Sensors and components

| Item | Value | Page | KB |
|---|---|---|---|
| System voltage / battery | 12 V negative ground; battery part PS-610004 "VB 88 AH" | 8-1; Parts Catalogue FIG.55 | ELE |
| Fuel temperature sensor (NTC, ECU pins A15/A30); coolant temperature sensor (A1/A30) has the same curve | -40 °C 48.30 kOhm; -20 °C 15.46; 0 °C 5.89; 20 °C 2.50; 40 °C 1.17; 60 °C 0.59; 80 °C 0.32; 100 °C 0.19; 120 °C 0.11 kOhm | 6C-42 | ELE, FUEL |
| Sensor supply at harness connector, sensor unplugged, ignition on | 5 V | TM fuel p.15 | FUEL |
| Electric feed pump | 13.5 V, below 5 A; coil resistance 28.5 Ohm at 20 °C; ECU pins A7 / A8 (relay) | 6C-28 | FUEL, ELE |
| Fuel heater relay | ECU pin A32; 15 A fuse | 6C-37, Electrical Diagrams-2 | ELE |
| ECU | Bosch MS 6.3, two 43-pole connectors (A engine, B vehicle); pin lists 6C-37 and 6C-39 | 6C-37 | ELE |
| Battery disconnection, common rail | wait 10 seconds after switching off the ignition | 7A-8 | GBX |

### 7.4 EDC blink codes

Reading and erasing procedure and the full code table (6C-45, 6C-46): `08-Electrical/EDC-Diagnostics/edc-blink-codes.md`. Wiring diagram page index: `08-Electrical/Wiring-Diagrams/wiring-diagrams-index.md`.

---

## 8. Engine data - KB: GEN, TEC

| Item | Value | Page |
|---|---|---|
| Type | 4 cylinders in line, direct injection diesel, turbocharged with intercooler | 6A-13, 10-2 |
| Bore x stroke / displacement | 94.4 x 100 mm / 2,800 cm³ | 6A-13 |
| Compression ratio | 18.5 : 1 | 6A-13 |
| Maximum power | 88.8 to 95.2 kW (120.8 to 129.5 CV) at 3,600 rpm | 6A-13 |
| Maximum torque | 275.5 to 304.7 Nm at 1,800 rpm | 6A-13 |
| Injectors | Bosch electro-injectors DSLA 136 P 804 | 6A-14 |
| Turbocharger | Mitsubishi TD04, marked blue (on this vehicle: TD04L 49377-07000, Iveco 500372214, read from the unit) | 6A-15; `00-Vehicle-Profile/vehicle-profile.md` |

---

## 9. Gear ratios

LT-85 ratios, not confirmed for the ZF gearbox (see the gearbox caveat). KB: GBX, TRF, DIF, TEC.

| Ratio | Service Manual (7A-2, 7D-2, 10-3) | Owner's Manual 11-3 |
|---|---|---|
| 1st | 3.647 | 3.650 |
| 2nd | 2.179 | 2.181 |
| 3rd | 1.435 | 1.436 |
| 4th | 1.000 | 1 |
| 5th | 0.795 | 0.795 |
| Reverse | 3.820 (7A-2) | 3.718 |
| Transfer high | 1.192 | 1.192 |
| Transfer low | 3.319 | 3.320 |
| Differentials, front and rear (43:11) | 3.909 | 3.909 |

The table on 7D-2 prints the high and low transfer columns under swapped headings; the assignment above follows 10-3 and the Owner's Manual. Shift 2H to 4H on the move only below 90 km/h and in a straight line (OM, KB: `11-Owner-Guide/Driving-and-Maintenance/driving-maintenance.md`).

---

## 10. Dimensions and weights - KB: TEC, SPC, TOW

| Item | Service Manual 10-4 | Owner's Manual 11-1, 11-2 |
|---|---|---|
| Length | 4,675 mm | 4,713 mm |
| Width | 1,750 mm | 1,840 mm with running board (1,750 body) |
| Height | 2,000 mm | 2,000 mm |
| Wheelbase | 2,786 mm | 2,768 mm |
| Track, front and rear | 1,486 mm | 1,486 mm |
| Ground clearance | 200 mm | 200 mm |
| Approach / departure angle | 50° / 30° | 50° / 30° |
| Ramp (ventral) angle | not listed | 29° |
| Lateral angle / maximum slope | 40° / 45° | 40° / 45° |
| Fording depth | 500 mm | 500 mm |
| Maximum authorised weight | 3,050 kg | 3,300 kg (axle 1: 1,175 kg; axle 2: 2,365 kg) |
| Weight in running order | 2,050 kg | 2,140 / 2,325 kg (OM 9-1 English page: 2,050 kg) |
| Maximum load | 1,000 kg | 1,000 kg |
| Towing, unbraked trailer | 750 kg | 750 kg |
| Towing, braked trailer | **2,040 kg** (10-4; also OM 9-1 English page) | **3,000 kg** (OM 11-2 English and French; OM 9-1 French page) |
| Combined weight, unbraked / braked trailer | not listed | 3,800 kg / 6,050 kg |
| Seats | - | 5 to 7 |

The manuals contradict each other on the braked towing limit and on the maximum authorised weight. For legal limits use the registration documents and the type plate.

| Towing item | Value | Page |
|---|---|---|
| Nose weight | about 10 % of gross trailer weight | OM 9 (KB: TOW) |
| Vehicle being towed, no free wheel hubs: gearbox neutral, transfer in 2H | at most 160 km at a stretch | OM 6 (KB: TOW) |
| Vehicle being towed with one axle lifted | at most 50 km/h | OM 6 (KB: TOW) |
