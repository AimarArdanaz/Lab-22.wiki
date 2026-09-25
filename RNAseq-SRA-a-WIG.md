# RNA-seq: SRA → Bowtie2 → WIG (para JBrowse)

Descarga automática de accessions SRA, alineamiento contra un genoma de referencia con Bowtie2 y generación de cobertura en formato WIG (separada por hebra) lista para cargar en JBrowse2.

📄 Código: [`rnaseq_F1/`](https://github.com/AimarArdanaz/Lab-22/tree/main/rnaseq_F1)
- [`pipeline_paired_end.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/rnaseq_F1/pipeline_paired_end.py) — para runs paired-end (`_1`/`_2`)
- [`pipeline_single_end.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/rnaseq_F1/pipeline_single_end.py) — para runs single-end
- [`wig_utils.py`](https://github.com/AimarArdanaz/Lab-22/blob/main/rnaseq_F1/wig_utils.py) — funciones compartidas de separación por hebra y BAM→WIG (lo importan los dos scripts anteriores; debe estar en la misma carpeta)

## Qué hace cada paso

1. **Descarga**: `prefetch <SRR>` → `.sra`
2. **Extracción**: `fasterq-dump` → FASTQ (`_1`/`_2` en paired-end, único archivo en single-end)
3. **Alineamiento**: `bowtie2` contra el índice de referencia (`REF_INDEX`) → SAM
4. **Orden e indexado**: `samtools view -F 4` (descarta no-mapeados) → `samtools sort` → `samtools index` → BAM ordenado
5. **Cobertura por hebra → WIG**: usa el FLAG del BAM para separar reads en hebra + / − y genera un `variableStep` WIG por hebra (o uno solo si `LIBRARY_STRAND = "unstranded"`)
6. **Limpieza**: borra SAM/FASTQ/carpeta `.sra` intermedios (configurable)

Todo corre en bucle sobre una lista de accessions (un `SRR...` por línea en un `.txt`), con log con timestamp por ejecución.

## Requisitos (en el PATH)

- `sra-tools` (`prefetch`, `fasterq-dump`) ≥ 3.x
- `bowtie2`
- `samtools`

Todos disponibles en el entorno `bioinfo` (micromamba).

## Configuración (editar cabecera del script)

| Variable | Qué es |
|---|---|
| `REF_INDEX` | Prefijo del índice Bowtie2 del genoma de referencia (ej. `../F1_index`, generado con `bowtie2-build` a partir del FASTA — ver genoma F1 de *Enterococcus faecalis* 64818-F1) |
| `THREADS` | Nº de hilos para fasterq-dump / bowtie2 / samtools |
| `LIBRARY_STRAND` | `fr-firststrand` (kit dUTP/TruSeq Stranded, el habitual), `fr-secondstrand` (kit Ligation, poco habitual) o `unstranded`. Si no sabes cuál usaste: `infer_experiment.py` de RSeQC sobre un BAM ya generado |
| `NORMALIZE_CPM` | `True` normaliza cobertura a CPM en vez de profundidad cruda (para comparar muestras con distinta profundidad) |
| `KEEP_FASTQ` / `KEEP_SRA` | Conservar o no los intermedios tras alinear |

## Uso

```bash
# lista_srr.txt: un accession SRR por línea
python pipeline_paired_end.py lista_srr.txt
python pipeline_single_end.py lista_srr.txt
```

## Por qué separar por hebra

En genomas bacterianos muy compactos (genes solapados, antisentido frecuente — como en islas de patogenicidad tipo la PAI de *E. faecalis* con *esp*), sin separar por hebra no se puede saber si la señal de cobertura pertenece al gen de interés o a algo solapante en la hebra opuesta. Detalle completo en las cabeceras de `wig_utils.py`.

## Salida → JBrowse2

Por cada accession: `<SRR>_sorted.bam` (+ `.bai`) y uno o dos `.wig` (hebra + / −, o total si `unstranded`). Cárgalos como tracks junto a la anotación (`genes_sorted.view.gff3.gz`) del genoma de referencia.
