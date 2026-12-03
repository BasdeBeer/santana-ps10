# Master Index

Navigation only: which Knowledge Base file covers what, and which manual pages it was drawn from. No specification values are given here; they are in the section files and in `quick-reference-specs.md`.

Paths are relative to `Knowledge Base/`. Manual page references use the manual's printed notation (e.g. 0B-2, 6A-28); `pdf-page-index.md` converts these to PDF page numbers.

Abbreviations: SM = Service Manual, OM = Owner's Manual, TM = Training Manual (scanned), PC = Parts Catalogue (PDF page numbers).

## Read this first

- The vehicle (VIN VSFPSW20V00102375, NL plate 24-BX-HS) has the **ZF gearbox**. The Service Manual and Owner's Manual describe the earlier **LT-85** gearbox and contain no ZF service data. Everything in `03-Transmission/` that concerns the gearbox itself is LT-85 content and is labelled as such. ZF-specific information exists only as parts figures in the Parts Catalogue.
- The engine is the common rail engine (engine plate 8140.43P; the Service Manual calls it 8140.43S). The manuals also cover a mechanical-injection variant; that content does not apply.
- There is no OBD-II socket. Faults are read as blink codes; there is a round Iveco diagnostic connector.
- The PDFs in `Manuals/` are the source of truth. The Training Manual is a scan without a text layer.

## Files

### 00-Master-Index

| File | Covers | Drawn from |
|---|---|---|
| `00-Master-Index/master-index.md` | This file | - |
| `00-Master-Index/quick-reference-specs.md` | Flat lookup of torques, capacities, clearances, pressures and other values | Section files and the manuals behind them |
| `00-Master-Index/part-number-crossref.md` | Part numbers: fluids, sealants, special tools (Santana references), selected catalogue parts, owner-sourced numbers | SM 0B-33 and tool/material pages; PC |
| `00-Master-Index/pdf-page-index.md` | Printed page notation to PDF page number for all manuals; Training Manual chapter map | All five PDFs |

### 00-Vehicle-Profile and Owner

| File | Covers | Drawn from |
|---|---|---|
| `00-Vehicle-Profile/vehicle-profile.md` | Identity (VIN, plate, first registration), engine, turbo, gearbox, odometer | Invoice, vehicle plates, PC p.39-40, SM 6C-45/46 |
| `Owner/engine-oil.md` | The oil the owner uses (Kroon-Oil Armado Synth LSP Ultra 10W-40): approvals, data, article numbers | Owner-supplied product data, not the manuals |
| `Owner/sourcing-preferences.md` | Parts sourcing rule: EU vendors only | Owner |

### 01-Maintenance-and-Lubrication

| File | Covers | Drawn from |
|---|---|---|
| `01-Maintenance-and-Lubrication/service-manual-maintenance.md` | Maintenance schedules (normal and severe), every service item procedure, final inspection, recommended fluids, torques, service materials | SM Section 0B, 0B-1 to 0B-33 |
| `01-Maintenance-and-Lubrication/training-manual-maintenance.md` | The two maintenance schedules and severe-driving codes as printed in the Training Manual | TM chapter 1, p.2-4 |
| `01-Maintenance-and-Lubrication/maintenance-history.md` | Service log of this vehicle, planned work, oil stock, parts to source, fuel log summary | Owner records and invoices |

### 02-Engine

