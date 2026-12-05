# Drawer boxes: report, price and order them from KCut (2026-12-05, design: nothing built)

Alex (2026-12-05): drawer boxes are modelled with a material so the shop *could* make them, but they are
usually ordered from SVW Woodcrafters. KCut should report them as drawers to order and leave out their
materials, unless the shop is making them. It should match the boxes up with what was bought, and make a
drawer order easy to produce. The 11 E 84th boxes were the first made this way and are behind the current
models, but the design should handle them too.

## How drawers and trays work (Alex, 2026-12-05)
- The Tray model is the right component. It is **one component that switches between drawer and tray**.
- The only difference is the scoop cut in the front. Recent drawer boxes already carry the scoop settings.
- It only matters for ordering: **a box with a scoop is a tray, one without is a drawer** (SVW writes the scoop
  as "Handpull w/ HP-A" or HP-E).

## What the evidence shows

**11 E 84th** (`11 E 84_SHOPS - 8_6_26.skp`, KCut parts list from 2026-12-04's estimate run):
- 32 drawer boxes, made of 168 "Birch Solid" parts (sides, back, bottom, front; U drawer centers). That's
  the 161 board feet of birch in the estimate that was never bought: **those parts are the SVW boxes.**
- SVW billed 33 boxes (3 invoices: 24, 4 and 5 boxes, $4,795). The Google Sheet drawer order lists 35. It
  includes 2 unassembled walnut trays for cab 11 that aren't in the model.
- Sizes line up with the order sheet once the box's outside size is used (box front length + the two
  ½" sides). For example, cab 6 is 17.894 + 1 = 18 7/8 and cab 9/10 is 15 1/2, which the sheet also says.
- They differ in a few places. The trash boxes (cabs 8 and 16) are 13" tall in the model and 10" on the
  order. The cab 37 U drawer is 20" deep in the model and 18" on the order. Pull Style A fronts in cab 31
  run the full width, unlike the others.
- Slides are separate hardware parts (Blum Tandem), so they already list correctly.

**Old Gulph** (current production model, 2026-10-27): still lists its drawers as 93 Birch Solid parts. No
box is switched to "Report as Single Item". SVW's order confirmation for it has 17 boxes in 9 lines.

**SVW line data** (purchasing@ emails, `kole-prices/data/price_history.csv`): 480 drawer box lines and 11
special units. Each has height × width × depth, the options text (Trash cutouts, Handpull HP-A, Spice
Tray, Cutlery, Knife Block, ILTF…), the spec (joinery, side material, bottom) and the price per box. 11 E
84th has only invoices, so it has totals but no box lines. Plain ½" maple boxes follow a simple rule:
`price ≈ base + rate × side area + rate × bottom area`. Fitted per year, it is within a median 2–5% of
the real price (269 plain boxes; 153 more have options).

## What KCut already does (b6b1d3b04, 2026-11-03)
- Right-click › KCut › **Report as Single Item…**, per instance. The switch is the plugin attribute
  `kcut_item_material` on the instance, and the item material ("Drawers") is a Hardware material. Parts
  inside the box leave the list, and hardware inside it stays.
- The box is listed once, with LenX/LenY/LenZ and every visible DC attribute, so different values go on
  different rows. The estimate prices it from the item material's price (or a part price).
- Export preset "SVW drawer order": number, name, count, W/D/H, Species, Scoop, Pulls, Contents, other.

## What's missing
1. **The switch is manual, per instance, and nobody has used it.** Neither model has any box switched, so
   both estimates count drawer wood as birch.
2. **There's no job-wide "we're making them this time".** Going back to parts means un-switching every box.
3. **Size comes from LenX/LenY/LenZ,** which are often stale in these models (see
   `cabinet-design-principles.md`). The order needs the box's real outside size.
4. **There's no box type or cabinet.** The drawer order sheet has #, Qty, Height, Width, Depth, Type
   (Drwr/Tray/Trash), Room:Box (cab number), Options. The current preset has neither Type nor Room:Box.
5. **There's no price:** one flat price on the item material is all there is.
6. **Nothing matches model boxes to what was ordered.**

## Proposed design

### A. Which components are drawer boxes
- **Definition-level marker (new models).** The library's drawer box (Tray Box) definition carries
  `kcut_item_material = "Drawers"`. Every copy reports as a drawer with no clicks. The per-instance
  attribute stays as the override, either way.
- **Finder for older models.** KCut › **Find drawer boxes…** proposes boxes: components whose
  non-hardware children are named Drawer Side/Back/Bottom/Front (as in both models above). It shows the
  list and switches only the ones Alex ticks, as one undo step. It never runs silently.

### B. Buy or make: per item material, per model
- The "Drawers" item material gets a **Buy / Make** choice (stored on the material, so it's per model).
  - **Buy** (default): boxes are single items, and their wood leaves the parts list and estimate.
  - **Make**: KCut lists the boxes' parts with their materials, so the shop can cut them.
- A single box can still be overridden (e.g. one custom walnut box made in-house).

### C. The order values
- **Size:** the outside size of the box's own non-hardware geometry (its bounding box, in box axes),
  rounded to 1/16". It's used instead of LenX/LenY/LenZ, which are kept only as a fallback. The 11 E 84th
  check above is the test case.
- **Type:** drawer or tray from the scoop setting (see above); trash, U-box and inserts are options.
- **Cab:** the parent cabinet's CabNum (KCut already reads it for "CabNum - Name").
- **Options:** SVW's option words (Trash cutout F/B or L/R, Handpull HP-A, Spice Tray, Cutlery, Logo,
  Unassembled…), as DC list attributes. Species and spec come from one attribute that names an SVW spec
  (e.g. "½ Sel Hard Maple, ⅜ maple bottom, half-blind dovetail").
- Alex already chose "order values as DC attributes he adds himself". This only fixes which ones the
  order and the price need.

### D. Price
- Use the newest SVW price for the same size + spec + options, if one exists.
- Otherwise use the size rule (base + side area + bottom area) for that spec, plus each option's typical
  add-on, all from SVW's own lines. Label it **estimated**.
- It's calculated in `kole-prices`, which holds the email data, and put on the dashboard's job page
  first. KCut gets the price table as a file it reads (no network). Whether KCut shows it in its own
  estimate is a later step.

### E. The drawer order
- The export preset gets the drawer order sheet's columns: #, Qty, Height, Width, Depth, Type, Room:Box,
  Options, Species/spec. Identical boxes are counted together, which the current rows already do.
- One click gives a CSV to paste into the job's "Drawer Order" Google Sheet tab or send to SVW.

### F. Matching with what was bought
- When SVW sends a confirmation with box lines, each model box is matched to a line by size (within
  1/16"), type and options. Unmatched boxes on either side are shown, e.g. the 11 E 84th trash boxes,
  13" vs 10".
- If there are only invoices (as with 11 E 84th), the comparison is count and total only.

## Suggested order of work
1. `kole-prices` estimate, no KCut change: find drawer boxes in the saved parts lists by part names, take
   them out of the birch line, size and price them from SVW history, and compare with SVW lines on the
   job page. That gives the 11 E 84th and Old Gulph answer straight away.
2. KCut: Buy/Make on the item material, plus outside-size reporting, plus Type/Cab columns in the export
   preset (with TestUp tests).
3. KCut: Find drawer boxes… for older models; definition-level marker in the library's Tray Box (library
   change: walk Alex through it, test in an aborted operation only).
4. Price table file from `kole-prices` read by KCut.

## Decisions for Alex
- ~~Is the Tray Box the right level?~~ Yes (Alex, 2026-12-05). Is a definition-level default OK?
- Buy/Make per model on the "Drawers" material, or per job somewhere else?
- Which DC attributes the boxes should carry (Type, options, spec) and their exact list values.
- Size from the box geometry rather than LenX/LenY/LenZ?
- Start with step 1 (estimate side only)?
