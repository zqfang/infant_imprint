# Baseline immune architecture in early life shapes antiviral immunity to influenza

![summary](./aeh3164-03-fig0-summary-biorender.jpeg)




Single-cell analysis code for the manuscript:

> **Baseline immune architecture in early life shapes antiviral immunity to influenza**
>
> Yupeng Feng†, Zhuoqing Fang†, Allison R. Burrell, Daniel C. Payne, Sara Spranger, Andrea N. Loes, Huibin Lv, Yanli Wang, Brendon White, Nathaniel I. Bloom, Mengyun Hu, Zuolin Cheng, Xuhuai Ji, Jessica Traenkner, Matthew D. Pauly, Ruchir Rastogi, Meredith J. Shephard, Florian Wimmers, Vasanthi Avadhanula, Pedro A. Piedra, Holden T. Maecker, Nicholas C. Wu, Anice C. Lowen, Jesse D. Bloom, Seema S. Lakdawala, Nadine Rouphael, Mary A. Staat, Bali Pulendran\*
>
> † Equal contribution. \* Corresponding author.






## Contents

| Folder | Data | Analysis |
|---|---|---|
| [`scRNA-seq/`](scRNA-seq) | PBMC scRNA-seq (BD Rhapsody), infants and adults | QC, integration, differential expression, pathway enrichment, ISG signatures, CD14⁺ monocyte states |
| [`parse-seq/`](parse-seq) | Nasal scRNA-seq (Parse Evercode), infants | Cell–cell communication (CellChat, NicheNet) |
| [`multiome/`](multiome) | Published PBMC RNA + ATAC multiome from infants, Wimmers *et al.* 2023 | Monocyte states, peak calling, transcription factor motif activity |

This repository covers the single-cell analyses only. NULISA-seq, CyTOF and antibody analyses are not included.

## Notebooks

Notebooks are listed in the order they should be run. This differs from the file numbering in a few places.

### `scRNA-seq/`: PBMC

BD Rhapsody data come from two experiments, named `p252` (main longitudinal dataset) and `p408` (additional baseline samples) in the code.

**1. Preprocessing and annotation**

| Notebook | Purpose |
|---|---|
| [`0b.read_scanpy_scrublet`](scRNA-seq/0b.read_scanpy_scrublet.ipynb) | Merge lanes, remove multiplet and undetermined sample tags, score doublets with Scrublet |
| [`0a.seurat`](scRNA-seq/0a.seurat.ipynb) | Build the Seurat object, add sample metadata, filter cells |
| [`1.2.combined-clustering-BDRapsody`](scRNA-seq/1.2.combined-clustering-BDRapsody.ipynb) | Harmony integration by donor, UMAP, cluster markers, cell type annotation. Writes `srt_p252_all_5.rds`, the input to all differential expression notebooks |

**2. Differential expression, single-cell level** (Wilcoxon, `presto`)

| Notebook | Comparison |
|---|---|
| [`3.1-adult…individual-level`](scRNA-seq/3.1-adult-clusters.DEG.GSEA.individual-level.ipynb) | Each adult: days 1, 3, 7, 14, 30 vs day −1 |
| [`3.2-adult…ORA`](scRNA-seq/3.2-adult-clusters.DEG.GSEA.ORA.ipynb) | Adults pooled, same time points, with pathway over-representation |
| [`3.3-infant…individual-level`](scRNA-seq/3.3-infant-clusters.DEG.GSEA-Flu-vs-pre.individual-level.ipynb) | Each infant: post-infection windows vs pre-infection, and infant vs adult DEG counts (needs `3.1`) |
| [`3.5-infant…timewindown_flu`](scRNA-seq/3.5-infant-clusters.DEG.GSEA_timewindown_flu.ipynb) | Infants pooled by time window vs pre-infection, with pathway over-representation |
| [`3.6-infant…Flu-COVID-RSV-vs-pre`](scRNA-seq/3.6-infant-clusters.DEG.GSEA.ORA-Flu-COVID-RSV-vs-pre.ipynb) | Influenza, SARS-CoV-2, OC43 and RSV vs uninfected baseline |

**3. Differential expression, donor level** (pseudobulk, `DESeq2`)

| Notebook | Comparison |
|---|---|
| [`2.9…adult-flu-compare-timepoints`](scRNA-seq/2.9.psudobulk-adult-flu-compare-timepoints.ipynb) | Adults: each time point vs day −1, paired by donor. Run first, because `2.8.1` and `2.8.4` reuse its pathway order |
| [`2.8.1…diStage-PAIRED`](scRNA-seq/2.8.1.psudobulk-infant-flu-compare-diStage-PAIRED.ipynb) | Infants: acute and convalescent vs pre-infection, paired by donor |
| [`2.8.4…PAIRED.time-window`](scRNA-seq/2.8.4.psudobulk-infant-flu-compare-diStage-PAIRED.time-window.ipynb) | Infants: each post-infection time window vs pre-infection, paired by donor |
| [`4.pseudobulk_ISG_modue`](scRNA-seq/4.pseudobulk_ISG_modue.ipynb) | ISG expression and module scores in CD14⁺ monocytes, adults vs infants (needs `2.8.4` and `2.9`) |

**4. CD14⁺ monocyte states**

