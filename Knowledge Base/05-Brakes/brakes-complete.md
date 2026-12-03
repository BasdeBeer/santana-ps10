# Brakes (Service Manual Section 5)

**Source:** Service Manual PS10.pdf, Section 5 BRAKES, pages 5-1 to 5-36 (PDF pages 172-207).
Page references below use the manual's own notation (e.g. "5-14").
Rear disc removal with hub strip-down: see `rear-brake-disc-replacement.md`.

**Notation:** the manual writes torque ranges as "1 ÷ 1.6"; here they are written "1–1.6" (minimum–maximum).

**General note (5-1):** All brake fasteners are important attaching parts. Replace only with the same part number or an equivalent part; do not use a part of lesser quality or substitute design. Use the specified torque values. No welding.

---

## Quick Reference

### Tightening torques (5-35)

| Element | Kg-m | Nm |
|---------|------|-----|
| Nuts fixing master cylinder | 1–1.6 | 10–16 |
| Nuts fixing brake booster lung to support | 1.1–1.3 (see note 1) | 11–13 (see note 1) |
| Counter nut adjusting stop light switch | 1–1.5 | 10–15 |
| Wheel nuts | 11–17 | 110–170 |
| Screws fixing brake caliper | 3.1–3.5 | 31–35 |
| Nut fixing hose brake to caliper | 2–2.5 | 20–25 |
| Screws fixing the LSPV assembly to framework | 1.8–2.8 | 18–28 |
| Screws fixing LSPV support spring | 1.8–2.8 | 18–28 |
| Screws fixing brake disc to hub | 3.5 | 35 |
| LSPV valve purger | 1–1.3 | 10–13 |
| Linkages fixing brake pipes to LSPV | 1.4–1.8 | 14–18 |
| Nut fixing LSPV adjustment | 1.8–2.8 | 18–28 |
| Linkages fixing brake pipes to master cylinder | 1.4–1.8 | 14–18 |
| Screws fixing brake caliper support | 6.5–7.5 | 65–75 |

Note 1 (manual inconsistency): the table on 5-35 gives 1.1–1.3 Kg-m (11–13 Nm) for the booster-to-support nuts, but the procedures on 5-12 and 5-32 give 1–1.6 Kg-m (10–16 Nm) for the same nuts. The table range lies inside the procedure range.

The manual gives no torque for the caliper bleed (purging) screws; 5-18 only says "tighten moderately". The 10–13 Nm purger value is for the LSPV purger.

### Assembly data and tolerances (5-35, with 5-14 / 5-30)

| Concept | Data |
|---------|------|
| Brake pedal free height | ~105 mm |
| Brake booster lung fork length (B) | 147.5 ±0.5 mm (see note 2) |
| Stop light switch play | 0.5–1 mm |
| Brake pedal height in braking position (approx. 30 kg load, engine running) | ~71 mm |
| Parking brake maximum efficiency | Point 7 of ratchet |
| Brake disc maximum deflection (runout) | 0.15 mm |
| LSPV valve spring length (L) | 150 ±1 mm |
| Vacuum pressure at 1000 rpm (5-20) | 850 mbar |

| | Standard | Service limit |
|---|----------|---------------|
| Brake disc thickness, front (5-14, 5-30) | 20 mm | 18 mm (see note 3) |
| Brake disc thickness, rear (5-14, 5-30) | 10 mm | 9 mm |
| Brake pad thickness, front (5-14) | 15.30 mm | 8 mm |
| Brake pad thickness, rear (5-14) | 15.60 mm | 8.2 mm |

Note 2 (manual inconsistency): 5-12 and 5-35 print the fork length tolerance as ±0.5 mm; 5-32 prints ±0,05 mm.

Note 3 (manual misprint): the summary table on 5-35 lists the front brake disc service limit as "8 mm". The tables on 5-14 and 5-30 both give 18 mm (standard 20 mm). Use 18 mm; 8 mm is the front pad limit.

### Required service materials (5-36)

| Application point | Product type | Ref. |
|-------------------|--------------|------|
| LSPV valve spring connection | Grease AGUILA 95 | 790999 |
| Brake circuit | Liquid DOT-4 | 791002 |

