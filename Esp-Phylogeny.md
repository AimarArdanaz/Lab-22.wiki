# Full-length *esp* Phylogeny

Phylogeny of the **whole** *esp* gene across the genus *Enterococcus*, from a genome-wide profile sweep to an annotated tree. The gene is ~50 % internal tandem repeats, and that single fact is why almost every step here is a decision rather than a default.

📄 Code: [`esp_phylogeny/`](https://github.com/AimarArdanaz/Lab-22/tree/main/esp_phylogeny) — the folder's own [`README.md`](https://github.com/AimarArdanaz/Lab-22/blob/main/esp_phylogeny/README.md) carries the full detail; every script has the reasoning in its header.

⚙️ Needs a conda environment with `mafft`, `trimal`, `vsearch`, `raxml`, `iqtree`, `seqkit` and `hmmer`, plus R with `ggtree` for the figure.

## Why full length

Earlier trees of this gene used only its **N-terminal domain**, because that is the part draft assemblies reliably preserve. That tree could not be resolved:

| | N-terminal domain | Full length |
|---|---|---|
| Parsimony-informative sites | 335 | **1,723** |
| Internal branches | 310 | 214 |
| **Informative sites per branch** | **1.08** | **8.1** |

Only 8 % of branches passed both support thresholds in the domain-only tree. **The repeats that make the gene hard to search are the signal.**

## The pipeline

```mermaid
flowchart TD
    A["sweep hits (.faa)"] --> S
    B["genome paths (.txt)"] --> S
    C["gene-specific profile (.hmm)"] --> S
    S["select_esp_sequences.sh<br/>+ find_complete_esp.py"] --> D["tree_dna_raxml.sh<br/>DNA aligned directly"]
    S --> E["tree_codon_iqtree.sh<br/>protein → codons"]
    D --> F["plot_tree.R"]
    E --> F
```

| Script | What it does |
|---|---|
| [`select_esp_sequences.sh`](https://github.com/AimarArdanaz/Lab-22/blob/main/esp_phylogeny/select_esp_sequences.sh) | Keeps hits where the gene sits **entirely inside its contig** (margin at both ends *and* an in-frame stop codon), drops ambiguous bases, scores against the gene-specific profile, dereplicates exactly, writes the metadata table |
| [`find_complete_esp.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/esp_phylogeny/find_complete_esp.py) | The completeness test itself, called by the above. One parallel pass over the genomes, extracting the DNA while it measures |
| [`tree_dna_raxml.sh`](https://github.com/AimarArdanaz/Lab-22/blob/main/esp_phylogeny/tree_dna_raxml.sh) | vsearch → MAFFT → trimAl → ModelTest-NG → RAxML, aligning DNA directly |
| [`tree_codon_iqtree.sh`](https://github.com/AimarArdanaz/Lab-22/blob/main/esp_phylogeny/tree_codon_iqtree.sh) | MAFFT on the protein → `backtranslate.py` → IQ-TREE with ModelFinder and two support measures |
| [`backtranslate.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/esp_phylogeny/backtranslate.py) | Projects a protein alignment onto codons; verifies itself by translating back, and aborts rather than writing on a mismatch |
| [`plot_tree.R`](https://github.com/AimarArdanaz/Lab-22/blob/main/esp_phylogeny/plot_tree.R) | Draws the tree coloured by species, collapsing unsupported branches into polytomies |

## How to run it

```bash
conda activate filo

bash select_esp_sequences.sh \
     sweep/all_hits.faa genome_paths.txt esp_specific.hmm out/ 8

bash tree_dna_raxml.sh out/26-12-01_esp_unique.fna work_dna/ 6

bash tree_codon_iqtree.sh out/26-12-01_esp_unique.fna \
                          out/26-12-01_esp_unique.faa work_codon/ 6

Rscript plot_tree.R work_dna/analysis/RAxML_bipartitions.esp_full \
                    out/26-12-01_metadata.tsv tree.pdf 70
```

> **ModelTest-NG on Apple Silicon:** there is no native bioconda build, so on a Mac it needs its own `--platform osx-64` environment and runs under Rosetta. Point `BIN_MODELTEST` at it. Everything else is native.

## What the selection step removes, and why

A full-length phylogeny can only use genomes where the full length is actually there, and in a tandem-repeat gene that is the minority. Over the genus (**56,740 genomes, 34,269 hits**):

| Filter | Removed | Left |
|---|---|---|
| Cut by a contig boundary | 31,262 | 3,007 |
| Scores below the threshold on the *esp* profile | 12 | 2,995 |
| Contains ambiguous bases (scaffold gaps) | 814 | 2,181 |
| → distinct DNA sequences | | **863** |

**This discards ~91 % of hits, and not at random.** A genome keeps a repeat-rich gene intact only if it is well assembled, so the tree is built on the better-assembled genomes. That belongs in the methods section, not in a footnote.

### Broad profile to search, narrow profile to score

The sweep uses a **family** profile seeded with homologues from several species, so it cannot miss a divergent copy in a species nobody has looked at. Searching with a profile built from one species would find only what already resembles it — ascertainment bias. The **gene-specific** profile is therefore used afterwards, only to score.

## Two tree scripts on purpose

`tree_dna_raxml.sh` aligns the DNA. `tree_codon_iqtree.sh` aligns the protein and projects that alignment onto codons, which cannot introduce a frameshift because every gap is a whole codon.

In a repeat-rich gene the second is the safer method, but the first is what most published pipelines do — **so run both and compare the topologies.** How much a tree moves when you change the alignment method is a property of the gene, and reporting it is more honest than picking one and not saying.

## The checks that caught real failures

Every tool in this chain can fail quietly. These are the ones that caught something, with the numbers that made it visible:

- **A sharp mode in the length distribution is not an allele.** 14,646 of 34,269 hits were exactly 776 aa; every one of them ends 2–3 bp from a contig edge. 89.7 % of all hits are cut by an assembly boundary.
- **Structural completeness is not usable sequence.** 27.2 % of otherwise complete genes carry N runs from scaffold gaps — one was 57 % N. Those survive dereplication as their own tip, on a branch supported by where the gap falls.
- **Zero constant columns means a broken file, not a lucky dataset.** Esp protein is ~99 % conserved. A broken back-translation gave 2,298 of 2,298 columns informative and no constant sites; the correct one had 46.4 % constant.
- **`trimal -cons 30` silently overrides a strict `-gt`.** `-gt 0.8` alone kept 3,637 columns; `-gt 0.8 -cons 30` kept 5,588. Do not combine them and believe you trimmed hard.
- **Where the gaps are matters more than how many.** The genus-wide alignment was 73.9 % gaps, which looks fatal, but they sat in columns that trimming removes: at ≥80 % occupancy, 1,206 informative sites remained.
- **Choose the model by BIC, not AIC.** AIC preferred `GTR+I+G4` over `GTR+G4` for 3.95 log-likelihood units and one extra parameter, with `+I` importance 0.0000 — `+I` and `+G` both model rate heterogeneity and steal signal from each other.
- **An unresolved tree may be the answer.** If the PHI recombination test is positive, different parts of the gene have different histories and no single tree represents them. Low support is then the correct result, not a shortage of data: report a network. And report `p < 0.001`, never `p = 0`.
- **Silent exits worth counting around:** `seqkit grep -n` returns zero sequences with no error when the pattern is not the whole header; `vsearch` reports `0 nt in 0 seqs` and exits 0 on empty input; IQ-TREE writes `.treefile` *before* computing support, so its existence does not mean the run finished.

## Reading a cluster of identical sequences from different species

At 99 % identity over a ~5 kb gene, the same allele in two species is either **recent horizontal transfer** or a **mislabelled genome**, and the alignment cannot tell you which.

Check it independently with ANI against reference genomes — **and then at the level of the contig carrying the gene**. A contaminating contig inside an otherwise correctly labelled assembly looks exactly like transfer until you ask which species the contig itself belongs to. A contig equidistant from several species that carries the gene is a candidate for the *vehicle* rather than the host.

## Why collapse unsupported branches

A fully resolved drawing asserts a resolution the data may not contain, and the reader cannot tell which branches are guesses. Collapsing the unsupported ones into polytomies puts the uncertainty into the picture: every bifurcation left is one the data support, and the fans show where they do not. The caption must still state the threshold (default 70).

The scale bar is **off by default**: with one divergent lineage, drawing to branch length compresses everything else into an unreadable blob (one branch of 0.39 substitutions/site against a mean internal branch of 0.0025). `SCALED=1` draws to scale — say in the caption which one you did.

## Citations these choices commit you to

MAFFT (Katoh & Standley 2013) · trimAl (Capella-Gutiérrez 2009) · vsearch (Rognes 2016) · ModelTest-NG (Darriba 2020) · RAxML 8 (Stamatakis 2014) · IQ-TREE (Minh 2020) with ModelFinder (Kalyaanamoorthy 2017) and UFBoot (Hoang 2018) · SH-aLRT (Guindon 2010) · PHI test (Bruen 2006) · ggtree (Yu 2017).
