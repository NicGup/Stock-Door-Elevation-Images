# Stock Door Elevation Images

Public image library of the stock wood door elevations (3/0 x 6/8, 7/0, 8/0), one PNG per elevation,
cropped from the stock wood door elevation sheets. Used by the Wood Door Pricing workbook's
**Quoted Elevations** tab, which loads them with Excel's `IMAGE()` function.

**Images only.** No pricing, quotes or customer files belong in this repo (it is public).

Path pattern: `<size>/WD-<nn><code>.png`, e.g. `3070/WD-70NL-5x26-ADA.png`

| Code | Elevation |
|---|---|
| F | Flush |
| NL-6X21, NL-5X26, NL-5x26-ADA, NL-7x31-ADA | Narrow Lite |
| V | Vision Lite |
| HG, HG-ADA | Half Glass (3068 has HG-ADA only) |
| FG, FG-Alt | FG / SCLC (Full Glass) |
| L, L-Alt | Bottom Louver |
| CO | Cutout Only |

Raw URL base: `https://raw.githubusercontent.com/NicGup/Stock-Door-Elevation-Images/main/`
Keep file names unchanged; the workbook builds the URLs from them.
