# Paper Curation Rubric

This rubric governs weekly triage and metadata extraction for the `Paper/` repository. It is calibrated against [CLAUDE.md](../CLAUDE.md), [README.md](../README.md), [RELATED.md](../RELATED.md), and the curated JSON contract defined by the weekly pipeline.

## Mission Scope

`Paper/` tracks **computational methods** that link **H&E / pathology / tissue imaging** with **spatial transcriptomics (ST) and spatial omics** (gene expression, cell types, spatial proteomics, pathways, virtual omics, cross-modal alignment, vision-omics foundation models, and histology-guided super-resolution).

Companion spatial omics and computational pathology method papers that lack an image-to-omics prediction or cross-modal alignment link are tracked in `RELATED.md`. Biology/clinical applications, wet-lab assays, non-benchmark reviews, and off-domain papers are skipped.

---

## Fast Decision Tree

Evaluate every candidate in order (based strictly on its title and abstract, regardless of `already_listed`):

1. **Domain & Method Gate**: Is this a *computational method, computational benchmark, or ML benchmark dataset* specifically targeting spatial omics or computational pathology (and **not** a biology/clinical discovery study, wet-lab protocol/assay, review/perspective without original benchmarking, or generic/non-spatial method)?
   - **No** → `skip`
2. **Image ↔ Omics Core Gate**: Does the method either:
   - **(a)** predict molecular information (gene expression, proteins/mIF, molecularly supervised cell types, pathways, or biomarkers) **from tissue/histology/pathology/microscopy images** (including explainability, uncertainty calibration, or data augmentation built specifically for image→omics prediction), **OR**
   - **(b)** **jointly model imaging + spatial omics** for cross-modal alignment, vision-omics foundation models, virtual molecular staining / virtual omics, or **histology-guided super-resolution / single-cell ST reconstruction / partial-anchor spatial imputation**?
   - **Yes** → `readme`
3. **Companion Method Gate**: Is it a computational ST or computational pathology tool/method/benchmark/dataset (e.g., spatial domain clustering, cell segmentation, ST-only foundation model, spot deconvolution, ST-only or omics-to-omics imputation/denoising, cross-slice or spatial multi-omics alignment, cell-cell communication, spatial trajectory/RNA velocity, spatial GRN, preprocessing/destriping, or a benchmark/dataset)?
   - **Yes** → `related`
   - **No** → `skip`

---

## Decision Categories & Borderline Examples

### 1. `readme` — Image→Omics Prediction & Joint Imaging–ST Modeling

**Include if the paper introduces a computational method that:**
- Predicts spatially resolved gene expression, transcriptional programs, pathways, protein/mIF expression, or molecularly defined cell types directly from H&E, pathology WSIs, or tissue microscopy.
- Jointly models histology/tissue imaging and ST (or bulk/single-cell transcriptomics anchored to pathology slides) for vision-omics foundation models, cross-modal contrastive/generative alignment, or virtual molecular staining.
- Uses histology images together with low-resolution or partial ST measurements to perform **super-resolution**, **single-cell gene expression reconstruction**, **3D ST slice interpolation**, or **histology-anchored spatial imputation**.
- Develops training, calibration, augmentation, or interpretability methods *specifically* targeting histology-to-omics prediction models.

