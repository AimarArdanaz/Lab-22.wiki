# Gel Band Sizing (`measure_gel.py`)

Measures the bands of an agarose gel from its photo estimates their size in bp from the ladder, and can draw an annotated figure ready for a presentation. Above all, it **tells you whether the measurement can be trusted**.

📄 Code: [`gel_analysis/measure_gel.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/gel_analysis/measure_gel.py)

⚙️ Needs Python 3 with `numpy` and `Pillow`. In the `bioinfo` environment from [Install bioinfo environment](Install-bioinfo-environment): `conda install -n bioinfo -c conda-forge numpy pillow` (or `micromamba install ...`).

## 1. What problem it solves

Looking at a gel and saying "that band is around 1 kb" is a poor estimate, especially with dark photos. The script does the same thing by measuring pixels, and it warns you when the result is not reliable (low R², reference bands that do not match, bands outside the calibrated range).

## 2. How it works, step by step

A gel is a black and white image. A band is just **a row of pixels brighter than what is right above and right below it**. Everything else is five chained steps.

**Step 1: find the wells.**
Wells are rectangles with an edge, so where they are there is a sharp change in brightness. The script scans horizontal strips across the upper half of the photo and keeps the one that gives **the most wells, most evenly spaced**: a comb has equidistant teeth, a random row of blobs does not. This gives the x centre of each lane and the start line from which migration is measured.

**Step 2: extract the profile of each lane.**
It takes a vertical strip about 46 px wide centred on the well and averages the brightness row by row. Then it **subtracts the local background**: for each height, the median of the surrounding 80 px. This is essential: gels have an uneven background (brighter in the centre than at the edges), and without subtracting it a light area would be counted as a band.

**Step 3: bands are the peaks of that profile.**
A point that is the maximum of its neighbourhood and passes a height threshold. Peaks closer than 7 px are merged, so a wide band is not counted twice.

**Step 4: decide which size each marker band is.**
A gel almost never resolves all 15 bands of a GeneRuler: some are lost through exposure and others merge at the top, where the gel does not separate. So pairing "the first band I see with the largest size" does not work.

The clue is brightness. **The manufacturer loads three bands with more DNA on purpose** for orientation (in the GeneRuler 1 kb Plus: **5000, 1500 and 500 bp**), so the three brightest bands of the marker lane must be those, in that order from top to bottom. The script uses them as anchors and distributes the rest by trying every combination that keeps the order.

This avoids the most dangerous error: an assignment that fits a line very well mathematically but is shifted by a couple of bands, giving sizes that are consistent and wrong.

**Step 5: convert position into base pairs.**
In the size range a gel resolves well, **the distance a fragment migrates is proportional to the logarithm of its size**. With the assignment from step 4 it fits

```
log10(size) = a + b · (migration distance)
```

and uses it to estimate the size of every other band.

### The number to look at: R²

R² shows whether the marker bands fall on a straight line. **Below 0.98 the script warns you and the sizes should not be trusted.** It usually means one of two things: the marker bands were assigned wrongly, or you are measuring outside the range the gel resolves (the compressed top, or the dye front at the bottom).

## 3. How to run it

```bash
python measure_gel.py gel.jpg
```

This only lists the bands: lane, height in the photo and migration. To get **sizes**, tell it which lanes carry the marker:

```bash
python measure_gel.py gel.jpg --markers 2 5
```

**The default ladder is the GeneRuler 1 kb Plus**, so you do not need to declare it. `--markers` are **lane numbers counted from the first well it detects** (it prints them with their x position; check that list before deciding).

For another ladder:

```bash
--ladder generuler-1kb             # another ladder from the built-in catalogue
--ladder 10000 8000 6000 ...       # or the sizes by hand, from largest to smallest
```

With sizes given by hand there are no reference bands, so it loses the brightness anchoring and the assignment is less reliable (it warns you).

### The four options you will actually use

| Option | When to use it |
|---|---|
| `--y-range Y0 Y1` | **The most useful one.** Restricts the analysis to a band of heights in the photo. Without it, the dye front is counted as a band and spoils the fit |
| `--min-height N` | Default 4. Lower it to 2–2.5 if the gel is underexposed and the weak marker bands do not show up. Raise it if it picks up noise |
| `--wells-y Y0 Y1` | If it picks the wrong row of wells, give it the strip by hand |
| `--lanes X1 X2 …` | If it does not detect the wells properly, give it the lane centres by hand |

Two warnings worth reading when they appear:

- **"right next to the well: may be the edge, not a band"**: a peak less than 15 px below the well is usually the edge of the comb tooth.
- **"the reference bands could not be anchored by brightness"**: the lane you said is a marker does not behave like one. Either it is not, bands are missing through exposure, or the declared ladder is not the one you loaded.

### Special cases

- **Negative photos** (dark bands on a light background): detected and inverted automatically. Force it with `--invert yes` / `--invert no`.
- **Two gels in the same photo**, with two rows of wells: analyse **one row at a time**, the one it picks by itself and the other one by passing its `--wells-y`.

### The annotated figure, ready to present

```bash
python measure_gel.py gel.jpg --y-range 250 560 --markers 1 --figure gel_annotated.png
```

It comes out with stretched contrast (which makes weak bands visible), the number of each lane, an `M` under the marker lanes, the size scale on the left with the three reference bands highlighted in blue, and the estimated size next to each band.

It only labels what is **inside the range covered by the marker**: outside it the estimate is an extrapolation and printing a number would give it a precision it does not have.

Options to finish it off:

| Option | What for |
|---|---|
| `--figure-lanes 1 2 3 4` | Draw only those lanes, instead of every lane with bands |
| `--number-from 1` | Renumber the lanes in the figure. Needed when the script detects comb teeth you did not load and its numbering does not match yours |
| `--arrow "3,332,BacA + GFP"` | Labelled arrow to a band: lane, approximate height and text. The height snaps to the nearest detected band, and the measured size is written underneath. Repeatable |
| `--title "..."` | Figure caption |

`--enhance output.png` still exists and gives only the enhanced crop, without annotations.

## 4. What it does **not** do

- **It measures, it does not identify.** It tells you a band is at ~1100 bp; that this is your construct, you know because you loaded it.
- **It depends entirely on the ladder you declare.** If you loaded another marker and do not tell it, it gives consistent, wrong numbers. The brightness anchoring sometimes catches this (it warns that the reference bands do not match), but R² alone does **not**.
- **It does not quantify DNA.** The "height" column is peak brightness; it is useful for comparing bands within the same photo, not for calculating concentrations.
- **It does not correct overloaded bands.** A heavily loaded band widens and smears, and its centre shifts: the estimated size comes out too small.

## 5. Worked examples

### Gel of 26-11-12: digestion to release the BacA + GFP cassette

GeneRuler 1 kb Plus in two lanes. Both calibrations anchor the three reference bands by brightness; joint fit **R² = 0.998**. The result is stable: changing the detection threshold between 2.2 and 6 moves the sizes by less than 1 %.

```bash
python measure_gel.py 26-11-12.jpg \
  --y-range 215 420 --min-height 2.2 --markers 2 5 \
  --figure-lanes 2 3 4 5 --number-from 1 \
  --arrow "4,332,BacA + GFP" \
  --arrow "4,282,Larger fragment (unassigned)" \
  --figure 26-11-12_annotated.png
```

`--y-range` leaves out the dye front and `--min-height 2.2` brings out the weak marker bands, because this gel is underexposed. `--number-from 1` is needed because the script detects one comb tooth before the first marker that was not loaded: without it, the digestion would be numbered lane 4 instead of 3. Note that `--markers` and `--arrow` always use the **script's** numbering; `--number-from` only changes the labels drawn on the figure.

| Lane (figure / script) | Estimated size | Interpretation |
|---|---|---|
| 3 / 4, lower band | **≈1.08 kb** | **BacA + GFP** cassette (1134 bp by design) |
| 3 / 4, upper band | ≈3.17 kb | Unassigned |
| 2 / 3, single band | ≈7.8 kb (overloaded and smeared: its centre shifts, so the size reads short) | Consistent with linearised universal pMAD (10 590 bp) |

### Gel of 26-10-28: four PCR products

Marker in lanes 6 and 12 (script numbering). Both calibrations anchor 3/3 reference bands; joint fit **R² = 0.998**. The four amplicons come out at **987, 987, 1005 and 1023 bp**: the same band four times, which is exactly what you want to see.

```bash
python measure_gel.py 26-10-28.jpg \
  --y-range 190 520 --markers 6 12 \
  --figure-lanes 1 2 3 4 5 6 \
  --figure 26-10-28_annotated.png
```
