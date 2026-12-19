# PC case v2 (ATX): extrusion + sheet metal

A full-tower ATX case built from a 2020 aluminium extrusion frame and laser-cut, bent 1.0 mm steel.
Designed in SolidCraft, 2026-12-18.

## Key numbers

| | |
|---|---|
| Frame | 320 W × 500 D × 580 H mm (2020 extrusion) |
| Outside, incl. glass and feet | 335 W × 503 D × 585 H mm (measured from the model) |
| Motherboard | ATX (standard standoff positions, ATX 2.2 spec) |
| Front | 4 × 140 mm fans in a 2×2 grid |
| Rear | 2 × 140 mm fans, stacked |
| Top | 3 × 140 mm fans or a 420 mm radiator (up to 460 mm long, push-pull fits) |
| GPU length | up to about 450 mm (to the front fans) |
| CPU cooler height | up to about 170 mm |
| PSU | ATX, under the shroud, about 280 mm long max (to the HDD cage) |
| Drives | 2 × 3.5" HDD (cage under the shroud), 2 × 2.5" SSD (back of the tray) |
| Front I/O | keystone plate: 2 × USB-A 3.0, 1 × USB-C, 1 × 3.5 mm audio, 16 mm power button |
| Dust filters | magnetic: top, front (inside), bottom PSU intake |
| Sheet metal | cold-rolled steel 1.0 mm, inside bend radius 1.0 mm, K-factor 0.44 |

## Folders

- `model/`: `pc-case-v2.step` (any CAD program), `pc-case-v2.3mf`, `pc-case-v2.sc` (SolidCraft, editable)
- `dxf/`: one flat pattern per sheet part, ready for laser cutting.
  Layers: `CUT` (outline and holes), `PERFORATION` (hex mesh, cut it too), `BEND_UP` / `BEND_DOWN` (bend lines, do not cut),
  `BEND_NOTES`, `HARDWARE` (where the press-in nuts and standoffs go).
- `bend-tables/`: one CSV per part with every bend's direction, angle, radius and allowance.
- `drawings/`: `pc-case-v2-drawings.pdf` (13 sheets: assembly views + one sheet per part, PCC-V2-01…12), the same sheets as PNG, and the SolidCraft drawing file.
- `drawings/flat-patterns/`: `pc-case-v2-flat-patterns-dimensioned.pdf`, one measured sheet per flat part plus the glass and the I/O plate (PCC-V2-F01…F14): overall flat size, bend-line positions, and a table with the position and size of every cut-out, all from one datum corner. Use these to check parts when they arrive and to order the glass.
- `renders/`: the model from every side, top and bottom, an interior view and two exploded views.
- `BOM.csv`: the full parts list (extrusion cut list, sheet parts, hardware).

## Ordering the parts

1. **Extrusion:** 2020 profile (slot 6), cut square: 4 × 565 mm, 4 × 460 mm, 4 × 280 mm.
   Many suppliers cut to length; otherwise a mitre saw with a non-ferrous blade works.
2. **Sheet metal:** upload the 12 sheet-part DXFs to a laser-cut-and-bend service, choose 1.0 mm cold-rolled steel
   (or 1.0–1.2 mm aluminium, but then check their bend radius), and give the bend table for the parts that bend.
   Ask them to fit the PEM hardware on the `HARDWARE` layer (most services offer this):
   12 × CLS-M4, 11 × CLS-M3, 9 × SO-M3-6.
   Ask for powder coat (matte black) after hardware insertion, or paint yourself.
3. **Glass:** 4 mm tempered, 575 × 500 mm, R10 corners, 4 × Ø8 mm holes (positions on sheet PCC-V2-F13).
   Holes must be drilled before tempering, so order it from a glass shop.
4. **Front I/O plate:** `dxf/pc-case-IOPlate.dxf`, 1.5 mm aluminium 5052, flat (sheet F14). Same laser service.
5. **Hardware:** see `BOM.csv`.

## Assembly order

