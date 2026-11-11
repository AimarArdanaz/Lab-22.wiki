# Bioinformatics from Scratch: from the Terminal to Gene Prevalence

A hands-on course for life scientists who have never programmed. It runs on **macOS** and goes step by step from opening the Terminal to a full, reproducible analysis: **how prevalent are genes encoding amyloid-forming surface proteins (such as `bap` and `esp`) in genomes of clinical bacterial strains?**

Each lesson has a goal, commands to copy and run, and an exercise. Solutions are in [`solutions.md`](Course-Solutions).

## Who this is for

- Biologists, biotechnologists and microbiologists starting with bioinformatics.
- No previous programming experience needed.
- You need a Mac (Apple Silicon or Intel) and an internet connection.

## Course map

| # | Module | Lesson | What you learn |
|---|---|---|---|
| 0 | Setup | [Prepare your Mac](Course-Module-0-Setup) | Terminal, conda, a code editor |
| 1 | Terminal | [Navigating](Course-Module-1-Terminal#lesson-1-navigating-the-file-system) | `pwd`, `ls`, `cd`, `mkdir` |
| 2 | Terminal | [Creating and reading files](Course-Module-1-Terminal#lesson-2-creating-and-reading-files) | `cat`, `head`, `wc`, `grep` on a FASTA file |
| 3 | Terminal | [Copy, move, delete](Course-Module-1-Terminal#lesson-3-copying-moving-and-deleting) | `cp`, `mv`, `rm`, wildcards |
| 4 | Terminal | [Redirection and pipes](Course-Module-1-Terminal#lesson-4-redirection-and-pipes) | `>`, `>>`, `\|`, `cut`, `sort`, `uniq` |
| 5 | Terminal | [Your first script](Course-Module-1-Terminal#lesson-5-your-first-script) | Variables, arguments, `chmod` |
| 6 | Terminal | [Loops](Course-Module-1-Terminal#lesson-6-for-loops) | `for`, `while read` |
| 7 | Terminal | [Robust scripts](Course-Module-1-Terminal#lesson-7-conditionals-and-robust-scripts) | `if`, exit codes, `set -euo pipefail` |
| 8 | Terminal | [awk and sed](Course-Module-1-Terminal#lesson-8-awk-and-sed) | Processing tables and FASTA files |
| 9 | Tools | [conda environments](Course-Module-2-Tools#lesson-9-conda-environments) | Installing bioinformatics software |
| 10 | Tools | [seqkit](Course-Module-2-Tools#lesson-10-seqkit) | Inspecting and filtering sequences |
| 11 | Tools | [Downloading genomes](Course-Module-2-Tools#lesson-11-downloading-genomes-from-ncbi) | NCBI `datasets` |
| 12 | Tools | [Local BLAST](Course-Module-2-Tools#lesson-12-local-blast) | `makeblastdb`, `tblastn`, filtering hits |
| 13 | Tools | [Abricate](Course-Module-2-Tools#lesson-13-abricate-with-a-custom-database) | Custom gene database, presence/absence matrix |
| 14 | R | [R basics](Course-Module-3-R#lesson-14-r-basics) | Vectors, data frames, reading CSV files |
| 15 | R | [tidyverse](Course-Module-3-R#lesson-15-prevalence-with-the-tidyverse) | Prevalence by group |
| 16 | R | [Statistics](Course-Module-3-R#lesson-16-statistics-for-prevalence-data) | Confidence intervals, Fisher's test, multiple testing |
| 17 | R | [ggplot2](Course-Module-3-R#lesson-17-plots-with-ggplot2) | Bar charts and heatmaps for publication |
| 18 | Python | [Python basics](Course-Module-4-Python#lesson-18-python-basics) | Variables, lists, dictionaries, functions |
| 19 | Python | [Biopython](Course-Module-4-Python#lesson-19-biopython) | Parsing and translating sequences |
| 20 | Python | [pandas](Course-Module-4-Python#lesson-20-pandas) | From BLAST hits to a presence/absence matrix |
| 21 | Good practice | [Git and GitHub](Course-Module-5-Good-Practice#lesson-21-git-and-github) | Version control |
| 22 | Good practice | [Reproducible projects](Course-Module-5-Good-Practice#lesson-22-a-reproducible-project) | Folder structure, environments, logs |
| FP | All | [Final project](Course-Final-Project) | The full thesis pipeline |

Also available: a [command cheat sheet](Course-Cheat-Sheet) and the [exercise solutions](Course-Solutions).

## How to use this course

1. Do the lessons in order. Each one builds on the previous one.
2. Type the commands yourself rather than only reading them. Copy and paste is fine at first.
3. Work inside one folder, `~/learn`, so every path in the lessons works as written.
4. When something fails, read the error message carefully. It usually says exactly what went wrong.

## Where the files live

The course source (Markdown lessons and the example files in `data/`) is in the code repo: [`bioinfo-course/`](https://github.com/AimarArdanaz/Lab-22/tree/main/bioinfo-course). These wiki pages are a copy for easy reading; edit the repo first and then update the wiki.

## About the example data

All files in [`data/`](https://github.com/AimarArdanaz/Lab-22/tree/main/bioinfo-course/data) are **made up** for practice. The sequences are short invented fragments and the strain table is fictional. Real genomes are downloaded in [Lesson 11](Course-Module-2-Tools#lesson-11-downloading-genomes-from-ncbi).
