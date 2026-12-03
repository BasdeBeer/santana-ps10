# Santana PS10 Knowledge Base Project

## Vehicle
This project contains documentation for a **2006 Santana PS10** station wagon, Type 2.
- **VIN:** VSFPSW20V00102375
- **Registration (NL):** 24-BX-HS, first registered 18-03-2006
- **Engine:** Iveco 2.8 turbo diesel, common rail, Bosch EDC MS 6.3, Euro III. The engine plate reads 8140.43P; the Service Manual calls the common rail engine 8140.43S and the mechanical injection engine 8140.43C.
- **Turbocharger:** Mitsubishi TD04L (49377-07000, Iveco 500372214). The TF0 HM 13 T-6 belongs to the mechanical injection engine.
- **Gearbox:** ZF manual. The Parts Catalogue applies ZF figures from chassis ...101808.
- **Transfer:** Part-time 4WD
- **Odometer and service history:** `Knowledge Base/01-Maintenance-and-Lubrication/maintenance-history.md` (126,553 km on 17-10-2026)

## Project Structure
- `/Manuals/` - Original PDF manuals (do not modify). These are the **source of truth**.
- `/Knowledge Base/` - Markdown extracts organized by vehicle system
- `/Projects/` - Active projects
- `/Verzekering/` - Insurance documents (Dutch, not in git)

## How to Answer Questions - CRITICAL

**The number one rule: never guess or hallucinate specifications, part numbers, torque values, or procedures.**

### Lookup Files (use FIRST)
`/Knowledge Base/00-Master-Index/` contains four lookup files:

| File | Use when... |
|------|-------------|
| `master-index.md` | You need to find which KB file covers a topic. Navigation only, no spec values |
| `quick-reference-specs.md` | Torque values, fluids and capacities, intervals, clearances, pressures, electrical values, dimensions, weights |
| `part-number-crossref.md` | Part numbers from the Parts Catalogue, tools and service materials |
| `pdf-page-index.md` | You need to open the original PDF: maps manual sections to printed page and PDF page |

### Lookup Flow
1. **Check the lookup files first.** `quick-reference-specs.md` or `part-number-crossref.md` often has the answer in one read.
2. **If more detail is needed,** use `master-index.md` to find the right KB file, then read that file.
3. **If the KB doesn't cover it,** use `pdf-page-index.md` to jump to the PDF page.
4. **Web search** only for topics not in the manuals (aftermarket parts, community fixes, cross-references).
5. **General knowledge** from training data can frame answers, but label it as such.

### Reading the PDFs
- Service Manual, Parts Catalogue and Owner's Manual have a text layer. `pdftotext -layout` works, but it misaligns table columns.
- **For any value that comes from a table, render the page (`pdftoppm -r 110 -f N -l N -png`) and read it visually.**
- The Training Manual and `Rear Brakes 5-29.pdf` are scans with no text layer; render pages to read them.
- The manuals write ranges with "÷" (110 ÷ 170 Nm means 110 to 170 Nm). It is not a tolerance.