**Borderline examples (all `readme`, calibrated from `README.md`):**
1. **Molecularly supervised cell-type prediction from H&E (no gene expression output at inference)** — *CytoFormer* (`README.md`, arXiv 2026-08-17) and *Automated cell annotation and classification on histopathology for spatial biomarker discovery* (`README.md`, Nat Commun 2025). Even though the predicted output is cell-type identity rather than raw gene counts, paired Xenium ST or mIF supervises an H&E-only model to infer molecularly defined cellular states → **`readme`**.
2. **Virtual spatial proteomics / mIF biomarker prediction from H&E (no ST assay)** — *MixTIME* (`README.md`, arXiv 2026-06-16), *GigaPath-Flash and GigaTIME-Flash* (`README.md`, arXiv 2026-07-20), and *AI-enabled virtual spatial proteomics from histopathology* (`README.md`, Nat Med 2026). Predicting spatial protein panels or tumor immune microenvironment biomarkers directly from routine H&E is core image→omics modeling → **`readme`**.
3. **Pathology foundation model alignment with ST or RNA-seq for molecular profiling** — *STAMP* (`README.md`, arXiv 2026-05-29) and *Data-Efficient Multimodal Alignment for Histopathology-based Molecular Prediction* (`README.md`, arXiv 2026-06-29). Aligning frozen pathology foundation models with spatial or bulk transcriptomics to enable pathway/molecular prediction or prompting from H&E alone → **`readme`**.
4. **Histology-guided ST super-resolution, single-cell reconstruction, and partial-anchor imputation** — *iStar* (`README.md`, Nat Biotechnol 2024), *GHIST* (`README.md`, Nat Methods 2025), *iSCALE* (`README.md`, Nat Methods 2025), *CAMMST* (`README.md`, arXiv 2026-06-19), and *ASIGN* (`README.md`, CVPR 2025). Because tissue morphology drives high-resolution or whole-slide molecular prediction (often also supporting histology-only inference), these belong in **`readme`** (unlike ST-only imputation without histology, which belongs in `related`).
5. **Explainability, uncertainty calibration, or augmentation dedicated to H&E→ST prediction** — *Concept-based explanation of gene expression prediction from H&E images* (`README.md`, arXiv 2026-08-17) and *CHRep* (`README.md`, arXiv 2026-04-23). Because the primary task is histology-to-ST prediction, these belong in **`readme`**.

---

### 2. `related` — Computational ST & Pathology Tools Without Image→Omics Link

**Include if the paper is a computational method, software package, benchmark, or ML dataset in spatial omics or computational pathology that does NOT predict molecular outputs from imaging or perform histology-guided molecular super-resolution:**
- **ST-only (or ST + scRNA-seq / spatial multi-omics) analysis**: spatial domain detection / clustering, cell-type deconvolution, reference-guided cell-type label transfer, ST-only foundation models, ST-only imputation/denoising/super-resolution without histology, omics-to-omics imputation (e.g., ST RNA → spatial protein or ATAC without histology), cross-slice or spatial multi-omics alignment, cell-cell communication, spatial trajectory / RNA velocity, spatial GRNs, spatially variable gene (SVG) analysis, simulation, and preprocessing/artifact removal.
- **Multimodal H&E + ST methods for non-predictive tasks**: cell/nuclei segmentation (even when fusing images + ST/mIF), multimodal spatial clustering / domain detection that requires ST at inference and does not predict molecular profiles, multi-slice registration, anomaly detection, or clinical survival prediction.
- **Computational pathology tools without molecular prediction**: cell/nuclei segmentation, WSI compression, pathology FM robustness benchmarks, and reverse-direction image synthesis (ST → H&E).
- **Benchmarks and ML datasets** for spatial transcriptomics or pathology foundation models.