| Notebook | Purpose |
|---|---|
| [`5.clustering_in_scanpy-fulldataset`](scRNA-seq/5.clustering_in_scanpy-fulldataset.ipynb) | Integrate `p252` and `p408`, cluster all PBMCs, extract CD14⁺ monocytes |
| [`6.mono_p408+252_subclustering_scanpy`](scRNA-seq/6.mono_p408%2B252_subclustering_scanpy.ipynb) | First-pass monocyte subclustering |
| [`7.mono_c9c11_subclust_annot_corr`](scRNA-seq/7.mono_c9c11_subclust_annot_corr.ipynb) | Remove contaminating clusters, recluster, annotate five states (ISG⁺, Pro-inflammatory, Neutral, Refractory, DC-like), correlate baseline frequencies with peak viral load and plasma IFN-α |

### `parse-seq/`: nasal cells

| Notebook | Purpose |
|---|---|
| [`7.1 cellchat.preprocess`](parse-seq/7.1%20cellchat.preprocess.ipynb) | Infer ligand–receptor communication for each infection group |
| [`7.3 cellchat_exploratory`](parse-seq/7.3%20cellchat_exploratory.ipynb) | Compare communication networks between groups |
| [`4.0 nichenet_epi_to_myeloid`](parse-seq/4.0%20nichenet_epi_to_myeloid.ipynb) | Rank ligands from epithelial and lymphoid cells that explain the myeloid response, influenza vs control |

### `multiome/`: published infant multiome

| Notebook | Purpose |
|---|---|
| [`00.build.multiome.object`](multiome/00.build.multiome.object.ipynb) | Build a joint RNA + ATAC object from 43 libraries on a shared peak set |
| [`01.check_call_peaks`](multiome/01.check_call_peaks.ipynb) | Filter cells, call peaks per cell type (MACS3), compute chromVAR motif activity |
| [`03-CD14mono-subsets`](multiome/03-CD14mono-subsets.ipynb) | Initial CD14⁺ monocyte clustering |
| [`05b_Mono_classical_MRVI_integration`](multiome/05b_Mono_classical_MRVI_integration-noplate.ipynb) | Integrate with a reference monocyte dataset (MrVI) and transfer state labels |
| [`06b_mono-clust-final`](multiome/06b_mono-clust-final-noplate.ipynb) | Final monocyte clustering and annotation |
| [`07.mono_call_peaks`](multiome/07.mono_call_peaks.ipynb) | Call peaks and compute motif activity per monocyte state |
| [`08b_ISGmono_IFNa_correlation`](multiome/08b_ISGmono_IFNa_correlation-noplate.ipynb) | Correlate monocyte state frequencies with plasma IFN-α and nasal SARS-CoV-2 viral load |
| [`09b.signac…cor+SPI1`](multiome/09b.signac-GRCh38_dar_dam-Mono-psudo_bulk_cor%2BSPI1.ipynb) | ATAC embedding and correlation between IRF, STAT, AP-1, NF-κB and C/EBP motif activity |

`01` is run in two passes: the filtering and peak-calling cells first, then the cells that load the monocyte annotation after `06b` has produced it.

## Key parameters

Pseudobulk fold changes are the unshrunken estimates from `DESeq2::results()`. `lfcShrink()` is not used.

## Data

| Data | Source |
|---|---|
| Data generated in this study | GSE347818 |
| Infant PBMC multiome | GEO [GSE239799](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE239799) (Wimmers *et al.*, *Cell* 2023, [doi:10.1016/j.cell.2023.08.044](https://doi.org/10.1016/j.cell.2023.08.044)) |
| Blood Transcription Modules | Li *et al.*, *Nat Immunol* 2014 |
| ISG categories | Mostafavi *et al.*, *Cell* 2016, Table S3 |
| NicheNet networks (human, v2) | [NicheNet](https://github.com/saeyslab/nichenetr) |

## Software

| Environment | Main packages |
|---|---|
| R 4.5.3 | Seurat 5.4.0, Signac 1.17.1, harmony 2.0.5, presto 1.0.0, DESeq2 1.50.2, clusterProfiler 4.18.4, chromVAR 1.32.0, JASPAR2022, nichenetr 2.2.1, CellChat 2.2.0, ComplexHeatmap 2.26.1 |
| R 4.2.2 | CellChat (`7.1` only) |
| Python 3.13 | scanpy 1.12, rapids_singlecell 0.16.1, scvi-tools 1.4.2, MACS3 3.0.4 |

Notebooks `5`–`7` in `scRNA-seq/` and `05b` in `multiome/` need an NVIDIA GPU. The multiome object is over 50 GB, so `multiome/00` and `01` need a high-memory machine.

## Before you run

These notebooks are the analysis record for the manuscript, not a packaged pipeline.

- **Paths:** file paths are relative to the original project folders, and a few are absolute (for example `PROJ` in `multiome/00` and `macs2.path` in `multiome/01` and `07`). Update them for your system.
- **Intermediate files:** some inputs were made by steps that are not in this repository, including the `p408` object, the Leiden labels loaded in `1.2`, the infant pseudobulk counts (`srt_p252_infant_flu_pseudo_bulk.rds`), the annotated nasal object (`nasal_seurat.rds`) and the reference monocyte dataset used in `05b`.
- **Cell order:** some notebooks include exploratory cells that were run out of order, notably `scRNA-seq/7`. The final monocyte annotation from that notebook is `mono14_c9c11_annotated_c3split.h5ad`.
- **Notebook names:** text inside some notebooks refers to other notebooks by their original file names.

## Citation

If you use this code, please cite the manuscript above. The reference will be updated on publication.

## Contact

Please open a GitHub issue with questions about the code.