1. Build the bottom rectangle (2 × 460 + 2 × 280) with corner brackets, add the 4 posts, then the top rectangle. Check it's square (diagonals equal).
2. Slide T-nuts into the slots before closing each rail; it's much easier than drop-in nuts later.
3. Floor → rear panel (with slot ledge already screwed on) → motherboard tray → front fan bracket → top bracket.
4. Shroud with the HDD cage walls, then the SSDs on the back of the tray.
5. Front I/O: snap the 4 keystones and the button into the I/O plate, screw the plate onto its 4 standoffs on the top bracket, run the header cables down to the motherboard.
6. Install the hardware (PSU, motherboard, GPU, fans/radiator). Strap cables through the tie slots on the back of the tray.
7. Skins last: front, right and top with M5 thumbscrews; glass on its 4 standoffs on the left. Then the magnetic filters (front inside the front skin before fitting it, top on the top skin, bottom under the floor).

## Hemmed skins

The front, right and top skins have all four edges folded back into a closed 180° hem with a 16 mm leg, on the inside face.
The hem makes the 1.0 mm panels stiff and removes the sharp cut edge. The hem legs rest on the extrusion,
so each skin sits 1 mm off the frame, and the thumbscrew holes go through both layers of the hem.
Bends B1–B4 in those parts' bend tables are the hems; ask the service for closed (flattened) hems.
The corners are notched in the flat pattern so the hems don't overlap.

## Front I/O (keystone)

Instead of a brand-specific front-panel module, the I/O uses standard keystone jacks, which snap into a 14.9 × 19.2 mm cut-out.
The 118 × 48 mm aluminium plate (F14) holds 2 × USB-A 3.0, USB-C and 3.5 mm audio keystones plus a 16 mm push button.
It sits on 4 × 16 mm standoffs on the top bracket, flush under a 110 × 28 mm window in the top skin, so the top skin comes off without touching it.
Keystones are swappable: change the ports without changing any metal. Keystones need a 1.5 mm panel to latch; check that yours suit 1.5 mm.

## Dust filters

Magnetic filter mesh cut to size (steel parts hold it): top 162 × 468 mm on the top skin, front 274 × 308 mm on the inside of the front skin, bottom 130 × 114 mm under the floor's PSU intake. All R6 corners.

## Cable management

The motherboard tray has 14 tie slots (3 × 8 mm, in 7 pairs) next to the pass-throughs and along the back, for Velcro straps or zip ties.
Fit rubber U-channel edge trim on the pass-through and CPU cut-out edges to protect cables.

## Check before you order

- **Top radiator mount is offset:** the 3 × 140 mm mount sits 55 mm toward the glass side and 12 mm rearward, so a radiator hangs beside the motherboard instead of over it. A 420 mm radiator (up to 460 mm long, 30 mm thick) with fans in push-pull clears the RAM and VRM by about 57 mm sideways and clears the front and rear fans. Both top-bracket lips fold up, between the bracket and the top skin.
- **Expansion slot ledge:** check against a real card and bracket before ordering; the slot spacing comes from the ATX spec, the ledge height is my estimate.
- **HDD screw holes:** positions are standard 3.5" side holes but not checked against a real drive.
- **Keystones:** check the ones you buy suit a 1.5 mm panel, and that the header cables reach (about 50 cm).
- **Nothing is tool-less:** panels use thumbscrews, not clips or ball studs.
- **The DXFs are the cutting reference:** the measured sheets are for checking parts; if a sheet and a DXF ever disagree, the DXF wins.
- **Perforation holes are not drawn on the measured sheets** (there are up to 1,822 per part); their count, size and pitch are in the sheet notes and the holes themselves are in the DXFs.

## Sources

- ATX specification 2.2: https://xdevs.com/doc/_PC_HW/Form_factors/atx2_2.pdf
- ATX12V power supply design guide 2.2: https://xdevs.com/doc/xDevs.com/Neutron/pdf/ATX12V_PSDG_2_2_public_br2.pdf
- Keystone cut-out size (14.9 × 19.2 mm): https://www.delock.de/infothek/Keystone_Modulabmessungen/keystone_kompatibilitaet_e.html

## License

© 2026 AverageCodeNerd. Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You can use, change, build and sell from this design as long as you credit AverageCodeNerd, link to the license and say if you made changes. Full text in `LICENSE`.