**Borderline examples (all `related`, calibrated from `RELATED.md`):**
1. **Cross-modal imaging + ST/mIF used for cell or nuclei segmentation** — *VitaminP* (`RELATED.md`, arXiv 2026-04-26, H&E + mIF whole-cell segmentation) and *CellSAM* (`RELATED.md`, Nat Methods 2025). Although VitaminP uses cross-modal histology + mIF supervision, its output is segmentation masks rather than predicted molecular expression → **`related`**.
2. **Multimodal H&E + ST used for clustering, integration, deconvolution, or survival (not molecular prediction)** — *MoST-IG* (`RELATED.md`, MICCAI 2025, morphology-guided multi-slice integration), *MHAST* (`RELATED.md`, MIDL 2024, morphology-guided spot deconvolution), *MEATRD* (`RELATED.md`, AAAI 2025, anomaly detection), and *MHNN-surv / SURVPATH* (`RELATED.md`, 2024, survival prediction). Requiring ST at inference to cluster domains, align slices, deconvolve spots, or predict survival without predicting molecular profiles from histology → **`related`**.
3. **ST-only foundation models and ST-only / omics-to-omics imputation (no histology)** — *Novae* (`RELATED.md`, Nat Methods 2025, ST graph foundation model), *PASTA* (`RELATED.md`, Nat Commun 2025, ST + scRNA pathway imputation), and *RESCUE* (`RELATED.md`, Nat Commun 2026). No tissue/histology image drives the molecular prediction → **`related`**. *(Legacy note: `STINR`, `DUSTED`, and `SpotDiff` were added to `README.md` before `RELATED.md` existed; under this rubric, new ST-only denoising/imputation papers without histology go to `related`.)*
4. **Datasets and benchmarks (including paired H&E + ST benchmarks)** — *HEST-1k* (`RELATED.md`, NeurIPS 2024), *STimage-1K4M* (`RELATED.md`, NeurIPS 2024), *scGeneScope* (`RELATED.md`, NeurIPS 2025), and *Benchmarking alignment methods for spatial transcriptomics data* (`RELATED.md`, Nat Comput Sci 2026). Pure benchmarks and datasets go to **`related`** (even when they evaluate H&E + ST models; legacy `README.md` contains one older H&E→ST benchmark from 2025, but the unified rule routes pure benchmarks/datasets to `related`).
5. **Reverse-direction synthesis (ST → H&E) and pathology infrastructure** — *IST-editing* (`RELATED.md`, MIDL 2024, generates/edits H&E from ST) and *Adaptive compression framework for giga-pixel WSIs* (`RELATED.md`, Nat Commun 2025) → **`related`**.

---

### 3. `skip` — Excluded Papers

**Exclude if the paper is:**
- **Biology, disease, or clinical application** that *uses* ST, scRNA-seq, spatial proteomics, or standard ML/pathology tools to study biological mechanisms, construct an organ/disease atlas, or discover clinical biomarkers without proposing a generalizable computational method.
- **Wet-lab / experimental protocol, assay, or hardware** (e.g., new spatial sequencing chemistry, barcoding, electrophysiology-ST integration) or a **biological catalog database** rather than a computational method or ML benchmark.
- **Review, perspective, roadmap, or commentary** without original systematic computational benchmarking.
- **Generic ML/statistics or non-spatial scRNA-seq / drug-response method** that does not model spatial coordinates or tissue morphology and only includes ST as a minor or post-hoc illustrative dataset.
- **Off-domain** (PDEs, fluid mechanics, EEG, MRI physics, plant breeding, general clinical EHR/multimodal AI unrelated to tissue imaging or spatial omics).

**Borderline examples (all `skip`):**
1. **H&E prognostic AI guiding experimental spatial proteomics** — a study training an H&E recurrence-risk classifier and then physically microdissecting AI-flagged regions for mass-spec proteomics in one cancer cohort (*Spatial proteomics guided by H&E-based AI reveals recurrence-risk niches in TNBC*, arXiv 2026-08-04). Because the AI predicts clinical recurrence rather than spatial proteomics and the contribution is a TNBC biological/clinical biomarker finding, it is **`skip`**.
2. **Biology atlas with a standard ML predictor or web database** — e.g., a lung aging spatial atlas that also fits a biological age clock (*Cellular hallmarks and aging clock of the human lung parenchyma*, Nat Commun 2026) or a pan-cancer spatial lncRNA catalog hosted on AWS (*SPanC-Lnc*, Nat Methods 2026). The primary contribution is biological discovery / biological cataloguing rather than a computational ST/pathology method → **`skip`**.
3. **Non-spatial scRNA-seq or generic statistical method applied incidentally to ST** — e.g., a dissociated scRNA-seq contrastive learning model explicitly applied *"without relying on spatial location information"* (*scTACL*, Bioinformatics 2026), an scRNA-seq gene network estimator (*PLNFGL*, Bioinformatics 2026), a drug-response predictor with exploratory zero-shot ST (*DiSPA*, Bioinformatics 2026), or a general variational inference / compositional regression paper tested on macroeconomics/CV plus ST → **`skip`**.
4. **Domain commentary/review on a relevant topic without new benchmarking** — e.g., *The Challenge of Cell Segmentation in Spatially Resolved Transcriptomics* (arXiv 2026-06-08) discusses ST cell segmentation challenges and calls for community benchmarks without presenting a new method or empirical benchmark → **`skip`**.
5. **Wet-lab spatial multi-omics assay** — e.g., *Stereo-XCR-seq* (Nat Commun 2026-08-03) or *In situ graphene-seq* (Nat Commun 2026-06-19) introduces experimental spatial profiling hardware/chemistry rather than a computational method → **`skip`**.

