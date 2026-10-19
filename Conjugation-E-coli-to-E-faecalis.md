# Conjugation: *E. coli* S17-1 → *E. faecalis* — pMAD_coco_eri, erythromycin selection

Bench protocol **v2.1** for transferring pMAD_coco_eri (and Δ*esp* derivatives) into clinical and intestinal *E. faecalis* strains that are refractory to electroporation. Revision of the protocol described in the Aimar Ardanaz Ullate's TFG (section 3.5), re-targeted to an erythromycin marker and with recovery quantified.

| | |
|---|---|
| **Duration** | 3 bench days + 1 verification day. Requires 2 preliminary one-day assays ([section 2](#2-two-preliminary-assays-one-day-each)). |
| **Temperature** | **28 °C** for anything involving the plasmid in *E. faecalis*: *repA* is thermosensitive. The *E. coli* donor does grow at 37 °C (it replicates from its own *ori*). |
| **Readout** | log₁₀(transconjugant CFU / recipient CFU recovered from the filter) — see [section 7.2](#72-conjugation-frequency). |

⚠️ Erythromycin and glycine concentrations are **starting points** and must be tuned per strain. Nothing here replaces an MIC measured in your own hands, with your own medium batches.

## Table of contents

1. [Media, solutions and plates](#1-media-solutions-and-plates)
2. [Two preliminary assays, one day each](#2-two-preliminary-assays-one-day-each)
3. [Day 1 — Overnight precultures](#3-day-1--overnight-precultures)
4. [Day 2 — Mating](#4-day-2--mating)
5. [Day 3 — Recovery and selection](#5-day-3--recovery-and-selection)
6. [Mandatory controls](#6-mandatory-controls)
7. [Day 4 — Verification and quantification](#7-day-4--verification-and-quantification)
8. [Troubleshooting](#8-troubleshooting)
9. [Where to start, and supporting scripts](#9-where-to-start-and-supporting-scripts)
10. [References](#10-references)

## Overview

```mermaid
flowchart LR
    P["Preliminary<br/>Em MIC · wash test"] --> D1["Day 1<br/>Precultures"]
    D1 --> D2["Day 2<br/>Subculture · washes · 18 h mating"]
    D2 --> D3["Day 3<br/>3 h outgrowth · dilutions · plating"]
    D3 --> D4["Day 4<br/>2nd passage · PCR · frequency"]
```

---

## What changed from v1, and why

The five changes below target cumulative losses during *mating* and, above all, during recovery. **The fifth is the most likely reason the protocol worked on some days and not others.**

| # | Before (v1) | Now (v2) | Rationale |
|:-:|---|---|---|
| 1 | Overnight preculture adjusted to OD₆₀₀ = 1 | 1:100 subculture, harvested at **OD₆₀₀ 0.35–0.50** | The RP4 T4SS/pilus is expressed in early exponential phase, not in stationary. |
| 2 | Mix 2:1 and *then* wash 2×, decanting | Wash **each strain separately** 3×, **aspirating** with a pipette | Decanting leaves 50–100 µL of supernatant behind; the final step into 50 µL concentrates it 20×. See [2.B](#2b-simulated-wash-test-is-there-ampicillin-left-in-the-spot). |
| 3 | Spectinomycin 250 µg/mL + kanamycin 25 µg/mL | **Erythromycin at 2–4× MIC** + kanamycin 25 µg/mL, plate buffered to pH 7.5 | Kanamycin stays: it is the one actually counterselecting. The one that was not working was spectinomycin — S17-1 is Spc-resistant via Tn7. See [1.2](#12-plates-to-prepare). |
| 4 | Plate the pellet directly | **3 h in BHI without antibiotic** + serial dilutions across several plates | *erm* needs time to be expressed. A whole pellet on one plate titrates the antibiotic and gives false negatives. |
| 5 | Donor grown in LB + ampicillin 100 µg/mL right up to the mix | Subculture in LB **without** ampicillin | Ampicillin is the drug of choice against *E. faecalis* (MIC ~1–2 µg/mL). Carryover can kill the recipient in the spot itself. |

---

## 1. Media, solutions and plates

### 1.1 Stock solutions

| Solution | Concentration | Solvent | Storage |
|---|---|---|---|
| Ampicillin | 100 mg/mL | water, 0.22 µm filtered | −20 °C |
| Erythromycin | 20 mg/mL | 96 % ethanol or methanol | −20 °C, protected from light |
| Kanamycin | 50 mg/mL | water, 0.22 µm filtered | −20 °C |
| Aztreonam *(alternative)* | 10 mg/mL | water, 0.22 µm filtered | −20 °C |
| X-gal | 40 mg/mL | DMF or DMSO | −20 °C, protected from light |
| Glycine | 20 % (w/v) | water, autoclave | room temperature |
| MgSO₄ *(optional)* | 1 M | water, autoclave | room temperature |
| Phosphate or MOPS buffer | 1 M, pH 7.5 | water, autoclave | room temperature |

> [!WARNING]
> **Erythromycin is a weak base: plate pH matters**
>
> *E. faecalis* ferments the glucose in BHI and acidifies the medium during incubation. At acidic pH erythromycin loses activity, so by 48 h background growth appears that is **not** real resistance. Buffer the selection plates to 50–100 mM, pH 7.5, and **read at 24–36 h**. With spectinomycin at 250 µg/mL this effect was masked; with erythromycin at 10–25 µg/mL it is not.

### 1.2 Plates to prepare

Prepare them the day before. The *mating* plate must be **thoroughly dry**: 30 min in the hood with the lid ajar. Excess surface moisture spreads the spot and ruins the local contact density.

| Plate | Composition | Use |
|---|---|---|
| **BHI-glycine** | BHI agar + 2 % glycine (from the 20 % stock). Optional: 10 mM MgSO₄ (a screening factor). | *Mating* on the filter |
| **TC selection** | BHI agar buffered to pH 7.5 + erythromycin at 2–4× MIC + **kanamycin 25 µg/mL** + X-gal 80 µg/mL | Transconjugant count (blue colonies) |
| **Recipient count** | BHI agar + kanamycin 25 µg/mL (no erythromycin) | Denominator of the conjugation frequency |
| **Donor count** | LB agar + ampicillin 100 µg/mL | Donor load control |
| **Retention** | LB agar (no antibiotic) | Denominator of plasmid retention % |

> [!IMPORTANT]
> **Why kanamycin counterselects and spectinomycin does not**
>
> In S17-1, the RP4-2-*Tc*::Mu-*Km*::Tn7 cassette carries the kanamycin resistance gene **disrupted by the Tn7 insertion**, so the strain is **kanamycin-sensitive** — deliberately so, to allow selective recovery of recipients. Tn7 itself, on the other hand, confers resistance to **streptomycin, spectinomycin and trimethoprim**.
>
> Two practical consequences. Kanamycin at 25 µg/mL kills the donor, while *E. faecalis* tolerates it through its intrinsic low-level aminoglycoside resistance (poor uptake due to fermentative metabolism). And in v1, spectinomycin **was not counterselecting anything**: the only agent touching the donor was already kanamycin. Worth keeping in mind when reinterpreting old plates.

<sub>If you still get an *E. coli* lawn, check plate pH and plating density before raising the kanamycin: aminoglycosides lose activity in acidic medium and at very high cell loads, which are exactly the two conditions a whole pellet on one plate creates. As a backup, aztreonam 16–32 µg/mL (no Gram-positive activity; *E. faecalis* is intrinsically resistant).</sub>

---

## 2. Two preliminary assays, one day each

Not worth launching the conjugation without these two. The first tells you whether erythromycin works at all in that strain; the second, whether the protocol is killing your recipient before you even start.

### 2.A Erythromycin MIC of each recipient

> [!NOTE]
> Before this, run the strain's genome through the *erm* screen (`04_cribado_marcador_eritromicina.sh`). If it carries *erm*(B), *erm*(A) or another acquired determinant, the marker selects nothing in that strain and no MIC will fix it.

1. BHI plates buffered to pH 7.5 with erythromycin at **0, 2, 5, 10, 25, 50 and 100 µg/mL**.
2. Serial dilution of each recipient in PBS, from 10⁻¹ to 10⁻⁵.
3. 5 µL spots of each dilution on each plate. Let dry.
4. 28 °C, read at 24 h and 48 h. The MIC is the first concentration with no growth.
5. For selection use **2–4× the MIC**, and check that a clone that **does** carry pMAD_coco_eri grows at that concentration. If it does not, lower it.

<sub>Wild-type *E. faecalis* is not particularly macrolide-sensitive, so the margin between "does not select" and "also kills the transconjugant" can be narrow. Hence the check in step 5.</sub>

### 2.B Simulated wash test: is there ampicillin left in the spot?

> [!TIP]
> **The calculation behind this test**
>
> Starting from 100 µg/mL in the preculture, an overnight at OD₆₀₀ ~3.5 adjusted to OD = 1 and mixed 2:1, you enter the washes at ~19 µg/mL. After two washes in 1 mL and resuspension in 50 µL (a 20× concentration step), the final concentration depends entirely on how much supernatant is left behind.

| Residual after decanting | Dilution / wash | [amp] in the spot | vs MIC (~1.5 µg/mL) | Verdict |
|---|---|---|---|---|
| 10–30 µL | 100–33× | 0.04–0.34 µg/mL | 0.03–0.23× | ✅ ok |
| 50 µL | 20× | 0.95 µg/mL | 0.63× | ⚠️ borderline |
| 75 µL | 13× | 2.1 µg/mL | 1.4× | ❌ inhibitory |
| 100 µL | 10× | 3.8 µg/mL | 2.5× | ❌ inhibitory |
| 150 µL | 7× | 8.6 µg/mL | 5.7× | ❌ inhibitory |

The crossover falls right in the middle of the plausible range for a manual decant, and decanting — rather than aspirating — easily leaves 50–100 µL behind with a soft pellet. **That is the signature of an irreproducible protocol: it works one day and not the next.** Two assumptions to check in your own hands: the overnight OD and the wash volume. And measure the ampicillin MIC of your strains, because it shifts the whole table.

**Procedure**

1. Recipient at OD₆₀₀ = 1 → serial dilution → plate on BHI without antibiotic. This is your **baseline CFU**.
2. In parallel, put the recipient through the **full v1 procedure** but mixing it with the supernatant of the donor preculture in ampicillin (same 2:1, same two decanting washes, same final 50 µL).
3. Serial dilution and plating on BHI without antibiotic.
4. Compare. **A loss of more than 0.5 log CFU confirms carryover.**

<sub>Even quicker version (bioassay): spot 10 µL of the final supernatant onto a lawn of the recipient on BHI. Any inhibition halo is carryover.</sub>

---

## 3. Day 1 — Overnight precultures

| Culture | Medium | Conditions |
|---|---|---|
| **Donor**<br/><sub>*E. coli* S17-1 + pMAD_coco_eri</sub> | 5 mL LB + ampicillin 100 µg/mL | 37 °C, 200 rpm, ON |
| ***oriT* control**<br/><sub>*E. coli* S17-1 + non-mobilizable plasmid (pMAD_coco_eri Δ*oriT*, or pUC19)</sub> | 5 mL LB + ampicillin 100 µg/mL | 37 °C, 200 rpm, ON |
| **Recipient**<br/><sub>*E. faecalis* (strain to be modified)</sub> | 5 mL BHI + **2 % glycine** | 37 °C, static, ON |

> [!CAUTION]
> **Important correction to the negative control**
>
> The v1 control was S17-1 **without a plasmid**. That control does not work here for two reasons: without a plasmid it does not grow in ampicillin, so it **does not reproduce the carryover**, and therefore would never have flagged the problem in [2.B](#2b-simulated-wash-test-is-there-ampicillin-left-in-the-spot). Use instead a donor carrying a plasmid that is **ampicillin-resistant but not mobilizable** (pMAD_coco_eri Δ*oriT*, or simply pUC19). That way the control reproduces the antibiotic carryover *and* simultaneously confirms that what you see depends on *oriT*.

Overnight preconditioning of the recipient in glycine is a deliberate change: weakening the peptidoglycan matters **before** contact, not only during the *mating*. If the strain grows poorly at 2 %, titrate between 0.5 and 3 %.

---

## 4. Day 2 — Mating

### 4.1 Subcultures (morning)

1. **Donor:** 1:100 in 10 mL LB **without ampicillin**. 37 °C, 200 rpm, to OD₆₀₀ 0.35–0.50 (approx. 1.5–2 h). Do not go past 0.6.
2. ***oriT* control:** same as the donor.
3. **Recipient:** 1:20 in 10 mL BHI + 2 % glycine. 37 °C, 2 h, so they are actively dividing.
4. **Retention control** (when harvesting the donor): serial dilution and plating on LB and on LB + ampicillin 100. Expect **> 95 %** retention; with a ColE1-type *ori* and ~7 generations the loss is negligible, but it is worth closing out on the record.

### 4.2 Washes — the step that cannot be eyeballed

1. Take 2 mL of each culture **in separate tubes**.
2. Centrifuge 4,000 × g, 5 min, room temperature.
3. **Aspirate the supernatant with a pipette. Do not decant.** Go right down to the pellet and remove as much as you can without disturbing it.
4. Resuspend in 1 mL PBS 1×. Repeat steps 2–3 for a total of **3 washes**.
5. Resuspend in PBS and adjust each strain to OD₆₀₀ = 1.

> [!WARNING]
> **Wash each strain separately**
>
> In v1 the strains were mixed 2:1 and the mixture was washed. That exposes the recipient to the donor's supernatant — with its ampicillin — throughout the whole process. Separate washes and mix at the end: the recipient never sees that supernatant.

### 4.3 Mixing and spotting

1. Mix **donor : recipient 2:1** in 1 mL total volume. *(Worth also testing 10:1 — it is one of the screening factors.)*
2. Centrifuge, aspirate, and resuspend the pellet in **30–50 µL BHI**. High local density is what makes filter *mating* work.
3. Place a sterile 0.45 µm nitrocellulose filter on the **already dry** BHI-glycine 2 % plate, using sterile forceps.
4. Spot the entire droplet onto the filter. Let it absorb without spreading.
5. Incubate **18 h at 28 °C**. The temperature is not negotiable: pMAD_coco_eri's *repA* is thermosensitive.

<sub>Variants worth screening in parallel (see the Plackett-Burman design): 6 h vs 18 h of *mating*, anaerobiosis or 5 % CO₂ vs aerobiosis, and 10 mM MgSO₄ in the plate. *E. faecalis* is a facultative anaerobe and conjugation into gut microbiota is routinely done under strict anaerobiosis.</sub>

---

## 5. Day 3 — Recovery and selection

1. Recover the filter with sterile forceps and transfer it to a tube with **1 mL BHI**.
2. Vortex 30 s and pipette vigorously until all the biomass is resuspended off the filter.
3. **Outgrowth: 3 h at 28 °C, 150 rpm, no antibiotic.** This step is critical — *erm* needs time to be expressed before erythromycin acts.
4. Serial dilutions in PBS, from 10⁰ to 10⁻⁵.
5. **Transconjugants:** 100 µL of 10⁰, 10⁻¹ and 10⁻² onto TC selection plates (one plate per dilution).
6. **Total recipient:** 100 µL of 10⁻⁴ and 10⁻⁵ onto BHI + kanamycin.
7. 28 °C. **Read at 24 h and at 36 h maximum.** Blue colonies are the transconjugant candidates.

> [!WARNING]
> **Never plate the whole pellet on a single plate**
>
> This was the final step in v1 and it is a source of false negatives: the cell mass titrates the antibiotic, growth cakes together and real transconjugants end up buried. Serial dilutions on separate plates, always.

---

## 6. Mandatory controls

> [!IMPORTANT]
> All in the same run and read on the same plate, or on plates from the same batch. **A control from a different run is not a control.**

| Control | What it detects | Expected result |
|---|---|---|
| Recipient alone, through the full procedure | Spontaneous erythromycin resistance; mortality of the procedure itself | 0 colonies on the TC plate; normal CFU on BHI + kanamycin |
| Donor alone, on a TC plate | Insufficient counterselection | 0 colonies. If there is a lawn, check pH and plating density before raising the kanamycin |
| S17-1 + non-mobilizable plasmid × recipient | *oriT* dependence and ampicillin carryover | 0 blue colonies |
| Donor on LB vs LB + ampicillin | Plasmid loss in the antibiotic-free subculture | > 95 % retention |
| Known transconjugant clone, on a TC plate | That the selection is not too harsh | Grows normally |

---

## 7. Day 4 — Verification and quantification

### 7.1 Verifying the candidates

1. **Second selective passage:** restreak 8–10 blue colonies onto a fresh TC selection plate. Discard any that fail to grow again or lose the colour.
2. Colony PCR with primers **pMAD-1 / pMAD-2** (278 bp).
3. *Enterococcus*-specific 16S PCR (**16S-10FX / 16S-804RX**) to confirm it is not carried-over *E. coli*.
4. Microscopy: cocci in short chains, not rods.

> [!NOTE]
> **Why the second passage is not optional**
>
> In *E. faecalis*, CRISPR-Cas and restriction-modification act additively and together reduce conjugative plasmid acquisition by roughly **4 log**. The species' CRISPR system is also **attenuated**, so a targeted plasmid can be maintained **transiently**. In practice: you will see blue colonies that later lose the plasmid. Without the second passage you would score them as successes.

### 7.2 Conjugation frequency

As long as the readout is "colonies came up / they didn't", nothing can be optimised and no two days can be compared. The response to record is:

```text
frequency = transconjugant CFU / recipient CFU recovered from the filter

record as log10(frequency)
```

- The denominator is the recipient **recovered from the filter**, not the one inoculated: this way the figure absorbs the mortality of the procedure.
- If there are no transconjugants, record the **limit of detection** (1 / recipient CFU), not a zero: a zero cannot be represented on a log scale.
- **Three biological replicates** on different days before accepting a figure.

---

## 8. Troubleshooting

| Observation | Most likely cause | Action |
|---|---|---|
| 0 colonies and an *E. coli* lawn on the TC plate | Insufficient counterselection | Check plate pH and plating density before raising the kanamycin. Verify with the donor-alone control. Alternatives: aztreonam 16–32 µg/mL, or a DAP-auxotroph donor (β2163 / MFD*pir*), which cannot grow in BHI without DAP |
| 0 colonies, recipient with normal CFU on BHI + kanamycin | Recipient immunity barrier (R-M / CRISPR) | Screen the genome's defence systems; if R-M, pre-methylate by cloning the recipient's methyltransferase into the donor (equivalent to DC10B / IM08B in *S. aureus*); if there are spacers against the plasmid, change the target region |
| Loss of recipient CFU after the procedure | Ampicillin carryover | Test in [2.B](#2b-simulated-wash-test-is-there-ampicillin-left-in-the-spot). Subculture the donor without ampicillin and aspirate the washes |
| Recipient already erythromycin-resistant | *erm*(B) or another acquired determinant | The marker is useless in that strain. Change antibiotic, or change strain, after the genomic screen |
| Background growth appearing at 48 h | BHI acidification and loss of erythromycin activity | Buffer the plates to pH 7.5 and read at 24–36 h |
| Many white colonies and few blue ones | Insufficient X-gal, or *bgaB* poorly expressed at 28 °C | Raise the X-gal; always confirm by PCR, not by colour alone |
| Blue colonies that do not amplify | Carried-over *E. coli*, or a colour false positive | Restreak on BHI + kanamycin and repeat the PCR; confirm with the *Enterococcus* 16S |
| Blue colonies that disappear on the second passage | Transient CRISPR tolerance | Check whether the strain has *cas9* and a spacer against the plasmid; if so, redesign the target sequence |
| Results varying between days with no apparent cause | Several of the above at once | Stop changing one variable at a time: launch the Plackett-Burman screen (12 *matings*, 7 factors) and quantify the effects |

---

## 9. Where to start, and supporting scripts

Three hypotheses, ordered by how cheap they are to rule out. Worth respecting the order: the first two are resolved in a day each.

| | Hypothesis | How to rule it out | Cost |
|:-:|---|---|---|
| 1 | Ampicillin carryover kills the recipient in the spot | Simulated wash test ([2.B](#2b-simulated-wash-test-is-there-ampicillin-left-in-the-spot)) | 1 bench day |
| 2 | The recipient is already erythromycin-resistant | `04_cribado_marcador_eritromicina.sh` | 1 afternoon, bioinformatics |
| 3 | R-M / CRISPR barriers in the recipient | `01_screening_barreras_defensa.sh` and `02_sitios_restriccion_plasmido.py` | 1–2 days, bioinformatics |
| 4 | The protocol has several small bottlenecks | `03_DoE_conjugacion_PB12.R` | 12 *matings* |

<sub>The Plackett-Burman screen in point 4 estimates the 7 main effects with 12 *matings* and uses the design's 4 spare columns to compute the error without extra replicates. Testing one variable at a time consumes the same number of assays and does not detect interactions.</sub>

> [!NOTE]
> These four scripts are **not yet in the code repo** — see [Lab-22 repository](Lab-22-repository). Once uploaded, link them here following [Conventions](Conventions).

---

## 10. References

1. Price VJ, Huo W, Sharifi A, Palmer KL. **CRISPR-Cas and restriction-modification act additively against conjugative antibiotic resistance plasmid transfer in *Enterococcus faecalis*.** *mSphere* 2016;1(3). [doi:10.1128/mSphere.00064-16](https://doi.org/10.1128/mSphere.00064-16)
2. Hullahalli K, Rodrigues M, Nguyen UT, Palmer K. **An attenuated CRISPR-Cas system in *Enterococcus faecalis* permits DNA acquisition.** *mBio* 2018;9(3). [doi:10.1128/mBio.00414-18](https://doi.org/10.1128/mBio.00414-18)
3. Johnson CN, Sheriff EK, Duerkop BA, Chatterjee A. **Let me upgrade you: impact of mobile genetic elements on enterococcal adaptation and evolution.** *J Bacteriol* 2021;203(21):e0017721. [doi:10.1128/JB.00177-21](https://doi.org/10.1128/JB.00177-21)
4. Zaheer R, Cook SR, Barbieri R, et al. **Surveillance of *Enterococcus* spp. reveals distinct species and antimicrobial resistance diversity across a One-Health continuum.** *Sci Rep* 2020;10:3937. [doi:10.1038/s41598-020-61002-5](https://doi.org/10.1038/s41598-020-61002-5)
5. Zou LK, Wang HN, Zeng B, et al. **Erythromycin resistance and virulence genes in *Enterococcus faecalis* from swine in China.** *New Microbiol* 2011;34(1):73-80. [PMID 21344149](https://pubmed.ncbi.nlm.nih.gov/21344149/)
6. Malbruny B, Werno AM, Murdoch DR, Leclercq R, Cattoir V. **Cross-resistance to lincosamides, streptogramins A, and pleuromutilins due to the *lsa*(C) gene in *Streptococcus agalactiae* UCN70.** *Antimicrob Agents Chemother* 2011;55(4):1470-4. [doi:10.1128/AAC.01068-10](https://doi.org/10.1128/AAC.01068-10)
7. Monk IR, Shah IM, Xu M, Tan MW, Foster TJ. **Transforming the untransformable: application of direct transformation to manipulate genetically *Staphylococcus aureus* and *Staphylococcus epidermidis*.** *mBio* 2012;3(2):e00277-11. [doi:10.1128/mBio.00277-11](https://doi.org/10.1128/mBio.00277-11)
8. Arnaud M, Chastanet A, Débarbouillé M. **New vector for efficient allelic replacement in naturally nontransformable, low-GC-content, gram-positive bacteria.** *Appl Environ Microbiol* 2004;70(11):6887-91. *(pMAD plasmid)*
9. ATCC. **_Escherichia coli_ S17-1 datasheet (ATCC 47055).** Genotype RP4-2-*Tc*::Mu-*Km*::Tn7; kanamycin-sensitive strain, with verified resistance to streptomycin, spectinomycin and trimethoprim.
10. Hollenbeck BL, Rice LB. **Intrinsic and acquired resistance mechanisms in *Enterococcus*.** *Virulence* 2012;3(5):421-33. [doi:10.4161/viru.21282](https://doi.org/10.4161/viru.21282)
11. Ardanaz Ulate A. **Desarrollo de un método de conjugación y edición genética eficiente en cepas clínicas de *Enterococcus*.** TFG. — starting protocol, section 3.5.