| File | Covers | Drawn from |
|---|---|---|
| `02-Engine/General-Info/engine-general-info.md` | Engine identification, general characteristics, timing and valve play, fuel supply, turbocharging, lubrication and cooling data, timing belt key values | SM 6-2-2, 6A-13 to 6A-15, 6A-28/29, 6A-49/50 |
| `02-Engine/Engine-Repair/engine-repair.md` | Belt and timing belt replacement, valve play, cylinder head, block, crankshaft, pistons and rods, engine tightening torques, technical data, special tools | TM engine chapter p.2-35 and annex; SM 6A-28, 6A-148 to 6A-159, 10-2 |
| `02-Engine/Cooling-System/cooling-system.md` | Cooling system description, operation, circuit diagram reference | TM chapter 4 p.2-4; SM 6B-2, 6B-3 |
| `02-Engine/Lubrication/lubrication.md` | Lubrication circuit, oil vapour recycling, oil type and amount, working pressures, on-vehicle service | TM chapter 5 p.2-5; SM 6L-2 to 6L-4 |
| `02-Engine/Fuel-and-Emissions/fuel-system.md` | Common rail system generalities, fuel circuit, electric feed pump, fuel filter, high pressure pump (first part of the chapter only) | TM fuel chapter p.2-20; SM 6C-4, 6C-19 to 6C-31 |
| `02-Engine/Exhaust/exhaust-system.md` | Exhaust system description, maintenance and service, turbocharger data and removal, emission values | SM 6K-1 to 6K-4, 6A-15, 6A-16, 6A-62/63, 6C-6 |

### 03-Transmission

| File | Covers | Drawn from |
|---|---|---|
| `03-Transmission/Gearbox/lt85-gearbox.md` | **LT-85 gearbox (not the gearbox in this vehicle)**: description, oil, diagnosis, lever and removal, torques, tolerances, tools | SM 7A-1 to 7A-40; 0B-15, 0B-33; OM 11-3 |
| `03-Transmission/Clutch/clutch.md` | Clutch description, diagnosis, pedal height, bleeding, master and slave cylinder, plate inspection, torques, fluid (written for the LT-85 installation) | SM 7C-1 to 7C-15; 0B-19, 0B-20, 0B-33 |
| `03-Transmission/Transfer-Case/transfer-box.md` | Transfer box description, oil, diagnosis, torques, tolerances, tools | SM 7D-1 to 7D-36; 0B-16, 0B-33; OM 11-3 |
| `03-Transmission/Differentials/differentials.md` | Front and rear differentials: description, oil, diagnosis, removal, torques, tolerances, tools | SM 7E-1 to 7E-18; 0B-17, 0B-33; 4A, 4B |

### 04 to 06 Chassis

| File | Covers | Drawn from |
|---|---|---|
| `04-Steering-Suspension-Wheels/steering-suspension.md` | General diagnosis tables, front end alignment, steering box and linkage, power steering service, steering column, front and rear suspension, wheels and tyres | SM Section 3: 3-2, 3A, 3B, 3C, 3D, 3E, 3F; OM 5-23, 11-2, 11-3 |
| `05-Brakes/brakes.md` | Brake system description, diagnostics, pedal and parking brake adjustment, fluid change and bleeding, pads, calipers, discs, master cylinder, booster, LSPV, torques | SM Section 5, 5-1 to 5-36 |
| `05-Brakes/rear-brake-disc-replacement.md` | Rear disc removal: printed manual steps plus a previous owner's typed notes (labelled) | `Rear Brakes 5-29.pdf` (= SM 5-29 with notes) |
| `06-Propeller-Shafts/propeller-shafts.md` | Front axle and drive shafts, swivel pin and front hub, rear axle shafts and hub, front and rear propeller shafts | SM 4A-1 to 4A-23, 4B-1 to 4B-13, 4C-1 to 4C-8; 0B-18 |

### 07-Body

| File | Covers | Drawn from |
|---|---|---|
| `07-Body/Heater-Ventilation/heater-ventilation.md` | Heater description, controls, diagnosis table, fan, valve, cables, heater unit | SM 1A-1 to 1A-11 |
| `07-Body/Bumpers-Hood-Frontal/bumpers-hood-frontal.md` | Bumpers, bonnet removal and adjustment, front panel, fender | SM 2-1 to 2-8 |
| `07-Body/body-service.md` | Doors, glass, locks, roof, windscreen, sides, rear body, seats, seat belts, trim, anticorrosion treatment, frame | SM 9-1 to 9-33 |

### 08-Electrical