---

## Field Extraction Rules

Every candidate in the input JSON must produce **one** object in the output JSON array using the following schema.

```json
{
  "id": "string (exact match to candidate id)",
  "decision": "readme | related | skip",
  "reason": "one-line rationale citing the key criterion",
  "title": "clean paper title",
  "link": "exact candidate URL",
  "date": "YYYY-MM-DD",
  "venue": "normalized venue name",
  "section": "conference | journal",
  "assignment": "what the method predicts or does (or '-' for skip)",
  "modalities": "standardized input modalities (or '-' for skip)",
  "platform": "standardized spatial platform (or '-' for skip)",
  "code": "URL from abstract or '-'",
  "keywords": ["2-5 controlled keywords (or [] for skip)"],
  "summary": "1-2 factual sentences (or '' for skip)"
}
```

### Per-Field Conventions

- **`id` / `link` / `date`**: Copy verbatim from the candidate record. Never drop or rename `id`.
- **`title`**: Copy from the candidate, cleaning obvious markup artifacts only (e.g., decode `&lt;sup&gt;+&lt;/sup&gt;` → `+` and LaTeX `\&` → `&`). Do not append acronyms that are not in the candidate title.
- **`section`** must be `"conference"` when the candidate's `source` is `"conference"` and `"journal"` for journals and preprints, including skipped papers.
- **`venue`** for conferences must match the candidate's `venue` exactly, such as `NeurIPS` or `NeurIPS Workshop`. Keep the year separate from the label. For other sources, normalize publisher/journal strings to match `README.md` / `RELATED.md`.
  - `Bioinformatics (Oxford, England)` → `Bioinformatics`
  - `Nature communications` → `Nature Communications`
  - `Nature methods` → `Nature Methods`
  - `Nature genetics` → `Nature Genetics`
  - `Nature computational science` → `Nature Computational Science`
  - `Nature machine intelligence` → `Nature Machine Intelligence`
  - `npj artificial intelligence` / `NPJ Artificial Intelligence` → `npj Artificial Intelligence`
  - Preprints: `arXiv`, `bioRxiv`
- **`reason`**: One concise sentence explaining the decision (e.g., `"Predicts spatial gene expression directly from H&E images via conditional flow matching."` or `"Biology study profiling human kidney development with ST; no new computational method."`).
- **`assignment`**: Concise noun phrase describing the core task or prediction target.
  - `readme` examples: `"Gene expression"`, `"Gene expression (single-cell resolution)"`, `"Gene expression (super-resolution)"`, `"Gene expression (transcriptional programs, cNMF)"`, `"Gene expression + uncertainty calibration"`, `"Protein expression (17 mIF markers)"`, `"Cell type classification (23 types, 16 organs)"`, `"Molecular profiling (pathway-level)"`, `"Virtual molecular staining (pathology MIL)"`.
  - `related` examples: `"Spatial domain identification"`, `"Cell segmentation"`, `"Cell type deconvolution"`, `"Cell type annotation"`, `"Spatial multi-omics integration"`, `"Cross-slice ST alignment"`, `"Cell-cell communication"`, `"Spatial RNA velocity"`, `"Spatial trajectory inference"`, `"ST foundation model"`, `"Pathology FM benchmark"`.
  - `skip`: `"-"`.
