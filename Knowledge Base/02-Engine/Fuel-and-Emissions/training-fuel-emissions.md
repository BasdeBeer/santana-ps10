# Santana PS10 EIII - Engine Fuel and Emission Control System (Training Manual)

**Engine:** Iveco 8140.43 common rail (8140.43S / 8140.43P), Bosch EDC MS6.3
**Source:** Santana Training Manual, chapter "Engine Fuel and Emission Control System", pages 2-20 (PDF pages 70-88). The same text is in Service Manual section 6C (6C-4, 6C-19 to 6C-31).
**Scope:** only pages 2-20 of the chapter are extracted here (generalities, fuel system up to the high pressure pump). The chapter continues with pressure regulator, rail, electro-injectors, thermostarter, air intake system (p. 42), electric/electronic components (p. 50), blink codes (p. 82) and system function (p. 86); for those see the PDF or Service Manual 6C.

Wiring diagrams are on Training p. 11, 14-18 (refer to the PDF).

---

## 1. Generalities (Training p. 3-4; Service Manual 6C-19)

**Warning:** due to the high pressure reached by the fuel (1350 bar) it is dangerous to handle the high pressure pipe outlets when the engine is running or there is pressure in the hydraulic accumulator (Rail).

### 1.1 Main Characteristics

- High injection pressure (1350 bar) availability.
- The possibility of modulating this pressure between 150 bar and the maximum 1350 bar, independently of the rotation speed and the engine load.
- High regimes (up to 6000 rpm) acting capacity.
- Injection pressure control (before and during the injection).
- Fuel consumption reduction.
- Emissions reduction.

### 1.2 Main Functions

- Fuel temperature control
- Engine coolant temperature control
- Quantity of injected fuel control
- Minimum regime (idle) control
- Fuel cut-off when pedal is released
- Cylinder balance at minimum control
- Anti-chattering (anti-surge)
- Fumes when accelerating control
- Maximum regime limit control
- Thermostarter control
- Air-conditioning (if fitted) control
- Auxiliary fuel pump control
- Cylinder position control
- Advance of main injection and pilot injection control
- Closed cycle injection pressure control
- Overfeeding (boost) pressure control

The system allows a pre-injection (pilot injection before TDC) with the advantage of reducing the rate of pressure rise in the combustion chamber, reducing the combustion noise typical of direct injection engines.

### 1.3 Common Rail Electronic Injection System Components (Training p. 5 figure; Service Manual 6C-20)

1. Engine speed sensor
2. Battery
3. Thermostarter spark plug
4. Thermostarter electro-valve
5. Camshaft speed sensor
6. Electro-injectors
7. Hydraulic accumulator (Rail)
8. Coolant temperature sensor
9. Electro-magnetic fan
10. Hydraulic accumulator (Rail) fuel pressure sensor
11. Air-conditioning compressor (if fitted)
12. High pressure pump
13. 3rd piston deactivator valve
14. Fuel pressure regulator
15. Fuel filter
16. Fuel heater
17. Fuel temperature sensor
18. Electric feed pump
19. Fuel prefilter
20. Fuel tank
21. Electronic control unit
22. Multiple connector (5-way)
23. Hydraulic accumulator (Rail) fuel pressure limiter
24. Accelerator stroke sensor
25. Clutch pedal sensor
26. Brake pedal sensor
27. Thermostarter warning light
28. Speedometer
29. Rev counter
30. Admission collector air pressure and temperature sensor

(Numbering as in Service Manual 6C-20. The Training Manual legend omits item 23 and shows the pressure limiter as 24.)

---

## 2. Fuel System

### 2.1 General Description (Training p. 6-7; Service Manual 6C-4)

The fuel system for vehicles with common rail engines is made up of:

- A fuel tank.
- A prefilter positioned between the tank and the electric feed pump.
- An electric feed pump which moves the fuel from the tank to the high pressure fuel pump.
- A fuel filter which also incorporates a fuel pre-heater, a fuel temperature sensor, a fuel heater control, an obstructed (clogged) filter sensor and a water-in-fuel sensor.
- A high pressure fuel pump, capable of supplying fuel to the electro-injectors at a maximum pressure of 1350 bar.
- A hydraulic accumulator (rail) which incorporates a pressure sensor.
- Four fuel electro-injectors.
- An electro-valve which controls the flow of fuel to the thermostarter for pre/post heating of the intake air when the coolant, intake air or fuel temperature is below 0 °C.
- A thermostarter spark plug attached to the intake manifold, which carries out pre/post heating when the ignition is on and the coolant, intake air or fuel temperature is below 0 °C.
- A multiple return collector (5-way).

### 2.2 Operation (Training p. 8; Service Manual 6C-25)

- A piston pump supplies the fuel at a regulated pressure equivalent to that of the injection (up to 1350 bar).
- A two-way electro-valve takes from the pump supply the appropriate amount of fuel to regulate the desired pressure value.
- The pressurized fuel accumulates in a collector (rail) which damps the pressure oscillations (ripple).
- The electro-injectors are fed by the rail. Their working is determined by the excitation of a rapid electromagnetic actuator (integrated in the body of each electro-injector) which opens an orifice, causing a pressure difference. This difference allows the opening of the injector needle, producing the spray.
- An electronic control unit, in which the control and power stages for driving the electro-injectors are integrated, controls the entire injection system. Sensors connected to the control unit determine the state of the engine and the injection system at every moment, as well as the demand for power by the driver.
- Moreover, the system can control an actuator for the EGR and for a turbocompressor with waste-gate or a variable geometry turbocompressor. (General system description; the PS10 turbocharger specification table, Service Manual 6A-15, lists a mechanical pressure-limiting valve.)

### 2.3 High Pressure Electronic Injection System Functional Diagram (Training p. 9; Service Manual 6C-25)

Legend of the diagram:

1. 3rd piston deactivator valve
2. Crankshaft position sensor
3. High pressure pump
4. Pressure regulator
5. Other actuators (thermostarter, fuel heater, electro-fan control, air conditioning compressor control)
6. Electronic control unit with atmospheric pressure sensor
7. Other sensors (accelerator, brake, clutch, vehicle speed, water temperature, admission air temperature)
8. Hydraulic accumulator (Rail) pressure sensor
9. Fuel tank
10. Prefilter
11. Fuel supply electro-pump
12. Fuel filter
13. Filter over-pressure valve
14. Multiple connector for excess fuel (5-way)
15. Hydraulic accumulator (rail) pressure limiter
16. Hydraulic accumulator (Rail)
17. Electro-injectors
18. Camshaft position sensor

---

## 2.4 Electric Feed Pump (Training p. 10-11; Service Manual 6C-28)

- Rotary pump with integrated by-pass, fitted in the suction line on the rear left side of the body.
- The fuel electro-pump is of the roller volumetric type, with brush motor and permanent magnet excitation.
- The rotor, driven by the motor, creates volumes which move from the suction opening to the delivery opening. These volumes are delimited by the rollers, which press against the outer ring while the motor rotates.
- The pump has two valves: a non-return valve to avoid the emptying of the fuel system with the pump stopped, and a pressure valve which connects delivery with suction when pressures above 5 bar occur.

| Characteristic | Value |
|---|---|
| Delivery pressure | 2.5 bar |
| Flow | > 155 l/h |
| Supply | 13.5 V, < 5 A |
| Coil resistance at 20 °C | 28.5 Ohm |

ECU pins (connector "A"): A07 = positive for fuel pump relay command; A08 = relay ground.
Blink code 27 (warning light flashing): electric feed pump.

---

## 2.5 Fuel Filter (Training p. 12; Service Manual 6C-29)

- The main fuel filter is formed by a bracket [1] and a filter element [3]; between the two is placed the fuel heater [2].
- It has a clogged filter sensor [5], a fuel temperature sensor and fuel heater control [6], and a water-in-fuel sensor [4].
- The control unit adjusts the amount of fuel to be injected into the cylinders according to the fuel temperature.