| File | Covers | Drawn from |
|---|---|---|
| `08-Electrical/electrical.md` | Battery, fuses, relays, bulbs, harness layout, electrical data of the engine electronics | SM 8-1 to 8-4, 6C, Electrical Diagrams; OM 5-24 to 5-27, 11-4; PC Fig. 55, 61 |
| `08-Electrical/EDC-Diagnostics/edc-blink-codes.md` | Reading and erasing blink codes, code table, diagnostic connector wiring | SM 6C-45, 6C-46, 6C-39, Electrical Diagrams-10 |
| `08-Electrical/Wiring-Diagrams/wiring-diagrams-index.md` | Which wiring diagram is on which PDF page (Service and Training Manual); ECU pin lists and harness drawings | SM Electrical Diagrams-2 to -25, 8-2 to 8-4, 6C-37 to 6C-40; TM wiring chapter |

### 09-Parts-Catalogue

All page references in this folder are PDF pages of the Parts Catalogue.

| File | Covers | Drawn from |
|---|---|---|
| `09-Parts-Catalogue/README.md` | What the catalogue PDF contains and how it is used | PC p.2, 34, 39-41 |
| `09-Parts-Catalogue/Figure-Index/figure-index.md` | Every figure with its PDF page: 1st REM supplement, basic catalogue, pick-up supplement | Whole PC |
| `09-Parts-Catalogue/Engine-Parts/engine-parts.md` | Parts lists Fig. 1-19 (engine) and Fig. 40 label update | PC p.58 onward, p.12 |
| `09-Parts-Catalogue/ZF-Specific-Parts/zf-gearbox-parts.md` | ZF figures 41A clutch, 43A housing, 45B gear lever, 79A handbrake; chassis-number break between LT-85 and ZF | PC p.110, 116, 122, 172, 270-278 |
| `09-Parts-Catalogue/Electrical-Parts/electrical-parts.md` | Fig. 60A rear lamps, Fig. 61 wiring harness changes | PC p.14, 15 |
| `09-Parts-Catalogue/Body-Parts/body-parts.md` | 1st REM body figures 80 to 112 (changed items) | PC p.17-29 |
| `09-Parts-Catalogue/Suspension-Brake-Parts/suspension-brake-parts.md` | Page list only for Fig. 64-79A; no parts lists extracted | PC p.152-172 |

### 10-Technical-Data

| File | Covers | Drawn from |
|---|---|---|
| `10-Technical-Data/technical-data.md` | Engine data, gearbox and transfer ratios (LT-85 as printed), dimensions, weights, tyres, capacities, bulbs; both values shown where the manuals disagree | SM 10-1 to 10-4, Section 0B; OM 11-1 to 11-4 |

### 11-Owner-Guide (Owner's Manual)

| File | Covers | Drawn from |
|---|---|---|
| `11-Owner-Guide/owners-manual-overview.md` | Contents of the Owner's Manual mapped to KB files; foreword | OM 0-1 |
| `11-Owner-Guide/Before-Driving/before-driving.md` | Keys, locks, seats, belts, mirrors, windows, bonnet, towing hooks | OM 1-1 to 1-10 |
| `11-Owner-Guide/instruments-controls.md` | Dashboard layout, instruments, warning lights, levers, switches | OM 2-1 to 2-12 |
| `11-Owner-Guide/interior-equipment.md` | Heating, air conditioning, interior light, radio, clock | OM 3-1 to 3-6 |
| `11-Owner-Guide/Driving-and-Maintenance/driving-maintenance.md` | Daily checks, starting, fuel, parking brake, pedals, gear and transfer levers, free wheel hubs | OM 4-1 to 4-8 |
| `11-Owner-Guide/Driving-and-Maintenance/owner-maintenance.md` | Owner maintenance schedules, oil, coolant, air filter, fuel system, brakes, steering, clutch, tyres and wheel change, battery, fuses, bulbs, wipers | OM 5-1 to 5-31 |
| `11-Owner-Guide/Breakdowns-Emergency/breakdowns-emergency.md` | Jack, jump starting, emergency repairs | OM 6-1 to 6-4 |
| `11-Owner-Guide/vehicle-care.md` | Cleaning, corrosion prevention | OM 7-1 to 7-3 |
| `11-Owner-Guide/driving-advice.md` | Off-road driving: gear selection, slopes, ditches, terrain types, fording | OM 8-1 to 8-4 |
| `11-Owner-Guide/Towing/towing-rules.md` | Load and weights, trailer towing, towing the PS-10 itself | OM 9-1 to 9-10, 11-2 |
| `11-Owner-Guide/specifications.md` | Chassis and engine number location, dimensions, weights, tyres, transmission, bulbs, engine, as printed in the Owner's Manual | OM 10-1, 11-1 to 11-4 |

