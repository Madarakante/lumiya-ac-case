# LUMIYA AC Enclosure

A two-part 3D-printable enclosure for the **LUMIYA AC light controller** PCB, modelled in **FreeCAD**.

## Files

| File | Description |
| --- | --- |
| `lumiyaACcase.FCStd` | FreeCAD document — enclosure + PCB assembly |

## What's inside

- `topCase` — the lid, with openings over the PIR dome and the light sensor
- `bottomCase` — the tray, with a cut-out for the mains terminal block
- `LUMIYA_AC_1` — the PCB STEP import plus the component models placed on it
  (HLK-PM01, terminal block, triac, optotriac, pots, caps, resistors, headers)

## Dimensions

| Part | Size |
| --- | --- |
| Assembled case | ≈ **72 × 44 × 47 mm** |
| Top case | ≈ 70 × 42 × 25 mm |
| Bottom case | ≈ 72 × 44 × 22 mm |
| PCB inside | ≈ 65 × 38 × 1.6 mm |

Corner fillets are 3 mm, and the lid registers into the tray on a small step.

## Notes

This was a first attempt at FreeCAD, so the document is built the simple way: a part-design body per shell and the PCB brought in as STEP. The top shell is coloured semi-transparent instead of using an exploded view — same visibility of the internals, one less menu to learn. An exploded view is on the list for a future revision.

Open the file in FreeCAD 1.x (or later) to inspect or edit it.
