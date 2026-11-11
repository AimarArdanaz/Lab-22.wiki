# Installing the `bioinfo` environment (Windows / Mac / Linux)

All [Dry Lab](Dry-Lab) pipelines assume you're working in a **Unix** (bash) terminal with a **micromamba** environment called `bioinfo` that has the command-line tools installed (bowtie2, samtools, sra-tools...). This page explains how to get there from scratch, on both Windows and Mac/Linux.

> **micromamba or conda? You only need one.**
> This page uses **micromamba**; the [Bioinformatics from Scratch](Bioinformatics-from-Scratch) course uses **conda (Miniforge)** ([Module 0](Course-Module-0-Setup)). Both install the same packages from conda-forge and bioconda, and the commands are the same: just swap `micromamba` for `conda`.
>
> | | conda (Miniforge) | micromamba |
> |---|---|---|
> | What it is | Full installer: conda itself (written in Python) + a `base` environment with Python | A single small program (C++), no `base` environment and no Python needed |
> | Size and speed | Larger install; fast enough today (recent conda uses the mamba solver) | Very light and fast to install; good for servers, clusters and containers |
> | Packages | conda-forge + bioconda | The same packages, same channels |
> | Commands | `conda create / install / activate` | Same syntax: `micromamba create / install / activate` |
> | Where environments live | `~/miniforge3/envs/` | `~/micromamba/envs/` (by default) |
> | Best for | Learning: most tutorials and Stack Overflow answers use `conda` | Quick setups on a new machine or a remote server |
>
> - **Already did the course?** Skip step 2 and keep using conda. Add the pipeline tools to the `bioinfo` environment you already have: `conda install -n bioinfo -c conda-forge -c bioconda sra-tools bowtie2 samtools barrnap seqkit entrez-direct ncbi-datasets-cli unzip`, then `conda activate bioinfo`.
> - **Starting from zero, only for the Dry Lab pipelines?** Follow this page as written.
> - **Avoid installing both.** Each one would create its own, different `bioinfo` environment, and it becomes unclear which one is active.

## Why Windows needs an extra step

Almost all bioinformatics software (bowtie2, samtools, sra-tools, barrnap, seqkit...) is written for Linux/Unix and installed via **conda/bioconda**, which doesn't exist natively on Windows.

- **Mac / Linux**: the Terminal is already a Unix terminal. Skip straight to step 2 (installing micromamba).
- **Windows**: PowerShell/CMD are not Unix, so first you install **WSL** (Windows Subsystem for Linux) — a real Linux distribution (Ubuntu) running inside Windows, with access to your Windows drives at `/mnt/c/...`. From there, it's exactly the same procedure as on Mac/Linux.

## 1. (Windows only) Install WSL

In **PowerShell as administrator**:

```powershell
wsl --install
```

Restart your computer if prompted. On restart, an Ubuntu window will open asking you to create a Linux username and password (they don't have to match your Windows ones). From here on, every time you want to work, open a terminal and run:

```powershell
wsl
```

and you're inside Ubuntu. (Tip: install [VS Code](https://code.visualstudio.com/download?_exp_download=fb315fc982) or **Windows Terminal** from the Microsoft Store for a nicer experience, with tabs.)

## 2. Install micromamba

Micromamba is a conda-compatible package manager that's much faster and lighter — no need to install all of Anaconda.

Inside your Unix terminal (WSL on Windows, or Terminal on Mac/Linux):

```bash
curl -L micro.mamba.pm/install.sh | bash
```

It will ask where to install it (press Enter to accept the default) and whether you want to initialize the shell — say **yes**. This adds a hook to your `~/.bashrc` so the `micromamba` command is available in every new terminal. Close and reopen the terminal (or `source ~/.bashrc`) for it to take effect.

Check that it works:

```bash
micromamba --version
```

## 3. Create the `bioinfo` environment

```bash
micromamba create -n bioinfo -c conda-forge -c bioconda \
    sra-tools bowtie2 samtools barrnap seqkit entrez-direct ncbi-datasets-cli unzip
```

This installs, in one go, the tools used by the current Dry Lab pipelines. If a future script needs something else, add it without having to recreate the environment:

```bash
micromamba install -n bioinfo -c conda-forge -c bioconda <package>
```

## 4. Activate the environment

Every time you open a new terminal and are going to run Dry Lab code:

```bash
micromamba activate bioinfo
```

The prompt should change to show `(bioinfo)` at the start. Check the tools are on the PATH:

```bash
which bowtie2 samtools prefetch fasterq-dump
```

## 5. (Windows only) Working with your files

Your Windows drives are mounted inside WSL at `/mnt/c/`, `/mnt/d/`, etc. For example:

```bash
cd "/mnt/c/AA bioinfo tesis/Secuencias/rnaseq_F1"
```

To edit files directly with VS Code over WSL (recommended, avoids permission/performance issues), install Microsoft's **WSL** extension and open the folder with `code .` from inside the WSL terminal.

## 6. Try it out with a real pipeline

With the environment activated and inside the pipeline's folder:

```bash
micromamba activate bioinfo
cd "/mnt/c/AA bioinfo tesis/Secuencias/rnaseq_F1"
python pipeline_single_end.py srr_list.txt
```

See [RNA-seq: SRA to WIG](RNAseq-SRA-to-WIG) for the details of what it does and which variables to configure before running it.

## Quick day-to-day summary

Once everything is installed (steps 1–3 are done **once**), each work session is just:

```bash
wsl                        # (Windows only) enter Ubuntu
micromamba activate bioinfo
cd "/mnt/c/your/folder"
python your_script.py ...
```
