# LUMIYA AC Enclosure

> A two-part box for the LUMIYA AC board. The lid carries the openings for the PIR dome and the light sensor; the tray holds the mains terminal block. The PCB and every component on it are modelled inside, so the fit is checked in 3D rather than on paper.

`PROJ-15 · CAD · 2026`

**Tags:** `CAD`

![LUMIYA AC Enclosure](images/lumi-ya-ac-case-top.png)

- **Type:** Enclosure
- **Size:** ≈ 72 × 44 × 47 mm
- **Parts:** Lid + tray
- **Tool:** FreeCAD
- **Status:** Modelled

## What it is

A closed box for the AC light controller, sized around the board rather than the other way round. The PCB came in as a STEP import, the tall parts — the HLK-PM01 module, the triac, the two pots — were placed on it, and the two shells were drawn to clear them.

> // this was my first FreeCAD model. I hadn't worked out the exploded-view feature yet, so the lid is left semi-transparent instead — you can see the board and the parts sitting in it without moving anything.

## The two halves

The lid is 70 × 42 × 25 mm with 3 mm corner fillets and a 1 mm step so it registers into the tray. The tray is slightly larger at 72 × 44 × 22 mm and takes the terminal block on its mains side. Assembled, the case is about 47 mm tall.

![Rear view of the enclosure, showing the terminal block and the openings in the lid](images/lumi-ya-ac-case-rear.png)

*FIG 1: Rear. The terminal block sits on the tray; the lid openings line up over the sensors.*

## Looking inside

From the top you can see the whole board through the lid: the mains module on the left, the trimpots and the PIR in the middle, and the triac and optotriac on the right. The posts inside the lid land on the board's mounting holes.

![Top view of the enclosure with the PCB visible through the lid](images/lumi-ya-ac-case-top.png)

*FIG 2: Top, with the lid transparent.*

![Bottom view of the enclosure tray](images/lumi-ya-ac-case-bottom.png)

*FIG 3: Underside of the tray.*

## The files

The FreeCAD document is on GitHub — one file, with the enclosure and the board assembly in it. Open it in FreeCAD to inspect or change the walls.

## Specifications

**Enclosure**
- **Assembled:** 72 × 44 × 47 mm
- **Lid:** 70 × 42 × 25 mm
- **Tray:** 72 × 44 × 22 mm
- **Fillets:** R3 corners

**Inside**
- **PCB:** 63 × 38 mm
- **Components:** Modelled
- **CAD:** FreeCAD

**Related**
- [LUMIYA AC board](https://github.com/Madarakante/LUMIYA_AC)
- [DC enclosure](https://github.com/Madarakante/lumiya-dc-case)

## Files
| File | Description |
| --- | --- |
| `.gitignore` | Git ignore rules |
| `lumiyaACcase.FCStd` | FreeCAD document |
| `README.md` | This file |

---

*Source files for this project. The files in this repository are the source of truth — open them in the tool listed above to inspect or edit the design.*
