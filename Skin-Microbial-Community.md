# Skin Microbial Community (SkinCom) — assembly, gDNA extraction and detection PCR

Bench protocol **v1.0** for building a synthetic microbial community of **9 bacterial species representative of human skin**, adapted from Lekbua et al. (2024) and Thiruppathy et al. (2025). The point of the community is to have a system in which population dynamics and relative abundances can be tracked when an experimental stimulus is applied.

| | |
|---|---|
| **Duration** | ~11 days: 6 days of staggered plating and precultures, then **5 days of community incubation** until it stabilises. |
| **Readout** | Species-specific detection PCR (this page) and 16S rRNA sequencing → [Microbiome Analysis](Microbiome-Analysis). |
| **Key setting** | Community grown **static, 37 °C, 5 days** in a 6-well plate. |

⚠️ Growth times differ a lot between species (24 h for staphylococci, 72 h for *C. afermentans* and *S. mitis*), so the whole protocol stands on planning backwards from the day the community is assembled. See [section 2](#2-scheduling).

## Table of contents

1. [Individual growth of each species](#1-individual-growth-of-each-species)
2. [Scheduling](#2-scheduling)
3. [Media and material to prepare](#3-media-and-material-to-prepare)
4. [Building the community](#4-building-the-community)
5. [gDNA extraction](#5-gdna-extraction)
6. [Detection PCR](#6-detection-pcr)
7. [References](#7-references)

## Overview

```mermaid
flowchart LR
    A["Individual growth<br/>plates → precultures"] --> B["Community assembly<br/>OD600 0.07 · fixed volumes"]
    B --> C["5 days static<br/>37 °C"]
    C --> D["gDNA extraction<br/>PowerFecal Pro"]
    D --> E["Detection PCR<br/>2% agarose gel"]
```

---

## 1. Individual growth of each species

| Organism | Collection | Plate medium | Plate: time and T | Preculture medium | Preculture: time, T, shaking |
|---|---|---|---|---|---|
| *Corynebacterium afermentans* | 48 – 3857 | Columbia agar + 5% blood | 37 °C, 48 h | BHI | 37 °C, 72 h, static |
| *Staphylococcus aureus* | 1 – 10 | TSA + 0.3% yeast extract | 37 °C, 24 h | BHI | 37 °C, 24 h, 200 rpm |
| *Staphylococcus hominis* | 48 – 3858 | TSA + 0.3% yeast extract | 37 °C, 24 h | BHI | 37 °C, 24 h, 200 rpm |
| *Staphylococcus warneri* | 48 – 3877 | TSA + 0.3% yeast extract | 37 °C, 24 h | BHI | 37 °C, 24 h, 200 rpm |
| *Micrococcus luteus* | 48 – 3870 | TSA + 0.3% yeast extract | 30 °C, 48 h | BHI | 30 °C, 24 h, 200 rpm |
| *Staphylococcus epidermidis* | 48 – 3861 | TSA + 0.3% yeast extract | 37 °C, 24 h | BHI | 37 °C, 24 h, 200 rpm |
| *Staphylococcus capitis* | 48 – 3876 | TSA + 0.3% yeast extract | 37 °C, 24 h | BHI | 37 °C, 24 h, 200 rpm |
| *Streptococcus mitis* | 48 – 3878 | Columbia agar + 5% blood | 37 °C, 24–48 h | BHI | 37 °C, 72 h, static |
| *Cutibacterium acnes* | 48 – 3880 | Columbia agar + 5% blood, **anaerobic** | 37 °C, 48 h | BHI supplemented, **anaerobic** | 37 °C, 48 h, static |

## 2. Scheduling

Because plate and preculture times differ, the species are started on different days so that **every preculture is ready on the same day**. One working plan, with the community assembled on Thursday:

| Day | Plates streaked | Precultures inoculated |
|---|---|---|
| **Friday** | *C. acnes*, *C. afermentans* | — |
| **Monday** | *M. luteus*, *S. mitis* | *C. afermentans* |
| **Tuesday** | *S. aureus*, *S. hominis*, *S. warneri*, *S. epidermidis*, *S. capitis* | *C. acnes*, *S. mitis* |
| **Wednesday** | — | *M. luteus*, *S. aureus*, *S. hominis*, *S. warneri*, *S. epidermidis*, *S. capitis* |
| **Thursday** | — | **Community assembled** |
| **Following Tuesday** | — | **Community stabilised — end of the assay** (5 days of incubation) |

## 3. Media and material to prepare

**Solid media**

- **3 plates of Columbia agar + 5% blood**
  - Columbia Broth: 35 g/L
  - Agar: 15 g/L
  - Defibrinated sheep blood: 50 mL/L (added **after** autoclaving)
- **6 plates of TSA + 0.3% yeast extract**
  - TSB: 30 g/L
  - Agar: 15 g/L
  - Yeast extract: 3 g/L

**Liquid media**

- **≥ 100 mL BHI broth** — BHI: 37 g/L
- **5 mL supplemented BHI** for the anaerobic preculture:
  - 5 mL BHI
  - 12.1 µL cysteine (final 2 mM)
  - 25 µL hemin (final 2.5 µg/mL)
  - 10 µL vitamin K (final 0.5 µg/mL)

**Other material**

- Spectrophotometer cuvettes
- 6-well plate
- Liquid BHI for the dilutions

## 4. Building the community

Once every preculture has grown, all of them are **normalised to the same OD600** and mixed in set proportions taken from Thiruppathy et al. (2025), which account for each species' growth rate and lag phase.

1. Collect every preculture and measure its optical density at 600 nm (OD600).
2. Make a **1:10 dilution** of each preculture in BHI directly in the cuvette, to avoid saturated absorbance readings.
3. **Adjust each culture to OD600 = 0.07.** Transfer the required volume of preculture into a 2 mL Eppendorf tube and make up with BHI. If more volume is needed than a 2 mL tube allows (for instance to prepare several replicates), do the dilution in a 15 mL Falcon tube.
4. From the suspensions at OD600 = 0.07, dispense into each well:

| Organism | Volume (µL) |
|---|---|
| *Corynebacterium afermentans* | 835 |
| *Staphylococcus aureus* | 83 |
| *Staphylococcus hominis* | 178 |
| *Staphylococcus warneri* | 54 |
| *Micrococcus luteus* | 510 |
| *Staphylococcus capitis* | 161 |
| *Streptococcus mitis* | 1472 |
| *Staphylococcus epidermidis* | 242 |
| *Cutibacterium acnes* | 2000 |
| **Total volume** | **5535** |

5. Add about **5 mL of PBS to the unused wells** of the plate, to limit evaporation during the incubation.
6. Incubate the plate for **5 days at 37 °C, static** (no shaking).

## 5. gDNA extraction

On day 5, collect the **whole well volume** into a 15 mL Falcon tube and centrifuge **10 min at 3500 rpm**. Discard the supernatant and either carry on with the extraction or freeze the pellet at −20 °C.

Extraction follows the **QIAamp PowerFecal Pro DNA kit**, with bead beating adapted to staphylococci:

1. Spin the PowerBead Pro tubes briefly so the beads settle at the bottom.
2. Add **800 µL of solution CD1** and resuspend the pellet. Vortex briefly to mix.
3. Fix the tubes in the FastPrep and run **3 cycles of 45 s** with the saved `Staph` program.
4. Centrifuge the PowerBead Pro tube at **15 000 × g for 1 min**.
5. Transfer the supernatant to a clean 2 mL microcentrifuge tube (supplied). Expect **500–600 µL**.
6. Add **200 µL of solution CD2** (stored at 4 °C) and vortex for 5 s.
7. Centrifuge at 15 000 × g for 1 min. Avoiding the pellet, transfer **at most 700 µL** of supernatant to a clean 2 mL tube (supplied).
8. Add **600 µL of solution CD3** and vortex for 5 s.
9. Load **at most 650 µL** of the lysate onto an MB Spin column and centrifuge at 15 000 × g for 1 min. Discard the flow-through and repeat until all the lysate has gone through.
10. Carefully place the MB Spin column into a clean 2 mL collection tube (supplied).
11. Add **500 µL of solution EA** to the column. Centrifuge at 15 000 × g for 1 min.
12. Discard the flow-through and put the column back into the same 2 mL collection tube.
13. Add **500 µL of solution C5** to the column. Centrifuge at 15 000 × g for 1 min. Discard the flow-through and place the column in a new 2 mL collection tube (supplied).
14. Centrifuge at up to 16 000 × g for 2 min. Carefully place the column into a 1.5 mL elution tube (supplied).
15. Add **50–100 µL of solution C6** to the centre of the white filter membrane. Centrifuge at 15 000 × g for 1 min. Discard the column — the DNA is ready for downstream applications.

## 6. Detection PCR

Species-specific primers were designed so that each species gives a **band of a different size**, which makes the community readable on a single gel.

| Organism | Primers | Primer stock no. | Product size |
|---|---|---|---|
| *Corynebacterium afermentans* | `Cafer_tatA_150_Fw` / `Cafer_tatA_150_Rv` | Box 17 – 1350 / 1351 | 152 bp |
| *Staphylococcus aureus* | `Saur_nuc_220_Fw` / `Saur_nuc_220_Rv` | Box 18 – 1394 / 1395 | 222 bp |
| *Staphylococcus hominis* | `Shomi_FADoxi_350_Fw` / `Shomi_FADoxi_350_Rv` | Box 17 – 1354 / 1355 | 341 bp |
| *Staphylococcus warneri* | `Swarn_RS12130_450_Fw` / `Swarn_RS12130_450_Rv` | Box 17 – 1356 / 1357 | 460 bp |
| *Micrococcus luteus* | `Mlut_16S_F` / `Mlut_16S_R` | Box 19 – 1487 / 1488 | 517 bp |
| *Staphylococcus capitis* | `Scapi_RS09500_650_Fw` / `Scapi_RS09500_650_Rv` | Box 17 – 1360 / 1361 | 657 bp |
| *Streptococcus mitis* | `Smiti_RS00645_750_Fw` / `Smiti_RS00645_750_Rv` | Box 17 – 1362 / 1363 | 749 bp |
| *Staphylococcus epidermidis* | `BC` / `A2` | Box 19 – 1497 / 1498 | 937 bp |
| *Cutibacterium acnes* | `Cacne_GDSLlip_950_Fw` / `Cacne_GDSLlip_950_Rv` | Box 17 – 1366 / 1367 | 940 bp |

**Polymerase: Phusion Hot Start II High-Fidelity.** Low error rate and inactive at room temperature, which stops non-specific products from being amplified — so the mix can be prepared on the bench, without ice.

### Singleplex mix with Phusion

| Component | Final conc. | 1× |
|---|---|---|
| mQ water | — | 10.8 µL |
| 5× Phusion HF Buffer | 1× | 4 µL |
| dNTP mix (2 mM each) | 200 µM each | 2 µL |
| Forward primer, 10 µM | 0.5 µM | 1 µL |
| Reverse primer, 10 µM | 0.5 µM | 1 µL |
| Phusion Hot Start II (2 U/µL) | 0.02 U/µL | 0.2 µL |
| **Final volume** | | **19 µL mix + 1 µL DNA** |

Optimal template amount for this PCR: **20–100 ng per 20 µL reaction**.

### Cycling program

| Stage | Temp. | Time | Cycles |
|---|---|---|---|
| Initial denaturation | 98 °C | 1 min | 1 |
| Denaturation<br>Annealing<br>Extension | 98 °C<br>60 °C<br>72 °C | 10 s<br>15 s<br>25 s | 30 |
| Final extension | 72 °C | 5 min | 1 |
| Hold | 4 °C | ∞ | 1 |

Run on a **2% agarose gel**, which resolves bands below 1 kb much better than a standard 1% gel. To size the bands from the gel photo, see [Gel Band Sizing](Gel-Band-Sizing).

## 7. References

- Lekbua A. *et al.* (2024). SkinCom, a synthetic skin microbial community, enables reproducible investigations of the human skin microbiome. *Cell Reports Methods* **4**:100832.
- Thiruppathy D. *et al.* (2025). Mixing ratios and growth parameters used to assemble the community.
- QIAamp PowerFecal Pro DNA Kit handbook (QIAGEN).

## Related pages

- [Microbiome Analysis](Microbiome-Analysis) — 16S rRNA pipeline used to read out the community (DADA2, phyloseq, differential abundance).
- [Gel Band Sizing](Gel-Band-Sizing) — measuring the detection PCR bands from the gel photo.