Special tool: Girling hose clamp ref. 181661 (5-25).

---

## General Description

### System (5-3)

- Pressing the pedal generates hydraulic pressure in the tandem master cylinder.
- Three pipes are connected to the master cylinder, forming two independent circuits: one for the front brakes (right and left), one for the rear brakes (right and left).
- A load sensing pressure valve (LSPV) is placed between the master cylinder and the rear brakes.
- Disc brakes front and rear.
- Parking brake is mechanical: a drum-type brake at the transfer box output, acting on the rear propeller shaft, operated by a cable and rods.

### Brake caliper (5-4)

- The caliper is mounted on the caliper holder (support) with two fixing screws.
- Front caliper: two pistons. Rear caliper: single piston. One cylinder per piston.
- Fluid pressure pushes the piston-side pad against the disc; the same pressure slides the caliper so the opposite pad is pushed against the disc.

Notes (5-4):
- Lubricate parts as specified. Do not use lubricated shop air on brake parts (damage to rubber components).
- If any component is removed or a line disconnected, bleed the brake system.
- Replace pads in axle sets only.
- Torque values are for dry, unlubricated fasteners.

### Master cylinder (5-5)

- Two pistons and three seals.
- Primary chamber "a" acts on the rear wheel brakes; secondary chamber "b" acts on the front wheel brakes.
- Pressing the pedal moves primary piston "A", generating pressure in chamber "a"; this pressure and the return spring force push secondary piston "B", generating pressure in chamber "b".

Notes (5-5):
- Lubricate rubber parts with clean, fresh brake fluid to ease assembly.
- If any hydraulic component is removed or a brake line disconnected, bleed the brake system.
- The note on 5-5 mentions repair kits, but 5-13 and 5-31 state that the master cylinder must not be repaired; it is replaced as an assembly.

### Vacuum pump (5-6)

Located in the auxiliary organs group. It generates vacuum continuously and supplies the brake booster, which converts it into linear force on the rod acting on the master cylinder piston.

### Brake booster (5-7)

- Pedal released: vacuum acts on both chambers "A" and "B"; control valve "C" keeps the chambers connected and keeps outside air out of chamber "B".
- Pedal pressed: valve "C" closes the connection between "A" and "B" and admits outside air to chamber "B". Vacuum remains in chamber "A" (master cylinder side), membrane "D" moves towards that side and pushes rod "E", which drives the master cylinder pistons.

### LSPV - load sensing pressure valve (5-8)

- Part of the circuit between the master cylinder and the rear brakes. Controls the pressure applied to the rear brakes according to vehicle load, so the rear wheels do not lock too early.
- If the front hydraulic circuit fails, the LSPV releases this control and master cylinder pressure is applied directly to the rear brakes.
- Mounted on the vehicle frame; the lever end is connected to the rear axle housing through the sensing spring and its support.
- Unladen: the spring pulls weakly on the lever, force on the LSPV piston is low, and the rear pressure curve is lower. Laden: the spring pulls more strongly, and the rear pressure curve is higher.
- Parts (figure 5-8): 1 LSPV, 2 LSPV lever, 3 connecting spring, 4 spring support.

---

## Diagnostics (5-9 to 5-11)

### Road testing brakes (5-9)

Test on a dry, clean, smooth, reasonably level road that is not crowned. Apply the brakes with light and heavy pedal forces at various speeds and check that the vehicle stops evenly and effectively. Also drive without braking to see whether the vehicle leads to one side; if it does, check tyre pressure, front end alignment and front suspension attachments for looseness.

### Brake fluid leaks (5-9)

Check the master cylinder fluid level. A slight drop results from normal lining wear; an abnormally low level indicates a leak. Check the entire system; if even slight evidence of leakage is found, correct the cause or replace defective parts. If the level is below the reservoir minimum, refill with the specified brake fluid.

### Substandard or contaminated brake fluid (5-9)