### 12-Troubleshooting

| File | Covers | Drawn from |
|---|---|---|
| `12-Troubleshooting/troubleshooting-index.md` | Pointer list from symptom area to KB file and manual section | - |

## Topic to file

SM pages in printed notation; see `pdf-page-index.md` for PDF pages.

| Topic | File | Manual page |
|---|---|---|
| Air filter | `01-Maintenance-and-Lubrication/service-manual-maintenance.md` | SM 0B-11, 6C-48; OM 5-16 |
| Alignment (toe, camber, caster) | `04-Steering-Suspension-Wheels/steering-suspension.md` | SM 3A-2 to 3A-5 |
| Anticorrosion treatment | `07-Body/body-service.md` | SM 9-27 to 9-29 |
| Battery | `08-Electrical/electrical.md`, `11-Owner-Guide/Driving-and-Maintenance/owner-maintenance.md` | OM 5-24; PC Fig. 55 |
| Belts (alternator, water pump, A/C) | `02-Engine/Engine-Repair/engine-repair.md`, `01-Maintenance-and-Lubrication/service-manual-maintenance.md` | SM 0B-4, 6A-26, 6A-27 |
| Bleeding brakes | `05-Brakes/brakes.md` | SM 5-17 to 5-19 |
| Bleeding clutch | `03-Transmission/Clutch/clutch.md` | SM 7C-5, 7C-9 |
| Bleeding fuel system | `01-Maintenance-and-Lubrication/service-manual-maintenance.md` | SM 0B-13, 6C-8 |
| Blink codes | `08-Electrical/EDC-Diagnostics/edc-blink-codes.md` | SM 6C-45, 6C-46 |
| Brake fluid | `05-Brakes/brakes.md`, `01-Maintenance-and-Lubrication/service-manual-maintenance.md` | SM 0B-22, 5-17 |
| Brake pads, discs, calipers | `05-Brakes/brakes.md`, `05-Brakes/rear-brake-disc-replacement.md` | SM 5-14, 5-24 to 5-30 |
| Bulbs | `08-Electrical/electrical.md`, `11-Owner-Guide/Driving-and-Maintenance/owner-maintenance.md` | OM 5-28 to 5-31, 11-4 |
| Chassis and engine number location | `11-Owner-Guide/specifications.md` | OM 10-1; SM 6-2-2 |
| Clutch | `03-Transmission/Clutch/clutch.md` | SM 7C; 0B-19, 0B-20 |
| Clutch parts (ZF) | `09-Parts-Catalogue/ZF-Specific-Parts/zf-gearbox-parts.md` | PC Fig. 41A, p.110 |
| Coolant | `01-Maintenance-and-Lubrication/service-manual-maintenance.md`, `02-Engine/Cooling-System/cooling-system.md` | SM 0B-8 to 0B-10, 6B; OM 5-14, 5-15 |
| Cylinder head, valves | `02-Engine/Engine-Repair/engine-repair.md` | SM 6A-53, 6A-112 to 6A-126; TM engine p.8-14 |
| Diagnostic connector | `08-Electrical/EDC-Diagnostics/edc-blink-codes.md` | SM 6C-39, Electrical Diagrams-10 |
| Differential oil | `03-Transmission/Differentials/differentials.md` | SM 0B-17, 0B-33 |
| Differentials | `03-Transmission/Differentials/differentials.md` | SM 7E; 4A-5, 4B-3 |
| Dimensions and weights | `10-Technical-Data/technical-data.md` | SM 10-4; OM 11-1, 11-2 |
| Doors, locks, glass | `07-Body/body-service.md` | SM 9-2 to 9-10 |
| ECU (EDC MS 6.3) pin lists | `08-Electrical/electrical.md`, `08-Electrical/Wiring-Diagrams/wiring-diagrams-index.md` | SM 6C-37, 6C-39 |
| Engine oil and filter | `01-Maintenance-and-Lubrication/service-manual-maintenance.md`, `Owner/engine-oil.md` | SM 0B-5 to 0B-7, 6L-4; OM 5-12 to 5-14 |
| Engine torques | `02-Engine/Engine-Repair/engine-repair.md` | SM 6A-148 to 6A-152 |
| Exhaust | `02-Engine/Exhaust/exhaust-system.md` | SM 6K; 0B-12 |
| Fluids and lubricants list | `01-Maintenance-and-Lubrication/service-manual-maintenance.md`, `00-Master-Index/part-number-crossref.md` | SM 0B-33 |
| Free wheel hubs | `11-Owner-Guide/Driving-and-Maintenance/driving-maintenance.md` | OM 4-8 |
| Front axle, swivel pin, front hub | `06-Propeller-Shafts/propeller-shafts.md` | SM 4A-3 to 4A-21 |
| Fuel filter, prefilter | `01-Maintenance-and-Lubrication/service-manual-maintenance.md`, `02-Engine/Fuel-and-Emissions/fuel-system.md` | SM 0B-13, 0B-14, 6C-8, 6C-9, 6C-27, 6C-29 |
| Fuel system (common rail) | `02-Engine/Fuel-and-Emissions/fuel-system.md` | SM 6C-19 to 6C-46; TM fuel chapter |
| Fuses | `08-Electrical/electrical.md`, `11-Owner-Guide/Driving-and-Maintenance/owner-maintenance.md` | OM 5-25 to 5-27; SM Electrical Diagrams-2 |
| Gearbox (LT-85, not fitted) | `03-Transmission/Gearbox/lt85-gearbox.md` | SM 7A; 0B-15 |
| Gearbox (ZF, fitted) | `09-Parts-Catalogue/ZF-Specific-Parts/zf-gearbox-parts.md` | PC Fig. 43A, 45B; no service data in the manuals |
| Heater | `07-Body/Heater-Ventilation/heater-ventilation.md`, `11-Owner-Guide/interior-equipment.md` | SM 1A; OM 3-1 to 3-3 |
| Jack, jump starting | `11-Owner-Guide/Breakdowns-Emergency/breakdowns-emergency.md` | OM 6-1 to 6-3 |
| LSPV (load sensing valve) | `05-Brakes/brakes.md` | SM 5-8, 5-33 |
| Maintenance schedule | `01-Maintenance-and-Lubrication/service-manual-maintenance.md` | SM 0B-2, 0B-3; OM 5-3 to 5-8 |
| Oil pressure | `02-Engine/Lubrication/lubrication.md` | SM 6L-4, 6A-15 |
| Parking brake (transmission brake) | `05-Brakes/brakes.md` | SM 5-15, 5-23, 0B-23, 7D-9 |
| Part numbers | `00-Master-Index/part-number-crossref.md`, `09-Parts-Catalogue/Figure-Index/figure-index.md` | PC |
| Pistons, crankshaft, block | `02-Engine/Engine-Repair/engine-repair.md` | SM 6A-92 to 6A-111; TM engine p.15-34 |
| Power steering fluid, filter, bleeding | `04-Steering-Suspension-Wheels/steering-suspension.md` | SM 3B-11 to 3B-14, 0B-25, 0B-26 |
| Propeller shafts | `06-Propeller-Shafts/propeller-shafts.md` | SM 4C; 0B-18 |
| Rear axle shafts, rear hub | `06-Propeller-Shafts/propeller-shafts.md` | SM 4B-3 to 4B-11 |
| Relays | `08-Electrical/electrical.md` | OM 5-26, 5-27 |
| Seats, seat belts | `07-Body/body-service.md`, `11-Owner-Guide/Before-Driving/before-driving.md` | SM 9-21 to 9-25; OM 1-3 to 1-7 |
| Sensors (EDC) | `08-Electrical/electrical.md` | SM 6C-41 to 6C-44 |
| Service history of this vehicle | `01-Maintenance-and-Lubrication/maintenance-history.md` | Owner records |
| Special tools | `00-Master-Index/part-number-crossref.md`, section files | SM 6A-154 to 6A-159, 7A-40, 7D-36, 7E-18, 4A-23, 4B-13 |
| Speedometer drive and cable | `03-Transmission/Transfer-Case/transfer-box.md` (listed as PDF only) | SM 7D-12, 7D-16; 6C-39 (signal pins) |
| Steering box, rods, column | `04-Steering-Suspension-Wheels/steering-suspension.md` | SM 3B, 3C |
| Suspension (leaf springs, dampers) | `04-Steering-Suspension-Wheels/steering-suspension.md` | SM 3D, 3E |
| Thermostat, water pump, fan clutch | `02-Engine/Cooling-System/cooling-system.md` (description; procedures PDF only) | SM 6B-4 to 6B-7, 6A-30 |
| Timing belt | `02-Engine/Engine-Repair/engine-repair.md`, `02-Engine/General-Info/engine-general-info.md` | SM 6A-28, 6A-29, 0B-5; TM engine p.3-5 |
| Towing (trailer, and towing the vehicle) | `11-Owner-Guide/Towing/towing-rules.md` | OM 9-1 to 9-10 |
| Transfer box, transfer oil | `03-Transmission/Transfer-Case/transfer-box.md` | SM 7D; 0B-16 |
| Transfer lever, 4WD use | `11-Owner-Guide/Driving-and-Maintenance/driving-maintenance.md` | OM 4-7, 4-8 |
| Turbo | `02-Engine/Exhaust/exhaust-system.md` | SM 6C-51 to 6C-53, 6A-15, 6A-62; PC Fig. 21 p.84 |
| Tyre (size, rotation, wear diagnosis) | `04-Steering-Suspension-Wheels/steering-suspension.md`, `11-Owner-Guide/Driving-and-Maintenance/owner-maintenance.md` | SM 3F, 3-2-5, 0B-27; OM 5-21 to 5-23, 11-2 |
| Tyre pressures | Not printed in the manuals; OM 5-21 refers to the label at the driver's door opening | - |
| Valve play | `02-Engine/Engine-Repair/engine-repair.md` | SM 6A-49 to 6A-52; TM engine p.6-7 |
| Warning lights | `11-Owner-Guide/instruments-controls.md` | OM 2-4 to 2-9 |
| Wheel change | `11-Owner-Guide/Driving-and-Maintenance/owner-maintenance.md` | OM 5-23, 6-1 |
| Wheel nuts | `04-Steering-Suspension-Wheels/steering-suspension.md` | SM 3F-4, 3F-7, 0B-28; OM 5-23 |
| Windscreen | `07-Body/body-service.md` | SM 9-12 to 9-17 |
| Wiring diagrams | `08-Electrical/Wiring-Diagrams/wiring-diagrams-index.md` | SM Electrical Diagrams-2 to -25; TM wiring chapter |
| Wiring harness layout | `08-Electrical/electrical.md` | SM 8-2 to 8-4 |

## Projects

Under `/Projects/` (outside the Knowledge Base). Each folder's `README.md` holds the current state.

| Folder | One line |
|---|---|
| `Projects/Cruise Control Retrofit/` | Adding cruise control through the existing EDC MS 6.3 inputs with three buttons; blocked by the speedometer fault. Also holds the wiring plan, shopping list, EDC housing B pinout, research notes and fallback options. |
| `Projects/Speedometer Issue/` | Speedometer reads low and wanders when hot, recovers after cooling; suspected speed sensor or connector. Blocks cruise control. |
| `Projects/Turbo Investigation/` | Wastegate actuator was stuck, freed, still flutters; turbo identified as Mitsubishi TD04L; actuator sourcing and test pressures (SM 6C-52). |
