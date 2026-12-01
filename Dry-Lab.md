# 💻 Dry Lab

Code and analysis pipelines for the lab. Each project/analysis has its own page, with the full code `.md` living in the [repo](Lab-22-repository) and this page as a summary + link.

⚙️ Before running anything: [Install bioinfo environment](Install-bioinfo-environment) (Windows/Mac/Linux).

## Pipelines

- [Microbiome Analysis](Microbiome-Analysis) — 16S rRNA pipeline for the synthetic microbial community (SkinCom)
- [RNA-seq: SRA to WIG](RNAseq-SRA-to-WIG) — SRA download, alignment with Bowtie2, and stranded WIG generation for JBrowse (paired-end and single-end)
- [Full-length *esp* Phylogeny](Esp-Phylogeny) — whole-gene tree of *esp* across the genus *Enterococcus*: completeness filtering of sweep hits and two independent tree pipelines (DNA→RAxML, protein→codon→IQ-TREE) to compare topologies
- [Gel Band Sizing](Gel-Band-Sizing) — `measure_gel.py`: detects bands in an agarose gel photo and estimates their size from the ladder (log-linear fit, GeneRuler reference bands anchored by brightness)

## Training

- [Bioinformatics from Scratch](Bioinformatics-from-Scratch) — introductory course (modules 0-5 + final project). Start here if you have never used a terminal.

*(More will be added as new code is uploaded.)*