| Characteristic | Value |
|---|---|
| Filter grade | 5 microns |
| Internal working pressure | 0.6 bar |

### 2.5.1 Fuel Temperature Sensor (Training p. 13-16)

- Integrated in the fuel filter.
- When the fuel temperature is excessive (high ambient temperature, engine at full load and tank on reserve) the correct lubrication of the high pressure pump cannot be guaranteed.
- When fuel temperature is over 75 °C, the control unit orders the pressure regulator to reduce the pressure level (not the injection time). If the temperature goes above 90 °C, power is reduced to 60%.
- The control unit, using the value received, determines the fuel density and volume, correcting the delivery and limiting the engine performance.
- It is an NTC sensor:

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

ECU pins (connector "A"): A15 = positive fuel temperature sensor signal; A30 = coolant and fuel temperature sensor ground.
Blink code 23 (warning light on): fuel temperature sensor.

Check (Training p. 15-16):
- Sensor disconnected, ignition switch ON: 5 V must be present at the harness connector. If not: wire open or shorted to power/ground, poor A-15 connection, wire open or poor A-30 connection, or ECM default. If yes: sensor default.
- Sensor disconnected: measure sensor resistance against the temperature table above. If it does not match: sensor default.

### 2.5.2 Fuel Heater in Filter (Training p. 17)

The manual gives only the wiring diagram (ECM - relay - fuel heater).

ECU pins (connector "A"): A32 = positive of relay for fuel heater in filter; A08 = relay ground.
Blink code 28 (warning light off): fuel heater.

### 2.5.3 Fuel Filter Clog and Water Presence Switches (Training p. 18)

Wiring diagram only: fuel filter clog lamp and clog switch; fuel filter water presence switch and water presence lamp.

---

## 2.6 High Pressure Pump (Training p. 19)

- It is attached to the auxiliary organs group, does not need to be timed (phased), and is driven by the timing belt.
- Each pumping element is composed of a piston [5] driven by a cam [11] integral with the pump shaft [6], an admission valve [3] and a delivery valve [8].
- The high pressure pump must be supplied with a pressure of at least 0.5 bar by the electric pump.
- The maximum delivery pressure reaches 1350 bar.
- The delivery pressure is controlled by a pressure regulating electro-valve fitted in the pump.
- The pump is lubricated and cooled by the fuel itself through internal passages. The pump is also fitted with a 3rd piston deactivator valve.

| Characteristic | Value |
|---|---|
| Type | Radial piston pump |
| Number of pumping elements | 3 |
| Total cylinder capacity | 0.7 c.c. |
| Volumetric output | > 80% at 1000 bar, from 500 to 3000 rpm pump speed |
| Operating pressure | 1350 bar |
| Power absorbed | 3.2 kW at 1000 bar and 3000 rpm pump speed |
| Maximum speed | 3000 rpm |
| Supply | Pressurized diesel at 0.5 bar, with minimum flow equivalent to 0.5 l/min plus the flow absorbed by the high pressure stage |

### 2.6.1 3rd Piston Deactivator (Training p. 20)

- The 3rd piston deactivator is made up of an electro-valve [1] which, using a shaft [2], keeps the admission valve [3] of the 3rd piston open during its delivery stage.
- The electro-valve [1] is operated by the electronic control unit when the engine, turning at a regime above 4200 rpm, does not increase power.
- The fuel discharged through the admission valve (about 1/3 of the flow) rejoins the high pressure pump admission fuel.

**The 3rd piston deactivator device cannot be manipulated during service. In the event of breakdown, replace the high pressure pump.**

---

## Related

- Engine special tools (790965 etc.) and common rail union torques: see `../Engine-Repair/training-engine-repair.md` sections 8 and 10.
- ECU connector pin tables: Service Manual 6C-37 to 6C-40.
- Emission values: Service Manual 6C-6.
