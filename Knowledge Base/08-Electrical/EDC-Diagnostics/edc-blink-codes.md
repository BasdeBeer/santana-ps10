# EDC Blink Codes

Source: Service Manual 6C-45 (procedure, PDF p.427) and 6C-46 (code table, PDF p.428). Engine 8140.43P with Bosch EDC MS 6.3.

The control unit checks the sensor signals against permitted limits and stores faults (6C-22). Stored faults are read as flashes of the EDC warning light, using the diagnosis button. The Owner's Manual shows a "Diagnosis switch" as item 19 on the instrument panel overview (Owner's Manual 2-1).

## Reading codes (6C-45)

1. With the ignition off, press the diagnosis button.
2. Two series of flashes of the EDC warning light, separated by a brief pause, give the code of the first stored error. (First series = first digit, second series = second digit; the manual does not spell this out, but the table uses two-digit codes.)
3. Press the button again to move on to the next error.
4. When the last error is reached, the first is repeated.

The list contains all stored errors, not only the active ones, in the chronological order in which they occurred.

## Erasing the error memory (6C-45)

1. With the ignition off, press the diagnosis button.
2. With the button still pressed, switch the ignition on.
3. Keep the button pressed for 5 seconds.
4. Release the button.
5. Switch off the ignition.

## Code table (6C-46)

"Warning light" is the state of the EDC warning light while that fault is present. Wording as printed, spelling corrected.

| Code | Warning light | Defect |
|---|---|---|
| 11 | on | Vehicle speed |
| 12 | on | Multiple switch state |
| 13 | off | Cruise control (if fitted) |
| 14 | flashing | Accelerator pedal |
| 15 | off | Clutch switch |
| 16 | on | Brake switch |
| 17 | off | Brake/accelerator plausibility |
| 18 | off | Diagnosis warning light |
| 19 | off | Air-conditioning (if fitted) |
| 21 | flashing | Coolant temperature sensor |
| 22 | off | Air temperature sensor |
| 23 | on | Fuel temperature sensor |
| 24 | flashing | Overfeed (boost) pressure sensor |
| 25 | off | Atmospheric pressure sensor |
| 27 | flashing | Electric fuel pump |
| 28 | off | Fuel heater |
| 29 | on | Fan (if fitted) |
| 31 | flashing | Cylinder 1 rocker (flow limiter) |
| 32 | flashing | Cylinder 2 rocker (flow limiter) |
| 33 | flashing | Cylinder 3 rocker (flow limiter) |
| 34 | flashing | Cylinder 4 rocker (flow limiter) |
| 35 | off | Battery voltage |
| 36 | off | Thermostarter warning light |
| 37 | off | Thermostarter (if fitted) |
| 38 | off | Thermostarter electro-valve (if fitted) |
| 39 | off | Thermostarter control (if fitted) |
| 44 | flashing | Variable geometry turbine (VGT) control (if fitted) |
| 45 | on | Variable geometry turbine (VGT) actuator (if fitted) |
| 51 | flashing | Injector 1 - cylinder 1 |
| 52 | flashing | Injector 4 - cylinder 2 |
| 53 | flashing | Injector 2 - cylinder 3 |
| 54 | flashing | Injector 3 - cylinder 4 |
| 57 | on | Bank 1 (cylinders 1, 4) |
| 58 | on | Bank 2 (cylinders 2, 3) |
| 61 | flashing | Engine speed sensor |
| 62 | flashing | Timing speed sensor |
| 64 | flashing | Engine overspeed |
| 71 | off | PWM signal (if fitted) |
| 72 | off | CAN bus inactive (if fitted) |
| 73 | off | CAN bus (if fitted) |
| 74 | off | CAN message (if fitted) |
| 75 | off | CAN line (if fitted) |
| 81 | flashing | High pressure fuel control |
| 82 | flashing | Fuel pressure sensor |
| 83 | flashing | Pressure regulator |
| 84 | off | 3rd piston deactivator electro-valve |
| 85 | on | EGR control (if fitted) |
| 86 | on | EGR valve (if fitted) |
| 87 | on | Air flow sensor (if fitted) |
| 88 | off | Ambient temperature sensor (if fitted) |
| 91 | flashing | Control board error |
| 92 | off | EPROM defect |
| 93 | flashing | EDC immobiliser (if fitted) |
| 94 | on | Main relay |
| 95 | off | After run test |
| 96 | flashing | Engine stop test (ECU) |
| 97 | flashing | Sensors supply |
| 98 | off | Control board error |
| 99 | on | ECU operating system |

There are no codes 26, 41-43, 46-49, 55, 56, 59, 63, 65-69, 76-79, 89 in the table. The manual gives no per-code test procedures.

## Diagnosis connector

The vehicle has no OBD-II socket in the manuals. It has a round multi-way diagnosis connector, drawn on Service Manual Electrical Diagrams-10 "Diagnosis Diagram" (PDF p.610; the drawing numbers positions 1 to 30). The manuals do not describe a scan-tool procedure.

Wiring to ECU connector "B" (vehicle side, 43 ways):

| ECU connector B pin | Function (6C-39) | Diagnosis connector pin | Wire colour on Diagrams-10 |
|---|---|---|---|
| 7 | K line | 2 | OW |
| 19 | L line | 1 | L |
| 28 | Phase signal | 23 per 6C-39; drawn to pin 28 on Diagrams-10 | GrY (also goes to the R.P.M. indicator in the combination meter) |

Also on Diagrams-10 (no text description in the manual):
- Diagnosis connector pin 27: WG wire, battery + via a 5 A cassette fuse (Diagrams-2).
- Diagnosis connector pin 11: P wire, ignition + via a 5 A cassette fuse (Diagrams-2); the same P wire is joined to ECU connector B pin 20.

The pin 23 / pin 28 discrepancy for the phase signal is in the manual itself. Check continuity on the vehicle before relying on either.

Related ECU pins (6C-39): B23 = blink-code pulse ground EDC; B21 = thermostarter control lamp ground.