- Improper brake fluid, mineral oil or water in the fluid may cause the fluid to boil or rubber components to deteriorate.
- Swollen primary piston cups mean the rubber parts have deteriorated.
- If rubber deterioration is evident: disassemble all hydraulic parts and wash with alcohol; dry with compressed air before assembly to keep alcohol out of the system; replace all rubber parts in the system, including hoses. Check for fluid on the linings; if excessive, replace the linings.
- If the master cylinder piston seals are satisfactory, check for leakage or excessive heat conditions. If none found, drain the fluid, flush with brake fluid, refill and bleed.
- Flush the system if there is any doubt about the grade of fluid in it.

### Diagnosis table (5-10, 5-11)

| Condition | Possible cause | Correction |
|-----------|----------------|------------|
| Not enough braking force | Brake oil leakage | Find the location of the leaks and repair |
| | Discs or pads stained with oil | Clean or substitute |
| | Overheated brakes | Find the reason and repair |
| | Broken shoe linings, stained with oil or wet with water | Repair or substitute |
| | Air in system | Purge the system |
| | Badly adjusted LSPV connecting spring length | Revise or adjust |
| | Broken LSPV connecting spring | Substitute |
| | Faulty spring connectors | Substitute |
| Brake pull (brakes not working in unison) | Uneven tyre pressure | Inflate uniformly |
| | Wheel alignment inadequately adjusted | Correct as specified |
| | Unequal tyres on same axle | Use tyres with tread as equal as possible on the same axle |
| | Damaged pipes or brake hoses | Look for damaged hoses |
| | Faulty running of the brake caliper assembly | Check for seized or faulty pistons and check the caliper sliding bushing lubrication |
| | Loosened suspension pieces | Check all fixtures at suspension |
| | Loosened brake caliper | Check and tighten fixing elements to specification |
| Noises (free brakes screech) | Wear of brake pads | Substitute brake pads |
| Rear wheel brakes blocking too early | Badly adjusted LSPV connecting spring length | Check or correct |
| | Faulty LSPV assembly | Substitute the assembly |
| Excessive pedal travel | Partial brake system failure | Check brake system and carry out necessary repairs |
| | Not enough brake fluid in the tank | Fill with recommended brake fluid. Check for leaks and air in the system. Check warning light. If required, purge the system |
| | Air in the system (soft/spongy pedal) | Purge the system |
| Dragging brakes (light drag on all disc brakes after releasing the pedal) | Master cylinder pistons do not return correctly | "Repair master cylinder" (per 5-13/5-31 the master cylinder is replaced, not repaired) |
| | Damaged or strangled pipes or hoses | Look for damaged hoses or tubes and replace with new hoses and/or steel tubes |
| | Wheel cylinder or brake caliper piston sticking | Repair as required |
| Brake pedal beats (when pedal is pressed) | Damaged or loose wheel bearing | Substitute wheel bearings |
| | Excessive disc lateral run-out | "Read instructions" (disc inspection, 5-14) |
| | Parallelism not within specifications | "Read instructions" (disc inspection, 5-14) |
| Braking noises | Loose front wheel bearings | Substitute wheel bearings |
| | Loosened fixing elements | Substitute or tighten fixing elements |

---

## On-Vehicle Service

### Brake pedal free height adjustment (5-12)

Free height "A" of brake pedal: ~105 mm.

1. Check brake pedal free height.
2. If out of specification, adjust the booster ("lung") fork length:
3. Remove nuts (2) fixing master cylinder (1) and take away the master cylinder assembly and fluid tank.
4. Disconnect vacuum tube (3) from the booster (4).
5. Remove the rubber cap of the brake pedal support and disconnect fork (5) from the pedal.
6. Withdraw booster (4) by removing nuts (6) fixing it to the pedal support.
7. Check fork length (B): **147.5 ±0.5 mm**.
8. Adjust the length at the fork and fix the position with the counter nut.
9. Refit booster and master cylinder in reverse order.

Torques (5-12):
- Nuts fixing booster to pedal support: 1–1.6 Kg-m (10–16 Nm) (5-35 table: 11–13 Nm, see note 1)
- Nuts fixing master cylinder to booster: 1–1.6 Kg-m (10–16 Nm)

### Stop light switch adjustment (5-13)

1. Pull the brake pedal towards you and hold it.
2. Adjust the switch position so that play (A) between the thread end and the brake pedal is **0.5–1 mm**.
3. Tighten counter nut (1): 1–1.5 Kg-m (10–15 Nm).

