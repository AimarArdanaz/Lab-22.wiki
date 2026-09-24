# Microbiome Analysis — SkinCom 16S rRNA

Pipeline de análisis 16S rRNA de la comunidad microbiana sintética (9 especies, basada en Lekbua et al. 2024, *Cell Rep Methods* 4:100832), comparando **pHD17**, **Dbap** y **PF** (4 réplicas por condición, 12 muestras, secuenciación 16S).

📄 Documento completo y reproducible (entorno, base de datos de referencia, DADA2, taxonomía, filogenia, phyloseq, diversidad alfa/beta, composición, abundancia diferencial):
👉 [`Microbiome_Analysis.md`](https://github.com/AimarArdanaz/Lab-22/blob/main/Microbiome_Analysis.md)

## Resumen del flujo

1. Entorno y dependencias (conda/mamba)
2. Base de datos de referencia 16S
3. Recorte de primers (cutadapt)
4. DADA2: lecturas crudas → ASVs
5. Asignación taxonómica (SILVA + BLAST)
6. Árbol filogenético
7. Objeto phyloseq
8. Filtrado de calidad y prevalencia
9. Diversidad alfa / beta (Aitchison/CLR)
10. Curvas de rarefacción
11. Composición (barras, bubble plot, heatmap, Venn, UpSet)
12. Abundancia diferencial (LEfSe, ANOVA, ANCOM, ANCOM-BC2)

*(Índice completo con enlaces a cada sección en el documento del repo.)*
