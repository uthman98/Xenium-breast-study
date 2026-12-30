# Histology, microenvironment and multicellular architecture in breast cancer

Linking **H&E histology**, **single-cell spatial transcriptomics** and **tissue architecture** in one HER2-positive breast cancer section, using the public 10x Xenium breast cancer dataset with its matched H&E image.

> **Status:** analysis complete, report drafted. Portfolio project 2 of 3 (see [Related projects](#related-projects)).

---

## Summary

Three questions, one tissue section:

| Aim | Question | Headline result |
|---|---|---|
| 1 | What does a cell's **appearance** say about its molecular state? | H&E predicts expression-defined cell type at **0.54** balanced accuracy (chance 0.10, morphometric baseline 0.26); histology pretraining beats natural-image pretraining in every fold |
| 2 | Does a cell's **neighbourhood** predict its state? | Fibroblast state is predicted at **0.55** from neighbourhood + histology, against **0.26** for spatially matched random labels; myCAFs are determined by tumour proximity |
| 3 | Is the tissue built from recurring **multicellular niches**? | Ten reproducible niches whose arrangement recovers the in situ vs invasive distinction without any histological input |

All models are evaluated with **spatial block cross-validation**, **transcript-bleed controls** and **spatial permutation nulls**.

---

## Data

| Item | Detail |
|---|---|
| Dataset | 10x Genomics Xenium FFPE Human Breast Cancer, replicate 1 (public) |
| Tissue | One section containing both DCIS and invasive carcinoma, ER+/HER2+ |
| Transcriptomics | 313-gene panel, 167,780 segmented cells (164,000 after QC) |
| Histology | Post-Xenium H&E of the same section, with an alignment matrix |

---

## Methods

### Cell typing
Normalisation to 100 counts per cell, log1p, PCA (30 components), a 15-nearest-neighbour graph and Leiden clustering at resolution 0.5, giving **10 cell types** named from canonical markers. Mast cells, found later inside the fibroblast cluster, were separated into an eleventh type.

**Lesson learned the hard way:** Leiden cluster numbering changes between runs, which twice scrambled the cell-type names. The pipeline now clusters **once**, saves the labels, reloads them, and **verifies every name against its marker gene with an assertion** before anything downstream runs.

### H&E registration and image features
Xenium coordinates are mapped to H&E pixels through the inverse alignment matrix and centred on **nucleus centres** rather than estimated cell centroids. Each cell gets a 32 µm ("cell") and a 64 µm ("context") patch, embedded with two frozen ViT-B models of equal size: **Phikon** (pretrained on H&E) and **DINOv2** (pretrained on natural images). Cells whose patch contains no visible nucleus, detected by haematoxylin colour deconvolution, are flagged and excluded from image analyses but kept everywhere else.

### Evaluation design
This is the part that matters most, and it is deliberately conservative:

- **Spatial block cross-validation.** The tissue is cut into 1,000 µm blocks assigned to 5 folds, with a buffer removing training cells whose patch could overlap a test block. Neighbouring cells resemble each other, so a random split would leak.
- **Fair baselines.** A 3-feature size-and-staining baseline for Aim 1; distance-only and linear models for Aim 2. A deep model is only interesting if it beats these.
- **Balanced accuracy**, because class sizes range from 312 to 36,597 cells.
- **Multiple seeds** (SD ≤ 0.003), so reported differences exceed training noise.
- **Spatial permutation null.** Labels are toroidally shifted across the tissue, keeping their patchiness while breaking their link to the features. Structure-matched random labels score **0.26**, not the theoretical 0.20 — the realistic chance level.

### Transcript-bleed controls
Xenium assigns transcripts by position, so RNA from a touching cell can land in the wrong cell: 92% of fibroblasts carry tumour ERBB2 transcripts. Two controls run throughout:

1. **Partial correlations** against neighbours' expression of the same gene, separating cell-intrinsic signal from spill-over and from regionally shared states.
2. **Fibroblast-intrinsic gene filtering** before defining cell states, keeping only genes fibroblasts express at ≥ 50% of the highest other cell type.

The second control changed the conclusions: it dissolved a spurious state, revealed a population hidden by contamination, and reduced an earlier neighbourhood score from 0.53 to an honest 0.44.

### Models
- **Aim 1:** linear probe, k-NN and MLP for cell type; multi-output ridge regression for gene expression, against a cell-type oracle and a residual model; a CLIP-style contrastive model aligning image and expression without labels.
- **Aim 2:** neighbourhood composition at 30/60/120 µm plus distances; logistic regression, gradient boosting, MLP, a 3-layer GraphSAGE GNN on the cell graph, and fusion with Phikon features.
- **Aim 3:** k-means on 20-cell windows for cellular neighbourhoods, ARI for stability, and boundary-contact enrichment for architecture.

---

## Results

### Aim 1 — histology and molecular state
- **Cell type from H&E:** 0.51 (linear probe) and 0.54 (MLP) balanced accuracy; 0.71–0.73 for four lineages.
- **Histology pretraining matters:** Phikon 0.505 vs DINOv2 0.442 for cell patches, better in every fold at equal model size.
- **Context cuts both ways:** 64 µm patches help architecture-defined types (invasive tumour F1 0.81 → 0.86) and hurt scattered ones (endothelium 0.51 → 0.44).
- **Gene expression** is predicted mainly *through* identity: median r 0.26, against 0.35 for a cell-type oracle. The image wins where labels are blind — adipocytes (ADIPOQ +0.34 over the oracle), fat-associated fibroblasts, mast cells.
- **Without any labels,** a contrastive model matched supervised cell typing (0.520 vs 0.516).

### Aim 2 — microenvironment and cell state
Five bleed-robust fibroblast states: myCAF, CXCL12+ iCAF, SFRP4+ stromal, LRRC15+ matrix CAF, adipose-associated.

- **myCAFs track tumour proximity:** 75% within 50 µm of a tumour cell, at DCIS ducts and the invasive front alike, consistent with induction by tumour-derived signalling rather than an artefact of the myoepithelial layer.
- **Cell-type neighbourhood** predicts state at 0.44–0.47 and plateaus there.
- **A GNN adds little** (+0.008, in 21 of 25 seed-and-fold pairs): the arrangement of cell types carries slightly more than their multi-scale composition, but not much.
- **Histology adds a lot** (+0.080, in 25 of 25 pairs), reaching 0.55, most of it from the 32 µm patch, and most dramatically for adipose-associated fibroblasts (recall 0.42 → 0.70), because adipocytes are not segmented as cells and so are invisible to the labels.

### Aim 3 — multicellular architecture
Ten cellular niches, identical across seeds (ARI ≥ 0.99). Boundary-contact enrichment shows:

- **An in situ compartment:** DCIS cores enclosed by myoepithelial rims (99% of boundary contacts).
- **A sealed invasive island:** the invasive core entirely encased by a tumour–stroma–immune front, never touching a myoepithelial rim.
- **A stromal–immune continuum,** in which dense T-cell zones border mixed stroma rather than tumour.
- Niches organise fibroblast states along a **tumour → immune → stroma gradient** (Cramér's V 0.26), recovering the Aim 2 ordering from niches defined without any fibroblast information.

---

## Repository structure

```
xenium-breast-tme/
├── 1_xenium_he_analysis.ipynb      # Aim 1: QC, cell typing, registration, embeddings,
│                                   #        probes, gene prediction, contrastive model
├── 2_aim2_neighbourhood.ipynb      # Aim 2: fibroblast states, neighbourhood and GNN
│                                   #        models, H&E fusion, statistics
├── 3_aim3_motifs.ipynb             # Aim 3: cellular niches, stability, architecture
├── report/                         # written report with figures
├── README.md
└── outputs/                        # saved labels, embeddings and result tables
```

Each notebook starts from files saved by the previous one, so they can be run independently.

## Running it

Built for Google Colab.

1. **Notebook 1** needs a **GPU runtime with high RAM**: it loads the 2.2 GB full-resolution H&E and embeds 650,000 patches through two vision transformers (about an hour per model).
2. **Notebooks 2 and 3** run on a **CPU runtime**, reloading the saved `.h5ad` and embeddings.

All intermediate results are checkpointed to Google Drive, and the extraction steps resume after a disconnect.

---

## Limitations

- **One patient, one section.** Every result is a within-tumour association. Generalisation needs replicate 2 and independent samples.
- **Labels come from clustering a 313-gene panel,** so cell types and states depend on panel content and clustering choices.
- **Associations, not causation.** Tumour cells may shape fibroblasts, fibroblasts may shape tumour, or both may reflect earlier tissue history.
- **Adipocytes are not segmented,** leaving neighbourhood models blind to fat.
- **Image features are frozen** and applied at roughly 3.5× the magnification of their pretraining data.
- **Residual bleed and segmentation error** cannot be fully excluded, despite the controls.

## Related projects

1. **[OpenCell multimodal GNN](../opencell-gnn)** — images + interactome
2. **Xenium breast cancer TME** (this repository) — histology + spatial transcriptomics
3. **OpenCell localisation from sequence and structure** — protein language model + AlphaFold vs the interactome

## References

- Janesick A, et al. High resolution mapping of the tumor microenvironment using integrated single-cell, spatial and in situ analysis. *Nature Communications*, 2023.
- Filiot A, et al. Scaling self-supervised learning for histopathology with masked image modeling (Phikon). *medRxiv*, 2023.
- Öhlund D, et al. Distinct populations of inflammatory fibroblasts and myofibroblasts in pancreatic cancer. *Journal of Experimental Medicine*, 2017.
- Schürch CM, et al. Coordinated cellular neighborhoods orchestrate antitumoral immunity at the colorectal cancer invasive front. *Cell*, 2020.
- Roberts DR, et al. Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. *Ecography*, 2017.