### Brake pedal travel check (5-13)

1. Start engine.
2. Depress brake pedal a few times.
3. Depress brake pedal with about 30 kg load and check distance (A) between the pedal and the floor: **~71 mm**.
4. If the distance is less than specified:
   - Air in the brake circuit: purge the circuit (5-17).
   - Pedal height maladjusted: adjust at the booster fork (5-12).

### Master cylinder inspection (5-13)

1. Check for a cracked master cylinder casting or brake fluid around the master cylinder. Even a drop of fluid counts as a leak; anything damp is abnormal.
2. If any leak is detected, replace the master cylinder (5-31).

The master cylinder must not be repaired; replace it when a malfunction or leak is found.

### Brake disc inspection (5-14)

1. Remove wheel (see 3F-4).
2. Inspect the disc surface for scratches in the wearing area. Scratches are normal; the disc is not defective unless they are seriously deep.
3. If there are deep scratches all over the disc surface, replace the disc (5-29).
4. When only one side is scratched, polish and correct that side without exceeding the servicing limit.

| Brake disc thickness | Standard | Servicing limit |
|------|----------|---------------|
| Front | 20 mm | 18 mm |
| Rear | 10 mm | 9 mm |

5. Measure disc deflection with a dial gauge fixed to the housing, measuring tip touching the disc; take readings at two points, at the border and at the centre of the disc. **Limit: 0.15 mm.** When measuring, check for looseness at the wheel bearing.
6. Install wheel (see 3F-4).

### Pad inspection (5-14)

Inspect pad thickness periodically per section 0B (0B-21) and every time a wheel is removed, looking through each end (or hole) of the caliper.

| Brake pad thickness | Standard | Servicing limit |
|------|----------|-----------------|
| Front | 15.30 mm | 8 mm |
| Rear | 15.60 mm | 8.2 mm |

### Parking brake inspection and adjustment (5-15, 5-16)

Inspection:
1. Pull the parking brake lever slowly and check that maximum efficiency is reached at ratchet point 7.
2. Check that both rear wheels are firmly blocked.
3. If not at the specified ratchet point, adjust the parking brake cable.

Adjustment at the drum (5-15):
1. Using tensioning screw (1), bring the brake shoes out until they rub on the drum. Then unscrew the screw one turn to free the drum.
2. Adjust the parking brake cable at the drum fork (2) and fix it with the counter nut.

Adjustment at the lever (5-16):
3. Remove the right front seat (see 9-27).
4. Remove the sill protecting profiles of the front (3) and rear (4) doors on the right side.
5. Partly lift the front carpet to reach the cable tensioning mechanism at the parking brake lever.
6. Loosen or tighten the cable tensioning nut to obtain maximum efficiency at **point 7 of the ratchet**.
7. Refit all components in reverse order.

### Brake fluid replacement and circuit purging (bleeding) (5-17, 5-18)

CAUTION: Brake fluid damages paint. Wipe any spill immediately and clean the painted surface.

Fluid: DOT-4 (ref. 791002, 5-36). The manual does not specify a wheel order for replacing fluid or bleeding.

Fluid replacement (5-17):
1. Attach a vinyl tube (1) to the caliper bleed screw (2) of one of the four wheels, other end in an empty container.
2. Press the brake pedal a few times and, keeping it pressed, loosen bleed screw (2).
3. Keep the pedal pressed until the circuit loses pressure.
4. Fill tank (3) with new recommended fluid and keep it half full while the fluid is being replaced.
5. Remove fluid through the wheel bleed screw until new fluid comes out.
6. Do the same at the other wheels.
7. When the fluid has been replaced, purge the circuit.

Circuit purging (5-17, 5-18):
1. Fill tank (3) with new brake fluid and keep it half full while purging.
2. Attach a vinyl tube (1) to the caliper bleed screw (2) of one wheel, other end in a suitable container.
3. Press the brake pedal a few times and, keeping it pressed, loosen the bleed screw between one third and one full turn.
4. When fluid pressure is about nil, tighten bleed screw (2).
5. Repeat until air bubbles disappear.
6. When bubbles stop coming, press the brake pedal, keep it pressed and tighten bleed screw (2) moderately.
7. Fit the bleed screw protection cap (4).
8. Build pressure in the circuit and check for leaks.
9. Purge the remaining wheels.
10. Refill the tank with new recommended fluid to the MAX level.
11. Check whether the pedal feels soft; if so, repeat the purging procedure.