- **`modalities`**: Input data types joined by ` + `.
  - Preferred tokens: `H&E`, `ST`, `scRNA-seq`, `RNA-seq`, `mIF`, `IMC`, `Microscopy`, `Spatial proteomics`, `Spatial metabolomics`, `ST (multi-omics)`, `ST (time-series)`, `Text`.
  - Distinguish training vs. inference cleanly: if H&E alone predicts ST (standard supervised H&E→ST), use `"H&E"` (or `"H&E + ST"` when the method explicitly aligns/fuses paired ST embeddings, uses partial ST anchors, or performs histology-guided ST super-resolution).
  - `skip`: `"-"`.
- **`platform`**: Spatial technology or benchmark scope mentioned in the abstract.
  - Preferred tokens: `Seq(Visium)`, `Seq(Visium HD)`, `Seq(Stereo-seq)`, `Img(Xenium)`, `Img(MERFISH)`, `Img(CosMx)`, `Both` (when evaluated across both sequencing- and imaging-based ST), `ST (General)` (multiple or unspecified ST platforms), `iST (General)` (imaging-based single-cell ST), `mIF co-registered`, `None (TCGA)`, `None`, `Dataset`, `-`.
  - If the abstract names a specific dataset/platform like HEST-1k alongside multiple platforms, `Both (HEST-1k)` or `Seq (HEST-1k)` is acceptable. Do not guess a platform not supported by the abstract; fall back to `ST (General)` or `-`.
  - `skip`: `"-"`.
- **`code`**:
  - Copy the raw URL (`https://...` or `http://...`) **ONLY if it explicitly appears in the abstract** (GitHub, GitLab, Bioconductor, Zenodo code archive, or project website hosting code/software).
  - If multiple URLs appear (e.g., GitHub + Zenodo archive), prefer the primary source code repository URL (GitHub/Bioconductor).
  - If the abstract only says *"code is available on GitHub"* without giving a URL, or does not mention code, set `"-"`.
  - For `skip` papers, always set `"-"`.
- **`keywords`** (2–5 lowercase strings for `readme` and `related`; `[]` for `skip`):
  - Draw from this controlled vocabulary (anchored in `CLAUDE.md`; add a new term only if no existing term fits):
    - *Prediction & alignment*: `gene expression prediction`, `spatial proteomics`, `cell type prediction`, `virtual staining`, `cross-modal alignment`, `foundation model`, `super-resolution`, `molecular profiling`, `biomarker prediction`, `data augmentation`, `uncertainty quantification`, `explainability`
    - *Model families*: `graph neural network`, `vision transformer`, `diffusion model`, `flow matching`, `contrastive learning`, `masked autoencoder`, `variational autoencoder`, `optimal transport`, `mixture of experts`, `bayesian modeling`
    - *ST & pathology analysis (`related`)*: `spatial domain detection`, `cell segmentation`, `cell type deconvolution`, `cell type annotation`, `data integration`, `multi-omics integration`, `slice alignment`, `spatial imputation`, `denoising`, `cell-cell communication`, `trajectory inference`, `rna velocity`, `gene regulatory network`, `spatially variable genes`, `neighborhood analysis`, `simulation`, `clone tracing`, `benchmark`, `dataset`
- **`summary`** (1–2 factual sentences for `readme` and `related`; `""` for `skip`):
  - Sentence 1: State the method name (if any), what problem it solves, and its core computational mechanism.
  - Sentence 2 (optional): State the concrete evaluation scope or key quantitative/qualitative outcome reported in the abstract.
  - Ground every claim strictly in the abstract.
  - **No hype words**: Avoid *groundbreaking*, *revolutionary*, *unprecedented*, *transformative*, *paradigm-shifting*, *remarkable*, *superior*, *novel*, *cutting-edge*, *game-changing*, *empowers*, *unlocks*, *seamless*, and unqualified *state-of-the-art* (instead say *"outperforms compared baselines on X datasets"* or cite the reported metric).
