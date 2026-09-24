# Instalar el entorno `bioinfo` (Windows / Mac / Linux)

Todos los pipelines de [Dry Lab](Dry-Lab) asumen que trabajas en una terminal **Unix** (bash) con un entorno **micromamba** llamado `bioinfo` que tiene instaladas las herramientas de línea de comandos (bowtie2, samtools, sra-tools...). Esta página explica cómo llegar a ese punto partiendo de cero, tanto en Windows como en Mac/Linux.

## Por qué en Windows hace falta un paso extra

Casi todo el software de bioinformática (bowtie2, samtools, sra-tools, barrnap, seqkit...) está escrito para Linux/Unix y se instala vía **conda/bioconda**, que no existe de forma nativa en Windows.

- **Mac / Linux**: la Terminal ya es una terminal Unix. Vas directo al paso 2 (instalar micromamba).
- **Windows**: PowerShell/CMD no son Unix, así que primero instalas **WSL** (Windows Subsystem for Linux) — una distribución Linux real (Ubuntu) que corre dentro de Windows, con acceso a tus discos de Windows en `/mnt/c/...`. A partir de ahí, es exactamente el mismo procedimiento que en Mac/Linux.

## 1. (Solo Windows) Instalar WSL

En **PowerShell como administrador**:

```powershell
wsl --install
```

Reinicia el ordenador si te lo pide. Al reiniciar se abrirá una ventana de Ubuntu pidiéndote crear un usuario y contraseña de Linux (no tienen por qué coincidir con los de Windows). A partir de aquí, cada vez que quieras trabajar, abres una terminal y ejecutas:

```powershell
wsl
```

y ya estás dentro de Ubuntu. (Tip: instala [[VScode](url)](https://code.visualstudio.com/download?_exp_download=fb315fc982)o **Windows Terminal** desde la Microsoft Store para una experiencia más cómoda, con pestañas.)

## 2. Instalar micromamba

Micromamba es un gestor de paquetes compatible con conda pero mucho más rápido y ligero — no hace falta instalar Anaconda entera.

Dentro de tu terminal Unix (WSL en Windows, o Terminal en Mac/Linux):

```bash
curl -L micro.mamba.pm/install.sh | bash
```

Te preguntará dónde instalarlo (Enter para aceptar el valor por defecto) y si quieres inicializar el shell — di que **sí**. Esto añade un hook a tu `~/.bashrc` para que el comando `micromamba` esté disponible en cada terminal nueva. Cierra y vuelve a abrir la terminal (o `source ~/.bashrc`) para que surta efecto.

Comprueba que funciona:

```bash
micromamba --version
```

## 3. Crear el entorno `bioinfo`

```bash
micromamba create -n bioinfo -c conda-forge -c bioconda \
    sra-tools bowtie2 samtools barrnap seqkit entrez-direct ncbi-datasets-cli unzip
```

Esto instala de una vez las herramientas que usan los pipelines actuales de Dry Lab. Si en el futuro un script nuevo necesita algo más, se añade sin tener que recrear el entorno:

```bash
micromamba install -n bioinfo -c conda-forge -c bioconda <paquete>
```

## 4. Activar el entorno

Cada vez que abras una terminal nueva y vayas a ejecutar código de Dry Lab:

```bash
micromamba activate bioinfo
```

El prompt debería cambiar mostrando `(bioinfo)` al principio. Comprueba que las herramientas están en el PATH:

```bash
which bowtie2 samtools prefetch fasterq-dump
```

## 5. (Solo Windows) Trabajar con tus archivos

Tus discos de Windows están montados dentro de WSL en `/mnt/c/`, `/mnt/d/`, etc. Por ejemplo:

```bash
cd "/mnt/c/AA bioinfo tesis/Secuencias/rnaseq_F1"
```

Para editar con VS Code directamente sobre archivos de WSL (recomendado, evita problemas de permisos/rendimiento), instala la extensión **WSL** de Microsoft y abre la carpeta con `code .` desde dentro de la terminal WSL.

## 6. Probar con un pipeline real

Con el entorno activado y dentro de la carpeta del pipeline:

```bash
micromamba activate bioinfo
cd "/mnt/c/AA bioinfo tesis/Secuencias/rnaseq_F1"
python pipeline_single_end.py lista_srr.txt
```

Ver [RNA-seq: SRA a WIG](RNAseq-SRA-a-WIG) para el detalle de qué hace y qué variables configurar antes de lanzarlo.

## Resumen rápido para el día a día

Una vez instalado todo (pasos 1–3 se hacen **una sola vez**), cada sesión de trabajo es solo:

```bash
wsl                        # (solo Windows) entra a Ubuntu
micromamba activate bioinfo
cd "/mnt/c/tu/carpeta"
python tu_script.py ...
```