Notes (5-18): Do not reuse the replaced fluid or the fluid used during purging. Always use new recommended brake fluid.

### Master cylinder purging (5-19)

1. Fill brake fluid tank (1) with new recommended fluid and wait at least one minute.
2. Disconnect pipe (2) from the primary side (rear wheels).
3. Press the brake pedal slowly.
4. Block the hole with a finger and release the pedal gradually, keeping the hole closed for about five seconds before pressing the pedal again.
5. Repeat until fluid comes out through the hole.
6. Repeat the procedure at least three more times and connect pipe (2).
7. Disconnect pipes (3) and (4) from the secondary side (front wheels).
8. With the holes blocked with the fingers, purge as described in step 4.
9. When finished, reconnect both pipes (pipe unions to master cylinder: 14–18 Nm, 5-31).
10. Purge the brake system (5-17).

### Vacuum circuit checking (5-20, 5-21)

Figure items: 1 vacuum pump (depressor), 2 vacuum hose, 3 brake booster, 4 vacuum tank.

1. Road test and verify that brake assistance is sufficient.
2. If not, disconnect hose (2) from the brake booster (3) connection and fit a vacuum gauge in series at point (A).
3. With engine at 1000 rpm, check that the vacuum reading is near **850 mbar**.

   Otherwise check for: leaks in vacuum hose (2); blockage of the vacuum pump outlet (1) or pump failure; leaks in the brake booster (3); leaks in the vacuum tank (4).

Locating leaks and faults:
4. Connect a vacuum gauge directly to the vacuum pump and check as in step 3.
5. If the reading is not correct, the vacuum pump is faulty. If it is correct:
   - Connect vacuum hose (2) to the pump (1).
   - Disconnect hose (2) from the brake booster (3) and fit the vacuum gauge at the free end.
   - Check as in step 3.
6. If the reading is right, the pump (1), vacuum tank (4) and hose (2) are sound and the brake booster (3) is faulty. If the reading is not right:
   - Disconnect hose (2) from tank (4) and plug the hose.
   - Check as in step 3.
7. If the reading is now right, the tank is faulty; otherwise the hose is faulty.
8. After replacing the faulty component, check the circuit again; if the reading is still not right, the brake booster is faulty too.

Practical booster check (5-21): with engine off, press the brake pedal lightly until initial resistance is felt. Holding the pedal there, start the engine; with the same foot pressure the pedal should go down progressively. If not, the brake booster is faulty.

---

## Repair Procedures

### Brake pipes and hoses replacement (5-22)

1. Place vehicle on suitable working ground.
2. Clean dirt at the ends of the pipes, hoses and surroundings.
3. Remove pipes or hoses, plugging the openings to lose as little fluid as possible. (Brake fluid damages paint.)
4. Install new pipes or hose, noting:
   - Fit clips and braces correctly.
   - The hose must not be twisted or trapped.
   - The hose must not touch other parts that could chafe it.
   - Check hoses and pipes at full steering lock, right and left. If there is any contact, correct it.
   - Keep an adequate fluid level in the tank.
5. Purge the braking system (5-17).

Torques (5-35): hose to caliper 20–25 Nm; pipe unions to master cylinder and to LSPV 14–18 Nm.

### Parking brake lever replacement (5-23)

1. Remove the lower profile of the right door and the central profile, and partly lift the floor carpet to reach the parking brake lever.
2. Disconnect the electrical connector from the parking brake switch.
3. Remove the counter nut of the parking brake cable.
4. Remove the lever fixing screws.
5. Remove the pin fixing the cable to the lever.
6. Fit a new lever.
7. Refit the other components in reverse order.
8. Adjust the parking brake (5-15).

### Parking brake cable replacement (5-23)

