# Speedometer Issue - Santana PS10 (24-BX-HS)

## Symptom

- Shows 10% slow after 80-100 km of driving
- Recovers after 15 minutes cooling
- Needle wanders at constant speed

## What the Manuals Say

- The speedometer is cable-driven. The Parts Catalogue lists a speedometer cable for the ZF gearbox, PS-210514, and a ZF speedometer head, G610008-001 (Fig. 57, PDF p.143). The LT-85 parts (cable PS-210124, head A610008-001) do not apply to this vehicle.
- The engine ECU takes its vehicle speed signal from the instrument cluster, not from a sensor on the gearbox: ECU connector B pin 4 is "Speedometer signal (Pin B13)" and pin 14 is "Speedometer signal ground (Pin B5)", where B13 and B5 are instrument cluster pins (Service Manual 6C-39, PDF p.421).
- Blink code 11 = vehicle speed (6C-46).

## Likely Cause (inference, not confirmed)

An earlier note here assumed a heat-affected electrical speed sensor or connector on the gearbox or transfer case. The manuals show no such sensor. With a cable drive, the candidates are:

- The speedometer cable: dry, kinked or routed near the exhaust, binding as it warms up. A wandering needle is typical of a binding cable (general knowledge, not from the manuals).
- The speedometer head itself.
- The cable drive at the transfer box end.

## To Check

- Cable routing, especially near the exhaust, and the tightness of both end fittings
- Disconnect the cable at the cluster and spin the inner by hand: it should turn smoothly without tight spots
- Whether the odometer also runs slow when the needle reads low (cable or drive) or keeps counting correctly (needle mechanism in the head)
- Compare against GPS speed cold and hot

## Dependency

Must be fixed before the cruise control retrofit. The EDC gets its speed signal from the instrument cluster, so a wrong or unsteady speedometer reading means a wrong or unsteady signal for cruise control.
