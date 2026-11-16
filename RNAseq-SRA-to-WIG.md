# RNA-seq: SRA → Bowtie2 → WIG (for JBrowse)

Automatic download of SRA accessions, alignment against a reference genome with Bowtie2, and generation of coverage in WIG format (split by strand) ready to load into JBrowse2.

📄 Code: [`rnaseq_F1/`](https://github.com/AimarArdanaz/Lab-22/tree/main/rnaseq_F1)
- [`pipeline_paired_end.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/rnaseq_F1/pipeline_paired_end.py) — for paired-end runs (`_1`/`_2`)
- [`pipeline_single_end.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/rnaseq_F1/pipeline_single_end.py) — for single-end runs
- [`wig_utils.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/rnaseq_F1/wig_utils.py) — shared functions for strand splitting and BAM→WIG (imported by the two scripts above; must be in the same folder)
- [`normalize_cpm.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/rnaseq_F1/normalize_cpm.py) — rescales WIG files that already exist to CPM and writes BigWig tracks, see [CPM normalization](#cpm-normalization-comparing-samples-by-eye)

## What each step does

1. **Download**: `prefetch <SRR>` → `.sra`
2. **Extraction**: `fasterq-dump` → FASTQ (`_1`/`_2` for paired-end, a single file for single-end)
3. **Alignment**: `bowtie2` against the reference index (`REF_INDEX`) → SAM
4. **Sorting and indexing**: `samtools view -F 4` (discards unmapped) → `samtools sort` → `samtools index` → sorted BAM
5. **Stranded coverage → WIG**: uses the BAM's FLAG to split reads into strand + / − and generates a `variableStep` WIG per strand (or a single one if `LIBRARY_STRAND = "unstranded"`)
6. **Cleanup**: deletes intermediate SAM/FASTQ/`.sra` folder (configurable)

Everything runs in a loop over a list of accessions (one `SRR...` per line in a `.txt` file), with a timestamped log per run.

## Requirements (on the PATH)

- `sra-tools` (`prefetch`, `fasterq-dump`) ≥ 3.x
- `bowtie2`
- `samtools`

All available in the `bioinfo` environment (micromamba).

## Configuration (edit the script header)

| Variable | What it is |
|---|---|
| `REF_INDEX` | Prefix of the reference genome's Bowtie2 index (e.g. `../F1_index`, built with `bowtie2-build` from the FASTA — see the F1 genome of *Enterococcus faecalis* 64818-F1) |
| `THREADS` | Number of threads for fasterq-dump / bowtie2 / samtools |
| `LIBRARY_STRAND` | `fr-firststrand` (dUTP/TruSeq Stranded kit, the usual one), `fr-secondstrand` (Ligation kit, uncommon) or `unstranded`. If you don't know which you used: RSeQC's `infer_experiment.py` on an already-generated BAM |
| `NORMALIZE_CPM` | `True` normalizes coverage to CPM instead of raw depth (for comparing samples with different depth) |
| `KEEP_FASTQ` / `KEEP_SRA` | Whether to keep the intermediates after aligning |

## Usage

```bash
# srr_list.txt: one SRR accession per line
python pipeline_paired_end.py srr_list.txt
python pipeline_single_end.py srr_list.txt
```

## CPM normalization: comparing samples by eye

The WIG files the pipelines write are **raw coverage**: how many reads cover each base. That number depends on how deeply the sample was sequenced. In this dataset the depth goes from **1.3 to 49 million mapped reads — a 38× difference**, so a track twice as tall as another one may be so only because it was sequenced twice as deeply.

Two ways to fix it:

- **Before generating the tracks:** set `NORMALIZE_CPM = True` in the pipeline header.
- **After the fact**, without realigning anything: [`normalize_cpm.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/rnaseq_F1/normalize_cpm.py). This is the useful one when the WIG files already exist, as realigning 44 samples to change a scale factor is hours of work for nothing.

```bash
python3 normalize_cpm.py                             # every sample
python3 normalize_cpm.py SRR13200548 SRR32481956     # only those
```

It walks the `biofilm/` and `no_biofilm/` folders, and for each `SRR*` run:

1. Counts mapped reads with `samtools idxstats` (reads the `.bai` index, so it is instant).
2. Computes the factor **1e6 / mapped reads**, on the whole BAM, **both strands together** — the same thing `compute_scale_factor()` in `wig_utils.py` does, so the + and − strands of one sample stay on the same scale.
3. Multiplies every value in the WIG by that factor and converts the result to BigWig with `wigToBigWig`.

Output: `bw_cpm/<SRR>_plus_cpm.bw` and `bw_cpm/<SRR>_minus_cpm.bw`. **Nothing that already exists is modified** — the original WIG files stay as they are.

Extra requirement: `wigToBigWig` (`conda install -c bioconda ucsc-wigtobigwig`).

### What CPM does not fix

Worth keeping in mind before reading anything into the tracks:

- **Mappability bias between batches.** Some runs align at 95–98 % against F1 and others at 82–91 %. CPM does not correct that.
- **Library composition.** If a sample is dominated by rRNA, the CPM of every other gene drops even though its real expression did not change.
- **CPM is for looking at comparable profiles, not for calling differential expression.** For that: count per gene and normalize with DESeq2.

## Why split by strand

In very compact bacterial genomes (overlapping genes, frequent antisense — as in pathogenicity islands like the *E. faecalis* PAI with *esp*), without splitting by strand you can't tell whether the coverage signal belongs to the gene of interest or to something overlapping on the opposite strand. Full detail in the headers of `wig_utils.py`.

## Output → JBrowse2

For each accession: `<SRR>_sorted.bam` (+ `.bai`) and one or two `.wig` files (strand + / −, or total if `unstranded`). Load them as tracks alongside the reference genome's annotation (`genes_sorted.view.gff3.gz`).