1. As above, lift the floor carpet to reach the lever and disconnect the cable.
2. From underneath, remove the retention clip and the pin fixing the cable to the cam.
3. Fit a new cable.
4. Refit components in reverse order.
5. Adjust the parking brake (5-15).

### Parking brake shoes and drum (5-25)

See Service Manual 7D-9.

### Pad replacement (5-24)

1. Loosen wheel nuts.
2. Lift the vehicle and remove the wheel.
3. Remove the brake caliper fixing screws (1) from the support (2) and pull the caliper away without straining the hose.
4. Replace pads (3) with new ones (axle sets only, 5-4).
5. Fit the caliper to the support (2) and tighten the screws: **3.1–3.5 Kg-m (31–35 Nm)**.
6. Fit the wheel and its nuts.
7. Lower the vehicle and tighten the wheel nuts in the sequence shown in the figure on 5-24: **11–17 Kg-m (110–170 Nm)**.

### Brake caliper replacement (5-25)

1. Remove wheel.
2. Fit a Girling clamp (A) ref. 181661 on the brake hose (1) to stop fluid loss.
3. Disconnect the hose from the caliper.
4. Remove screws (2) fixing the caliper to the support and take it off.
5. Replace brake pads if necessary.
6. Fit the new caliper; fixing screws: **3.1–3.5 Kg-m (31–35 Nm)**.
7. Fit the brake hose to the caliper: **2–2.5 Kg-m (20–25 Nm)**; remove the Girling clamp.
8. Purge the brake system (5-17) and check for leaks.
9. Install wheel (see 3F-4) and road test the brakes.

### Brake caliper repair (5-26 to 5-28)

Removal: remove wheel (3F-4) and caliper (5-25).

Disassembly (5-26):
1. Place a rag cushion in front of the pistons so they are not damaged.
2. Remove the pistons with compressed air at moderate pressure. Keep hands clear of the pistons; they can come out suddenly.
3. Remove the dust cover.
4. Remove the seals (1) using a thin blade such as a feeler gauge, taking care not to damage the cylinders.

Inspection (5-27):
5. Check dust covers for breaks, cracks or damage; replace if necessary.
6. Check seals for deformation, wear, decomposition. Excessive pad wear can be caused by faulty piston return; in that case change the seals.
7. Check cylinders and pistons for wear, scratches, corrosion; replace if necessary.
8. Make sure the bleed passage is not blocked.

To wash metallic parts, use hot water with neutral detergent.

Assembly (5-28):
9. Lubricate cylinders, pistons and seals with new brake fluid.
10. Fit the seals in the cylinders so they are fully seated in their grooves.
11. Fit the dust covers on the pistons, correctly positioned as shown in the figure on 5-28.
12. Fit the pistons in their cylinders and locate the dust cover clip in the cylinder's internal groove.
13. Push the pistons fully in, making sure the dust cover clip is seated in the piston groove.

Installation:
14. Reverse of removal, with the specified torques (5-25).

### Brake disc replacement (5-29, 5-30)

Removal (5-29):
1. Remove wheel (see 3F-4).
2. Disconnect brake caliper (1) from its support and remove support (2).
   - Do not operate the brake pedal until the caliper has been fully installed.
   - Do not let the caliper hang from the brake hose.
3. Fix a dial gauge to the axle housing with the measuring tip about 2 mm from the outer edge of the disc.
4. Rotate the disc and check deflection: **maximum 0.15 mm**.
5. If higher, machine the disc without exceeding the service limit.
6. Remove driving flange (3).
7. Loosen screws (4) joining brake disc to hub.
8. Take off the brake disc and hub assembly (see 4A-13). (Manual wording: "Strake brake disc and hub assembly"; 4A-13 is the hub removal/adjustment procedure.)
9. Draw an aligning mark (A) on disc and hub and separate them.

Inspection (5-30):
1. Check the friction surface for deep scratches. If present, machine that face without exceeding the service limit (front 20 mm standard / 18 mm limit; rear 10 mm standard / 9 mm limit). If the limit would have to be exceeded to get a good surface, replace the disc.
2. If cracks or signs of cracking are found, replace the disc.