### Source Attribution
- Only cite sources for safety-critical info (torque you'll tighten to, parts you'll order, procedures you'll follow).
- For general/conversational questions, skip the per-fact attribution. Keep answers direct.
- If you cannot verify something: say so clearly.

## Source PDFs

| Manual | File | Size | Key Content |
|--------|------|------|-------------|
| Service Manual | `Service Manual PS10.pdf` | 627pg | Workshop procedures, torque specs, diagnostics, electrical diagrams |
| Parts Catalogue | `002  ZF equipped Parts catalogue (updated parts info).pdf` | 283pg | Part numbers, exploded diagrams |
| Owner's Manual | `004   Owner's manual 791160-2L (English-French).pdf` | 241pg | Driver info, specs, fuses, warning lights |
| Training Manual | `Santana Training Manual.pdf` | 274pg, scanned | Dealer seminar, largely a condensed Service Manual |
| Rear Brakes | `Rear Brakes 5-29.pdf` | 1pg, scanned | Service Manual page 5-29 with a previous owner's notes |

## Important Notes
- **ZF and LT-85 are two different gearboxes.** This vehicle has the ZF. The Service Manual and Owner's Manual describe the earlier LT-85 and contain no ZF service data: no oil grade, capacity, ratios or torques. Treat gearbox, clutch release and transfer box values from the manuals as LT-85 values that are not confirmed for this vehicle, and say so when answering.
- Parts Catalogue: figures marked "BOITE LT85" do not apply. The ZF figures are 41A, 43A, 45B, 79A and the Spanish ZF plates near the end. Updated "1st REM" figures at the front of the PDF take precedence over the original figures.
- The Parts Catalogue prints one part number per item and does not identify Iveco, Bosch or ZF equivalents. OEM cross-references come from the vehicle itself or the web and must be labelled as such.
- **The manuals contradict themselves in places** (for example gearbox oil GL-4 vs GL-5, towing limits, wastegate pressures, some torques). The KB files show both values with pages. Do not pick one silently.
- There is no OBD-II socket. Fault codes are read as blink codes with the diagnosis button (Service Manual 6C-45, 6C-46). There is a round Iveco diagnostic connector; see `Projects/Cruise Control Retrofit/fallback-options.md`.
- The manuals give no tyre pressures; they refer to the label at the driver's door.
- Wiring diagrams cannot be represented in markdown. Use `Knowledge Base/08-Electrical/Wiring-Diagrams/wiring-diagrams-index.md` to find the PDF page.
- The KB was audited against the PDFs in December 2026 after an earlier AI-generated extraction turned out to contain invented and wrong content. Trust KB values for routine lookups; for first-time safety-critical work, or if a value looks odd, check the PDF page.

## Maintenance Context
The Service Manual schedule (0B-2) runs to 120,000 km and then repeats at the same intervals. Service history, what is due next and the fuel log summary are in `maintenance-history.md`. The owner drives under 15,000 km a year, so the 12-month engine oil rule applies.

## Working Preferences

### No Hallucination (reinforces the #1 rule above)
Never guess specifications, part numbers, torque values, or repair procedures. The owner works on this vehicle themselves; incorrect values could cause real damage. Layer answers with clearly labeled sources: (1) general knowledge about the platform, (2) Knowledge Base extracts, (3) verified from original PDF pages, (4) web search. If something cannot be verified, say so explicitly. Always offer to check the original PDF when the user needs certainty.

### Part Number Cross-Referencing
Santana catalog numbers often differ from the underlying Iveco, Bosch, or other OEM part numbers for the same component. When looking up parts, search by both Santana and OEM numbers. When presenting part information, show both numbers where available and say where the OEM number comes from.

### Sourcing
EU vendors only. See `Knowledge Base/Owner/sourcing-preferences.md`.

## Active Projects

Check `Projects/*/README.md` for current project state. Active projects:
- **Cruise Control Retrofit** - `Projects/Cruise Control Retrofit/` (blocked by speedometer fix)
- **Turbo Investigation** - `Projects/Turbo Investigation/` (wastegate flutter after freeing)
- **Speedometer Issue** - `Projects/Speedometer Issue/` (heat-related drift, blocks cruise control)

## Where Context Lives

| Location | Contains |
|----------|----------|
| This file (`CLAUDE.md`) | Behavioral rules, vehicle identity, lookup instructions |
| `Projects/*/README.md` | Active project state, decisions, next steps |
| `Knowledge Base/Owner/` | Owner-specific data (oil choice, sourcing preferences) |
| `Knowledge Base/01-Maintenance-and-Lubrication/maintenance-history.md` | Service log, upcoming work, fuel log summary |
| `Knowledge Base/` | Vehicle technical data extracted from manuals |
| `Manuals/` | Original source PDFs (source of truth) |
