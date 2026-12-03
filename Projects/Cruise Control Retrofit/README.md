# Cruise Control Retrofit - Santana PS10 (24-BX-HS)

Retrofitting cruise control using the existing Bosch MS 6.3 EDC capability with custom buttons.

**Status:** blocked by the speedometer fault (`Projects/Speedometer Issue/`). The EDC needs a reliable speed signal. Crimp pins are ordered.

## Files

- [Wiring Plan](wiring-plan.md) - How each switch works and the build steps
- [Shopping List](shopping-list.md) - What to buy, what is ordered
- [EDC Housing B Pinout](edc-housing-b-pinout.md) - Full connector pin reference
- [Research Notes](research-notes.md) - Forum findings and background
- [Fallback Options](fallback-options.md) - Troubleshooting, diagnostic connector, ECU enable options

## The Short Version

The ECU supports cruise control and the brake and clutch switches are already wired. To do:

1. Solder wires to 4x Bosch BDK 2.8mm crimp pins (P/N 1928498056)
2. Insert into EDC Housing B at pins 1, 25, 32, 33
3. Route wires through the firewall to the cabin
4. Pin 32: permanent fused 12V ignition. Pins 33, 1, 25: momentary buttons fed by the same fused 12V
5. Test

## Decision: Pin 32 Wired Permanently

Pin 32 (cable 8154) uses normally-closed logic: continuous 12V = system armed, 0V = system off and stored speed erased. Source: Iveco forum t8593 and the Iveco Aufbauherstellerschulung document (web-sourced, to be confirmed by testing).

Pin 32 goes permanently to fused 12V ignition, so the system arms with the key. Only three momentary buttons are needed: SET+ (pin 33), SET- (pin 1), RES (pin 25). Brake and clutch cancel.

## Evidence

From the PS10 Service Manual:
- 6C-45: actuators with a continuous ON/OFF signal include "Cruise control (if fitted)"
- 6C-44: clutch and brake pedal sensors deactivate "cruise control (if fitted)"
- 6C-46: blink code 13 = Cruise Control (if fitted)

Web-sourced and owner-supplied:
- The Housing B pinout labels pins 1, 25, 32, 33 as cruise control
- Forum reports: 1999-2006 Daily III with electronic injection worked without ECU coding. The PS10 has the same MS 6.3 EDC family, but this is unconfirmed for the PS10 until tested

## Using It (from forum reports)

1. Drive above 30 km/h (some report 40), in gear, clutch released
2. Press SET+ once. The EDC holds the current speed
3. Tap SET+ / SET- to adjust
4. Brake or clutch cancels and keeps the stored speed; RES resumes it
5. There is no dashboard indicator

## If It Does Not Work

See [fallback-options.md](fallback-options.md): check power, brake and clutch switches, grounds and pin positions before assuming the ECU needs enabling.

**Why:** Highway cruise comfort. No Daily stalk fits the PS10 column.
