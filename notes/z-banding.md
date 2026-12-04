# Z-Banding (FDM 3D Printing) — Reference Note

**Version:** v1 — 12-04-2026
**Status:** Reviewed. Compiled from general sources; the original iiidmax.com article could not be fetched (domain blocked), so nothing here is iiidmax-specific.

## Definition
Repeating horizontal ridges ("ribbing") on the outer walls of FDM prints.
Not to be confused with **ringing/ghosting**: wavy ripples after corners, caused by vibration.

## Diagnosis
| Pattern | Likely cause |
|---|---|
| Regular spacing (often = lead-screw pitch, e.g. 2 mm or 8 mm) | Mechanical Z-axis |
| Irregular spacing | Temperature or extrusion fluctuation |

## Causes → Fixes
1. **Bent lead screw** → roll on flat surface; replace if it wobbles.
2. **Loose coupler / eccentric nuts / belts** → tighten; square the gantry.
3. **Dirty or dry Z hardware** → clean and lubricate lead screw and rods.
4. **Hotend temp swings** → run PID autotune (Marlin: `M303 E0 S<temp> C8`, then `M500`).
5. **Inconsistent extrusion** → clean/replace nozzle; calibrate flow/e-steps.
6. **Layer height not a multiple of full-step Z distance** → use "magic numbers" (e.g. multiples of 0.04 mm on common 8 mm-lead / 1.8° setups).
7. **Post-processing** → sand, then smooth/fill.

## Review notes (12-04-2026)
- Items 1–5, 7 confirmed across sources below.
- Items 4 (G-code) and 6 added from general knowledge; not in the searched sources — verify for your printer/firmware.

## Sources
- https://www.tomshardware.com/how-to/fix-z-banding-in-3d-printing
- https://www.wevolver.com/article/z-banding-rooting-out-the-cause-and-fixing-the-3d-printing-defect
- https://www.flashforge.com/blogs/news/z-banding-in-3d-printing
- https://store.anycubic.com/blogs/3d-printing-guides/fix-z-banding-wobble
- https://all3dp.com/2/3d-printer-z-banding/
- https://www.obico.io/blog/fixing-z-banding-wobble-a-comprehensive-guide/

## Changelog
- **v1 — 12-04-2026:** Initial note.
