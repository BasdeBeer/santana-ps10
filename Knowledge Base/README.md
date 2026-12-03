# Santana PS10 Knowledge Base

Markdown extracts from the manuals of a 2006 Santana PS10 station wagon (VIN VSFPSW20V00102375, NL plate 24-BX-HS): common rail 2.8 turbo diesel (engine plate 8140.43P; the Service Manual calls it 8140.43S), ZF gearbox, part-time 4WD.

## Status

- The content was extracted from the manuals in `Manuals/` and audited against them in December 2026.
- The PDFs remain the source of truth. For first-time safety-critical work, open the cited manual page.
- The Training Manual is a scan without a text layer; values from it were read from page images.
- Where the manuals contradict themselves or each other, the files show both values.
- The Service Manual and Owner's Manual describe the earlier LT-85 gearbox and contain no ZF service data. Gearbox content in `03-Transmission/` is LT-85 content and is labelled as such.
- There is no OBD-II socket. Faults are read as blink codes; there is a round Iveco diagnostic connector.
- Files in `Owner/`, `00-Vehicle-Profile/` and `maintenance-history.md` hold owner-supplied data, not manual content.

## Folders

| Folder | Contents |
|---|---|
| `00-Master-Index/` | `master-index.md` (which file covers what), `quick-reference-specs.md`, `part-number-crossref.md`, `pdf-page-index.md` (printed page to PDF page) |
| `00-Vehicle-Profile/` | Identity and configuration of this vehicle |
| `01-Maintenance-and-Lubrication/` | Service Manual Section 0B, Training Manual schedules, this vehicle's service history |
| `02-Engine/` | General info, engine repair, cooling, lubrication, fuel system, exhaust and turbocharger |
| `03-Transmission/` | LT-85 gearbox (not fitted), clutch, transfer box, differentials |
| `04-Steering-Suspension-Wheels/` | Service Manual Section 3 |
| `05-Brakes/` | Service Manual Section 5, rear disc replacement page |
| `06-Propeller-Shafts/` | Service Manual Section 4: front and rear axles, propeller shafts |
| `07-Body/` | Heater and ventilation, bumpers and bonnet, body service |
| `08-Electrical/` | Fuses, bulbs, harness layout, EDC blink codes, wiring diagram page list |
| `09-Parts-Catalogue/` | Figure index and extracted parts lists (engine, ZF figures, 1st REM body and electrical) |
| `10-Technical-Data/` | Service Manual Section 10 and Owner's Manual specifications |
| `11-Owner-Guide/` | Owner's Manual sections 0 to 11 |
| `12-Troubleshooting/` | Pointer list from problem area to file |
| `Owner/` | Oil in use, parts sourcing preference |

## Source documents (`Manuals/`)

| Manual | File | PDF pages |
|---|---|---|
| Service Manual | `Service Manual PS10.pdf` | 627 |
| Parts Catalogue (basic catalogue, 1st REM supplement, pick-up supplement, ZF plates, bulletin) | `002  ZF equipped Parts catalogue (updated parts info).pdf` | 283 |
| Owner's Manual 791160-2L (English, then French) | `004   Owner's manual 791160-2L (English-French).pdf` | 241 |
| Training Manual (Technical Training Seminar PS10 EIII, scanned) | `Santana Training Manual.pdf` | 274 |
| Rear brake disc page (Service Manual 5-29 with a previous owner's notes) | `Rear Brakes 5-29.pdf` | 1 |

Files cite the manual's printed page notation (e.g. 0B-2, 6A-28). `00-Master-Index/pdf-page-index.md` converts it to PDF page numbers. Diagrams and exploded views are not reproduced; open the PDF.
