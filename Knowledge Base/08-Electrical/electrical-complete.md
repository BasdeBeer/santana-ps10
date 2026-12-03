# Santana PS10 Electrical System

Sources: Service Manual Section 8 (8-1 to 8-4), Section 6C, Electrical Diagrams-2 to -25; Owner's Manual 5-24 to 5-27 and 11-4; Parts Catalogue FIG.55 and FIG.61.

The manuals contain no electrical specifications (output, capacity, current draw) for the alternator or the starter motor, and no relay position table. What they do contain is listed below. For circuit detail use the diagrams themselves; see `Wiring-Diagrams/wiring-diagrams-index.md`.

---

## General (Service Manual 8-1)

- The electrical components work at 12 volts from the battery, negative terminal as ground.
- A colour code is used on the wiring to identify each circuit. The manual gives no legend for the colour abbreviations printed on the diagrams.

## Battery

- Part: PS-610004 "BATTERY ASSY, VB 88 AH" (Parts Catalogue FIG.55, PDF p.141). Positive cable PS-610015, ground cable PS-610016.
- Maintenance-free (no caps) batteries need no water. Conventional batteries: keep the level above the lower limit line, top up with distilled water (Owner's Manual 5-24).
- Check battery, terminals and holder periodically for corrosion; grease the terminals. Disconnect the negative cable if the vehicle is unused for a month or more, and before any work on the battery (Owner's Manual 5-24).
- Jump starting: use a 12 V battery only (Owner's Manual 6-2).

## Alternator and starter motor

- No electrical data in the manuals.
- Removal/installation: generator and front support Service Manual 6A-59, starting motor 6A-61.
- Circuit: Electrical Diagrams-25 (Charging System Diagram: starting motor, generator with regulator).

---

## Fuses

### Types and locations (Owner's Manual 5-25 to 5-27)

The Owner's Manual English text calls fuses "spark plugs" (translation error); it means fuses.

- **Main fuse**: takes current directly from the battery. If it blows, nothing electrical works. In the engine compartment.
- **Primary fuses**: between the main fuse and the individual fuses, one per load group. In the engine compartment. Use original Santana parts for main and primary fuses.
- **Individual fuses**: fuse box on the driver's side under the instrument panel. The list on the fuse box cover identifies rating and position.
- **Relay box (electronic injection)**: engine compartment, next to the left wing, under a protective cover. Fuse colours there: orange 5 A, red 10 A, transparent 25 A.
- **Micro-relay box (electronic injection)**: engine compartment, fixed to the bulkhead ("dashboard" in the manual), part of the main harness, under a protective cover. Fuse colours there: white 5 A, red 10 A, blue 15 A.
- Fuse box colours: red 10 A, blue 15 A, yellow 20 A.
- Switch the ignition off and the circuit off before pulling a fuse. Replace only with the same rating. If the new fuse blows again soon, there is a fault in the circuit.

### Instrument panel fuse box (Owner's Manual 5-26, PDF p.75)

Top row (left to right): A, A, B, C, D, E, F. Bottom row: G, H, I, J, K, L, LL.

| Position | Rating | Circuit (as printed) |
|---|---|---|
| A (two fuses) | 10 A + 10 A | Head R. / Head L. |
| B | 10 A | Dome |
| C | 15 A | Stop, Horn |
| D | 15 A | Hazard |
| E | 15 A | Rear defog |
| F | 20 A | Heater |
| G | 10 A | License |
| H | 10 A | Tail R. |
| I | 10 A | Tail L. |
| J | 20 A | Cigar, Radio |
| K | 15 A | Ig coil meter |
| L | 10 A | Turn back |
| LL | 15 A | Wiper wash |

### Fuses on the Power Supply Diagram, common rail (Service Manual Electrical Diagrams-2, PDF p.602)

Read from the diagram at high magnification. The diagram labels circuits slightly differently from the Owner's Manual cover list above; the ratings agree.

Fuse box in the charging harness (large fuses):

| Rating | Feeds |
|---|---|
| 80 A | Generator (power) |
| 80 A | Starting heater relay; via a 10 A main-harness cassette fuse, the starting heater valve relay |
| 60 A | Ignition switch; No. 11 relay contact (ECM supply), fuel pump relay fuse, cooling fan clutch relay, diagnosis (battery +) fuse |
| 50 A | Instrument panel fuse box (permanent feed, WY wire); fuel heater relay via 15 A cassette fuse |

Separate "fuse cable" on the battery + cable: 50 A, feeding the headlight relay and the headlight/sidelight fuses.

Instrument panel fuse box, in diagram order:

| Rating | Diagram label |
|---|---|
| 10 A | License plate light |
| 10 A | Position light (right) |
| 10 A | Position light (left) |
| 15 A | Ignition coil / instrument panel |
| 10 A | Rear turn |
| 15 A | Wiper-washer |
| 15 A | Rear defogger |
| 20 A | Heater motor |
| 20 A | Cigar lighter |
| 10 A | Dome light |
| 15 A | Stop light |
| 15 A | Hazard switch, radio and clock |
| 10 A | Headlight relay |
| 10 A | Sidelight |

Cassette (in-line) fuses:

| Rating | Harness | Feeds |
|---|---|---|
| 10 A | Instrument panel | Rear fog relay |
| 10 A | Main | Starting heater valve relay |
| 15 A | Main | Fuel heater relay |
| 5 A | Main | Diagnosis (+IG) |
| 10 A | Main | Fuel pump relay |
| 5 A | Main | Diagnosis (battery +) |
| 25 A | Main | ECM power supply |
| 10 A | Main | ECM power supply |

The two ECM supply fuses are fed through "No. 11 relay (main harness relay box)", whose coil goes to way 40 of the ECM vehicle-side connector (connector B pin 40 = main relay ground, Service Manual 6C-39).

### Fuse part numbers (Parts Catalogue FIG.61 Wiring Harness, PDF p.147-148)

| Part no. | Rating | Remark |
|---|---|---|
| 35155-00000 | 10 A | |
| 35156-00000 | 15 A | |
| 35157-00000 | 20 A | |
| 09481-86CT0-050 | 5 A | Type 2 |
| 09481-25103 | 25 A | Type 2 |
| 09481-86CT0-500 | 50 A | |
| 09481-86CT0-600 | 60 A | |
| 09481-86CT0-700 | 70 A | Type 1 |
| 09481-86CT0-800 | 80 A | Type 1 (1 off), Type 2 (2 off) |

## Relays

The manuals have no relay table. Relays appear only on the individual wiring diagrams (relay box and micro-relay box are drawn on several of the common-rail diagrams, Electrical Diagrams-5 to -11; No. 11 main relay on Diagrams-2). Read the diagram for the circuit concerned.

---

## Bulbs (Owner's Manual 11-4, PDF p.115)

| Lamp | Bulb |
|---|---|
| Front headlights | 12 V 60/55 W |
| Front turn signal ("intermittent light") | 12 V 21 W |
| Rear turn signal | 12 V 21 W |
| Rear brake lamp | 12 V 21 W |
| Rear parking lamp | 12 V 2 x 10 W |
| Reverse lamp | 12 V 21 W |
| Anti-fog lamp | 12 V 21 W |
| Number plate lamp | 12 V 5 W |
| Interior light | 12 V 5 W |
| Instrument panel (speedometer and tachometer) | 12 V 3 x 3 W |
| Warning and indicator lights | 12 V 12 x 1.2 W |

Bulb replacement procedures: Owner's Manual 5-28 to 5-31. Do not touch a bulb just after switching off; hold new bulbs with a clean cloth (5-31).

---

## Harness layout (Service Manual 8-2 to 8-4)

The pages are drawings with numbered callouts; the legends are reproduced here.

**Right fender and left fender, main wiring (8-2), one shared legend:**
1. Battery
2. Head-light regulator
3. Head-light
4. Horn
5. Turn and side lights
6. To floor wiring
7. To instrument panel wiring
8. Thermo starter relay
9. Relays
10. Fuse box
11. Wind-screen wiper tank
12. Wind-screen wiper pump
13. To lateral turn lights
14. To engine wiring

**Front, main wiring (8-3):**
1. Wiper motor
2. Floor wiring
3. Instrument panel wiring
4. Negative terminal (ground on gear box)
5. To engine wiring
6. Main wiring
7. Starting motor

**Engine compartment, engine wiring (8-3):**
1. To main wiring
2. Thermo starter relay
3. Fuse box
4. Starting motor
5. Generator
6. Switch

**Instrument panel wiring (8-4):**
1. Fuses
2. To main wiring
3. To electrical control
4. To combination panel
5. To brake light switch
6. To starting motor switch assy
7. To preformed A/C wiring (optional)
8. To clock
9. To fan motor

**Floor wiring (8-4):**
1. To left rear light
2. To defrosting electric pad
3. To right rear light and license light
4. To courtesy light
5. To main wiring
6. To reverse switch
7. To parking brake switch
8. To 4WD switch

Harness part numbers (Parts Catalogue FIG.61): instrument panel PS-610095 (Type 1) / PS-610103 (Type 2); main PS-610000 / PS-610104; floor PS-610002 / PS-610114; engine PS-610003 / PS-610105.

---

## Engine electronics (EDC MS 6.3), electrical data from Service Manual 6C

- Control unit: Bosch MS 6.3, on the left side of the engine bay, two 43-pole connectors: A for engine components, B for vehicle components (6C-37). Pin lists: connector A 6C-37, connector B 6C-39. Connection diagrams: 6C-38 (A), 6C-40 (B), and Electrical Diagrams-3 and -4.
- Electric feed pump (6C-28): delivery pressure 2.5 bar, flow > 155 l/h, supply 13.5 V, < 5 A, coil resistance at 20 °C 28.5 Ohm. ECU pins A7/A8. Internal pressure valve opens above 5 bar.
- Fuel temperature sensor (6C-42): NTC, in the fuel filter, ECU pins A15/A30. The coolant temperature sensor (pins A1/A30) has the same characteristic:

| Temperature | Resistance |
|---|---|
| -40 °C | 48.30 kOhm |
| -20 °C | 15.46 kOhm |
| 0 °C | 5.89 kOhm |
| 20 °C | 2.50 kOhm |
| 40 °C | 1.17 kOhm |
| 60 °C | 0.59 kOhm |
| 80 °C | 0.32 kOhm |
| 100 °C | 0.19 kOhm |
| 120 °C | 0.11 kOhm |

- Fuel heater in filter: relay driven from ECU pin A32 (6C-37); fuse 15 A (Diagrams-2).
- Blink codes and the diagnosis connector: see `EDC-Diagnostics/edc-blink-codes.md`.