Installation (5-30):
1. Align marks (A) and fix the disc to the hub: **3.5 Kg-m (35 Nm)**.
2. Install the hub and adjust it (see 4A-13).
3. Install caliper support (2) and caliper (1):
   - Screws fixing brake caliper support: **6.5–7.5 Kg-m (65–75 Nm)**
   - Screws fixing brake caliper: **3.1–3.5 Kg-m (31–35 Nm)**

### Master cylinder replacement (5-31)

The master cylinder cannot be repaired. If abnormal behaviour or leaks are found, replace the assembly.

1. Disconnect the three brake pipes (2) from the master cylinder and plug them. (Brake fluid damages paint.)
2. Remove the nuts fixing the cylinder and take it away.
3. Clean the mating area and fit a new master cylinder; nuts: **1–1.6 Kg-m (10–16 Nm)**.
4. Carry out master cylinder purging (5-19).
5. Connect the brake pipes (2); unions: **1.4–1.8 Kg-m (14–18 Nm)**. Purge the circuit (5-17).

### Vacuum pump replacement (5-32)

See Service Manual 6A-65.

### Brake booster replacement (5-32)

The brake booster ("lung") cannot be repaired; replace the whole unit when faulty.

Removal:
1. Remove the brake fluid from the tank with a syringe or similar, disconnect the three brake pipes (2), remove the nuts connecting master cylinder (1) to the booster and withdraw the master cylinder with the tank.
2. Disconnect the vacuum pipe from the booster (3).
3. Remove rubber caps (4) from the brake pedal support and disconnect fork (5).
4. Remove nuts (6) fixing the booster to the pedal support and withdraw booster (3).

Installation:
1. On the new booster, set fork distance (B) with fork (5) and lock it with its locknut. The distance must match the removed booster: **147.5 mm** (tolerance printed as ±0,05 on 5-32, ±0.5 on 5-12 and 5-35).
2. Continue in reverse order of removal.

Torques (5-32):
- Booster to support: 1–1.6 Kg-m (10–16 Nm) (5-35 table: 11–13 Nm, see note 1)
- Brake pipe unions: 1.4–1.8 Kg-m (14–18 Nm)

Then purge the master cylinder (5-19) and the circuit (5-17), as for master cylinder replacement (5-31).

### LSPV removal, installation and adjustment (5-33, 5-34)

Removal (5-33):
1. Clean around the brake fluid tank cap and remove the fluid with a syringe or similar.
2. Place the vehicle on suitable working ground.
3. Disconnect the brake pipes from the LSPV (1).
4. Remove screws (2) fixing the LSPV (1) and the support (4).
5. Withdraw the LSPV assembly (1), spring (3) and its support (4).
6. Disconnect spring (3) from the LSPV lever.

CAUTION (5-33):
- Do not loosen or tighten the screws/nuts of the LSPV assembly indicated in the figure on 5-33.
- The LSPV must not be disassembled; replace it if defective.

Installation (5-33, 5-34):
1. Reverse of removal. Apply Grease AGUILA 95 (ref. 790999) to the upper and lower connections (5) of spring (3).

   Torques (5-34):
   - Screws fixing LSPV valve: 1.8–2.8 Kg-m (18–28 Nm)
   - Fixing screws of support: 1.8–2.8 Kg-m (18–28 Nm)
   - Purger (LSPV bleed screw): 1–1.3 Kg-m (10–13 Nm)
   - Brake pipe unions: 1.4–1.8 Kg-m (14–18 Nm)
2. Fill the tank with the recommended fluid and purge the brake system (5-17). Make sure to purge air at the LSPV purger as well.
3. After purging, check that the LSPV is properly installed and adjusted.

Adjustment (5-34):

Conditions before adjusting or inspecting:
- Fuel tank full.
- Spare wheel, tools, jack and its crank on the vehicle.
- No other load on the vehicle.

1. Place the vehicle on level ground.
2. Push the LSPV lever with a finger until it contacts the screw and measure length (L) of the coil spring (3): **150 ±1 mm**.
3. If different, adjust length (L) by turning the eccentric head of screw (5), then tighten nut (6): **1.8–2.8 Kg-m (18–28 Nm)**.

Check that the LSPV body and brake pipes are free from fluid leakage; replace defective parts.
