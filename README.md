# AI-Scholar: Computational Pathology × Spatial Transcriptomics

A curated list of **computational methods that connect H&E, pathology and tissue imaging with spatial transcriptomics**: predicting gene expression, cell types and proteins from histology, aligning images with spatial omics, and foundation models trained on both.

Last update: 2026-12-14.

| List | Papers |
| --- | --- |
| Prediction methods (this page) | 78 (57 journal & preprint, 21 conference) |
| With public code | 28 |
| [Related methods](RELATED.md): segmentation, integration, deconvolution, 3D reconstruction, datasets | 59 |

Latest weekly digest: [2026-12-14](reports/WEEKLY_2026-12-14.md) · [All digests](reports/)

## Scope

- **Included here:** methods whose input is histology or tissue imaging and whose output is molecular, or that model imaging and spatial transcriptomics jointly.
- **Listed in [RELATED.md](RELATED.md):** computational spatial omics and pathology tools without the image-to-omics link.
- **Excluded:** biology or clinical studies that use spatial transcriptomics only as a measurement tool, and reviews.

**Sources:** 23 high-impact journals (including Nature, Science, Cell, Nature Methods, Nature Biotechnology, Nature Genetics, Nature Medicine, Cancer Cell, Genome Biology, Nature Communications, Bioinformatics, Medical Image Analysis and IEEE TMI), bioRxiv, arXiv, and conferences (NeurIPS, ICML, ICLR, MICCAI, CVPR, ECCV, AAAI, ISBI).

**How the list is kept up to date:** every Monday a search script collects new papers, an AI agent screens each abstract against a written [rubric](curation/RUBRIC.md), and a person reviews every row before it is added.

**Columns:** *Published* is the date and venue. *Assignment* is what the method predicts or does. *Modalities* is the input data. *Platform* is the spatial technology the method was trained or tested on. *Code* links to the repository when one is public.

## Journal & Preprint Papers

| Published | Title | Assignment | Modalities | Platform | Code |
| --- | --- | --- | --- | --- | --- |
| 2026-12-10 arXiv | [Morphology-Guided Conditional Autoregressive Negative Binomial Models for Predicting Spatial Gene Expression from Histology](https://arxiv.org/abs/2612.16184v1) | Gene expression + uncertainty calibration | H&E + ST | Seq(Visium) | - |
| 2026-12-10 bioRxiv | [HERO-ST: structure-conditioned spatial propagation for histology-based prediction of spatial gene expression](https://doi.org/10.64898/2026.12.08.772224) | Gene expression | H&E | ST (General) | - |
| 2026-12-02 Bioinformatics | [TRACE: Topology-Aware Reconstruction through Hierarchical Composition and Expression-Scale Decoupling for Spatial Gene Expression Prediction](https://doi.org/10.1093/bioinformatics/btag907) | Gene expression | H&E | ST (General) | [Repo](https://github.com/ShineHealing/TRACE) |
| 2026-12-02 Cell Systems | [Single-cell morpho-molecular foundation modeling from histopathology with PAST](https://doi.org/10.1016/j.cels.2026.101786) | Gene expression (single-cell resolution) + virtual IHC | H&E + ST | ST (General) | - |
| 2026-12-02 Nature Genetics | [Mapping whole-tissue spatial multi-omics at single-cell resolution with STEP](https://doi.org/10.1038/s41588-026-02846-x) | Spatial multi-omics mapping (single-cell resolution) | H&E + ST + scRNA-seq + IMC | Both | - |
| 2026-12-01 IEEE Transactions on Medical Imaging | [RankByGene: Gene-Guided Histopathology Representation Learning Through Cross-Modal Ranking Consistency](https://doi.org/10.1109/tmi.2026.3725898) | Cross-modal alignment + gene expression prediction | H&E + ST | ST (General) | [Repo](https://github.com/winston52/RankByGene) |
| 2026-08-17 arXiv | [CytoFormer: A Molecularly Supervised Cell Foundation Model for Histopathology Cell Classification](https://arxiv.org/abs/2608.16718v1) | Cell type classification (23 types, 16 organs) | H&E + ST | Img(Xenium) | - |
| 2026-08-17 arXiv | [Concept-based explanation of gene expression prediction from H&E images](https://arxiv.org/abs/2608.16669v1) | Gene expression + morphological concept attribution | H&E | Seq (HEST-1k) | - |
| 2026-08-14 arXiv | [Program-space Diffusion for Morphology-to-Transcriptomics Prediction](https://arxiv.org/abs/2608.14330v1) | Gene expression (transcriptional programs, cNMF) | H&E | ST (General) | - |
| 2026-08-11 arXiv | [Path2ST: Hierarchical Cell-Tissue Grounded Cross-Modal Translation for Spatial Transcriptomics](https://arxiv.org/abs/2608.14710v1) | Gene expression | H&E | ST (General) | [Repo](https://github.com/RuochenLiu23/Path2ST) |
| 2026-08-08 Bioinformatics | [PSSD: Progressive Spatial-Semantic Decoupling for Flow-Based Gene Expression Prediction from Histology Images](https://doi.org/10.1093/bioinformatics/btag598) | Gene expression | H&E | Both | [Repo](https://github.com/ChyaZhang/PSSD) |
| 2026-08-08 arXiv | [VOICE: A Vision-Omics Foundation Model Integrating Direct and Retrieval-Based Prediction of In-situ Single-Cell Gene Expression](https://arxiv.org/abs/2608.08366v1) | Gene expression (single-cell resolution) | H&E + ST | Img(Xenium) | - |
| 2026-07-27 arXiv | [HistoGPA: A Context-Conditioned Gene-Prior Attention Framework for Histology-Based Spatial Gene Expression Prediction](https://arxiv.org/abs/2607.24364v1) | Gene expression | H&E | Both (HEST-1k) | - |
| 2026-07-23 arXiv | [HierarchicalDAEW: Domain-Aware Edge-Weighted Graph Convolution with Evidential Uncertainty for Multi-Section Spatial Gene Expression Prediction from H&E Histology](https://arxiv.org/abs/2607.20896v1) | Gene expression + uncertainty calibration | H&E | Seq(Visium) | - |
| 2026-07-20 arXiv | [GigaPath-Flash and GigaTIME-Flash: Efficient Pathology Foundation Models for Whole-Slide and Tumor Microenvironment Analysis](https://arxiv.org/abs/2607.18218v2) | Spatial proteomics / tumor immune microenvironment | H&E | None | - |
| 2026-07-10 arXiv | [COAST: Context-Aware Differential Learning for Gene Expression Prediction in Spatial Transcriptomics](https://arxiv.org/abs/2607.09166v1) | Gene expression | H&E | ST (General) | - |
| 2026-07-08 Bioinformatics | [DFCE-KanT: Predicting Spatial Gene Expression from Histology Images via Contrastive Learning](https://doi.org/10.1093/bioinformatics/btag502) | Gene expression | H&E | Seq | [Repo](https://github.com/LFfocus/DFCE-KanT) |
| 2026-07-06 arXiv | [DriftST: One-Step Generative Inference of Spatial Transcriptomics from H&E Histology](https://arxiv.org/abs/2607.04740v1) | Gene expression (spot + cell level) | H&E | Both | - |
| 2026-06-29 arXiv | [Data-Efficient Multimodal Alignment for Histopathology-based Molecular Prediction](https://arxiv.org/abs/2606.29949v1) | Pathway activity / molecular prompting | H&E + RNA-seq | None (multi-cancer) | - |
| 2026-06-24 arXiv | [JASPR: Joint Spatial Representation learning of histology and spatial genomics for improved virtual genomic screening and clinical prognostication](https://arxiv.org/abs/2606.28395v1) | Gene expression (9,248 genes) + prognosis | H&E + ST | ST (General) | - |
| 2026-06-19 arXiv | [Contrastive and Adaptive Multi-modal Masked Autoencoder for Spatial Transcriptomics](https://arxiv.org/abs/2606.21156v1) | Gene expression + spatial imputation | H&E + ST | ST (General) | [Repo](https://github.com/Kyyle2114/CAMMST) |
| 2026-06-16 arXiv | [Predicting Immune Biomarkers with MultiModal Mixture-of-Expert Pathology Foundation Models Empowers Precision Oncology (MixTIME)](https://arxiv.org/abs/2606.18123v2) | Protein expression (17 mIF markers) | H&E + mIF | mIF co-registered | - |
| 2026-06-12 arXiv | [HiST: A Hierarchical Sparse Transformer for Cross-Modal Spatial Transcriptomics Modeling](https://arxiv.org/abs/2606.14251v1) | Gene expression (whole-slide) | H&E | Multi-organ | - |
| 2026-06-01 arXiv | [GC-MoE: Genomics-Guided Cell-Type-Specific Mixture of Experts for Histology-Based Single-Cell Spatial Transcriptomics](https://arxiv.org/abs/2606.02424v1) | Gene expression (single-cell resolution) | H&E | Img (single-cell ST) | - |
| 2026-05-29 arXiv | [Spatial Transcriptomics-Guided Alignment Enhances Molecular Profiling in Pathology Foundation Model (STAMP)](https://arxiv.org/abs/2606.03644v1) | Molecular profiling (pathway-level) | H&E + ST | Both (HumanST-1k) | - |
| 2026-05-29 Bioinformatics | [HisCMCL: Cross-Modal Contrastive Learning with Hierarchical Multi-Scale Fusion for Spatial Expression Prediction](https://doi.org/10.1093/bioinformatics/btag342) | Gene expression | H&E | ST (General) | [Repo](https://github.com/wenwenmin/HisCMCL) |
| 2026-05-18 arXiv | [FLAG: Foundation model representation with Latent diffusion Alignment via Graph for spatial gene expression prediction](https://arxiv.org/abs/2605.18055v1) | Gene expression | H&E | ST (General) | [Repo](https://github.com/darkflash03/FLAG) |
| 2026-05-15 Nature Computational Science | [HESpotEx: a dual-stream deep learning framework for spot-level gene expression prediction from histological images](https://doi.org/10.1038/s43588-026-00992-0) | Gene expression (5,457 genes) | H&E | Both | - |
| 2026-05-13 arXiv | [DUET: Dual-Paradigm Adaptive Expert Triage with Single-cell Inductive Prior for Spatial Transcriptomics Prediction](https://arxiv.org/abs/2605.14104v1) | Gene expression | H&E + scRNA-seq | ST (General) | [Repo](https://github.com/Junchao-Zhu/DUET) |
| 2026-04-26 Bioinformatics | [GR2ST: Spatial Transcriptomics Prediction based on Graph-Enhanced Multimodal Contrastive Learning](https://doi.org/10.1093/bioinformatics/btag209) | Gene expression prediction | H&E + ST | Seq(Visium) | [Repo](https://github.com/zjl1109294570/GR2ST) |
| 2026-04-26 arXiv | [Leveraging Spatial Transcriptomics as Alternative to Manual Annotations for Deep Learning-Based Nuclei Analysis](https://arxiv.org/abs/2604.23481) | Cell type classification | H&E + ST | Both | - |
| 2026-04-23 arXiv | [CHRep: Cross-modal Histology Representation and Post-hoc Calibration for Spatial Gene Expression Prediction](https://arxiv.org/abs/2604.21573) | Gene expression prediction | H&E | Seq(Visium) | - |
| 2026-03-11 arXiv | [MAD: Microenvironment-Aware Distillation -- A Pretraining Strategy for Virtual Spatial Omics from Microscopy](https://arxiv.org/abs/2603.13401) | Virtual spatial omics (cell subtyping + transcriptomic prediction) | Microscopy | - | - |
| 2026-01-29 arXiv | [HistoPrism: Unlocking Functional Pathway Analysis from Pan-Cancer Histology via Gene Expression Prediction](https://arxiv.org/abs/2601.21560v1) | Gene expression (pathway-level) | H&E | None (TCGA) | - |
| 2026-01-16 Nature Communications | [Robust and interpretable prediction of gene markers and cell types from spatial transcriptomics data](https://doi.org/10.1038/s41467-026-68487-0) | Gene expression + Cell type | H&E | Both | - |
| 2026-01-16 NPJ Artificial Intelligence | [A multimodal framework to identify molecular mechanisms driving patient group-associated morphology through the integration of spatial transcriptomics and whole slide imaging](https://doi.org/10.1038/s44387-025-00050-6) | Molecular mechanism identification | H&E + ST | ST (General) | - |
| 2026-01-09 Nature Communications | [sCellST predicts single-cell gene expression from H&E images](https://doi.org/10.1038/s41467-025-67965-1) | Gene expression (single-cell) | H&E | ST (General) | - |
| 2026-01-05 Nature Medicine | [AI-enabled virtual spatial proteomics from histopathology for interpretable biomarker discovery in lung cancer](https://www.nature.com/articles/s41591-025-04060-4) | Protein expression (40 biomarkers) | H&E | None | - |
| 2025-12-31 Nature Communications | [Generating crossmodal gene expression from cancer histopathology improves multimodal AI predictions](https://doi.org/10.1038/s41467-025-66961-9) | Gene expression (crossmodal) | H&E | None (TCGA/CPTAC) | [Repo](https://github.com/Samiran-Dey/PathGen) |
| 2025-12-17 Nature Methods | [High-parameter spatial multi-omics through histology-anchored integration](https://doi.org/10.1038/s41592-025-02926-6) | Multi-omics prediction | H&E + ST | Both | - |
| 2025-12-12 Nature Communications | [A multimodal knowledge-enhanced whole-slide pathology foundation model](https://doi.org/10.1038/s41467-025-66220-x) | Molecular prediction (gene expression) | H&E + Gene expression + Reports | None (TCGA) | - |
| 2025-09-15 Nature Methods | [Scaling up spatial transcriptomics for large-sized tissues: uncovering cellular-level tissue architecture beyond conventional platforms with iSCALE](https://www.nature.com/articles/s41592-025-02770-8) | Large-scale gene expression + tissue architecture | H&E + ST | Both | [Repo](https://github.com/daviddaiweizhang/iSCALE) |
| 2025-09-15 Nature Methods | [Spatial gene expression at single-cell resolution from histology using deep learning with GHIST](https://www.nature.com/articles/s41592-025-02795-z) | Gene expression (single-cell resolution) | H&E + ST | Both | [Repo](https://github.com/SydneyBioX/GHIST/) |
| 2025-05-09 Nature Communications | [Benchmarking the translational potential of spatial gene expression prediction from histology](https://www.nature.com/articles/s41467-025-56618-y) | Gene expression | H&E | Both | - |
| 2025-04-10 Nature Communications | [Automated cell annotation and classification on histopathology for spatial biomarker discovery](https://www.nature.com/articles/s41467-025-61349-1) | Cell type | H&E + mIF | mIF co-registered | [Repo](https://github.com/lilab-stanford/auto-cell) |
| 2025-02-25 arXiv | [AI-driven 3D Spatial Transcriptomics](https://arxiv.org/abs/2502.17761) | 3D gene expression | H&E (3D morphology) | Seq(Visium) | - |
| 2024-02-27 Medical Image Analysis | [Transformer with convolution and graph-node co-embedding: An accurate and interpretable vision backbone for predicting gene expressions from local histopathological image](https://www.sciencedirect.com/science/article/pii/S1361841523003006) | Gene expression | H&E | Seq(Visium) | - |
| 2024-02-20 Nature Communications | [Regression-based Deep-Learning predicts molecular biomarkers from pathology slides](https://www.nature.com/articles/s41467-024-45589-1) | Continuous biomarkers | H&E | None | - |
| 2024-01-08 Nature Biotechnology | [Inferring super-resolution tissue architecture by integrating spatial transcriptomics with histology (iStar)](https://www.nature.com/articles/s41587-023-02019-9) | Gene expression (super-resolution) | H&E | Seq(Visium) | [Repo](https://github.com/daviddaiweizhang/istar) |
| 2024-01-04 Briefings in Bioinformatics | [THItoGene: a deep learning method for predicting spatial transcriptomics from histological images](https://academic.oup.com/bib/article/25/1/bbad464/7494746) | Gene expression | H&E | Seq(Visium), human breast and skin datasets | [Repo](https://github.com/yrjia1015/THItoGene) |
| 2024-01-01 Pattern Recognition | [Spatial transcriptomics analysis of gene expression prediction using exemplar guided graph neural network](https://doi.org/10.1016/j.patcog.2023.109966) | Proteomic | H&E | 10xProteomic | - |
| 2023-10-30 Nature Communications | [Systematic inference of super-resolution cell spatial profiles from histology images](https://www.nature.com/articles/s41467-025-57072-6) | Cell spatial distribution | H&E | Seq(Visium) | - |
| 2023-08-18 Scientific Reports | [Breast Cancer Histopathology Image Based Gene Expression Prediction Using Spatial Transcriptomics Data And Deep Learning](https://www.nature.com/articles/s41598-023-40219-0) | Gene expression | H&E | Seq | - |
| 2023-05-23 bioRxiv | [Prediction of cancer treatment response from histopathology images through imputed transcriptomics](https://www.biorxiv.org/content/10.1101/2022.06.07.495219v3) | Treatment response | H&E | None (TCGA, external datasets) | - |
| 2022-07-20 Briefings in Bioinformatics | [Spatial transcriptomics prediction from histology jointly through transformer and graph neural networks](https://academic.oup.com/bib/article-abstract/23/5/bbac297/6645485) | Gene expression | H&E | Seq | [Repo](https://github.com/biomed-AI/Hist2ST) |
| 2022-03-11 Scientific Reports | [Efficient prediction of a spatial transcriptomics profile better characterizes breast cancer tissue sections without costly experimentation](https://www.nature.com/articles/s41598-022-07685-4) | Gene expression | H&E + IHC | Seq(Visium) | - |
| 2020-06-22 Nature Biomedical Engineering | [Integrating spatial gene expression and breast tumour morphology via deep learning](https://www.nature.com/articles/s41551-020-0578-x) | Gene expression | H&E | Seq | [Repo](https://github.com/bryanhe/ST-Net) |

## Conference Papers

| Published | Title | Assignment | Modalities | Platform | Code |
| --- | --- | --- | --- | --- | --- |
| 2026-11-10 NeurIPS Workshop | [Predicting Single-Cell Spatial Gene Expression from H&E using Pathology Foundation Models](https://arxiv.org/abs/2611.13649) | Single-cell gene expression (foundation-model adaptation) | H&E | Img(Xenium 5K) | - |
| 2026-09-29 NeurIPS | [CELLO: Towards Scalable Context-Aware Single-Cell Spatial Transcriptomics Prediction from Histology Images](https://arxiv.org/abs/2609.36429) | Single-cell gene expression | H&E | Img(Xenium) | - |
| 2026-09-27 NeurIPS | [Preserving DEG Rankings for Gene Discovery in Histology-Based Spatial Gene Expression Prediction](https://arxiv.org/abs/2609.33928) | Gene expression (DEG-ranking preserving) + IDER benchmark | H&E + ST | ST (General) | - |
| 2025-09-18 NeurIPS | [Learning Relative Gene Expression Trends from Pathology Images in Spatial Transcriptomics](https://openreview.net/forum?id=X3zarVyJ5B) | Robust expression ranking under noise | H&E + ST | Both | [Repo](https://github.com/naivete5656/STRank) |
| 2025-06-17 CVPR | [STINR: Deciphering Spatial Transcriptomics via Implicit Neural Representation](https://openaccess.thecvf.com/content/CVPR2025/papers/Luo_STINR_Deciphering_Spatial_Transcriptomics_via_Implicit_Neural_Representation_CVPR_2025_paper.pdf) | Imputation, Denoising, Deconvolution | ST | ST (General) | [Repo](https://github.com/YisiLuo/STINR) |
| 2025-06-17 CVPR | [ASIGN: An Anatomy-aware Spatial Imputation Graph Network for 3D Spatial Transcriptomics](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_ASIGN_An_Anatomy-aware_Spatial_Imputation_Graphic_Network_for_3D_Spatial_CVPR_2025_paper.pdf) | 3D Imputation | H&E + ST | ST (3D) | [Repo](https://github.com/hrlblab/ASIGN) |
| 2025-06-17 CVPR | [MERGE: Multi-faceted Hierarchical Graph-based GNN for Gene Expression Prediction](https://openaccess.thecvf.com/content/CVPR2025/papers/Ganguly_MERGE_Multi-faceted_Hierarchical_Graph-based_GNN_for_Gene_Expression_Prediction_from_CVPR_2025_paper.pdf) | Gene Expression Prediction | WSI + ST | ST (General) | [Repo](https://github.com/ags3927/MERGE) |
| 2025-02-25 AAAI | [DUSTED: Dual-Attention Enhanced Spatial Transcriptomics Denoiser](https://ojs.aaai.org/index.php/AAAI/article/view/32110) | Denoising, Imputation | ST | ST (General) | [Repo](https://github.com/Lifeomics/DUSTED) |
| 2025-02-25 AAAI | [SpotDiff: Spatial Gene Expression Imputation Diffusion with Single-Cell RNA Integration](https://ojs.aaai.org/index.php/AAAI/article/view/33740) | Imputation | ST + scRNA-seq | ST (General) | - |
| 2025-02-25 AAAI | [M2OST: Many-to-One Regression for Predicting Spatial Transcriptomics from Digital Pathology Images](https://ojs.aaai.org/index.php/AAAI/article/view/32830) | ST Prediction from Image | Pathology Images | ST (General) | [Repo](https://github.com/Dootmaan/M2OST) |
| 2025-01-01 MICCAI | [Deep Association Multimodal Learning for Zero-shot Spatial Transcriptomics Prediction (ALIGN-ST)](https://papers.miccai.org/miccai-2025/paper/2218_paper.pdf) | Zero-shot Prediction | H&E + Text | ST (General) | [Repo](https://github.com/DeepMed-Lab-ECNU/ALIGN-ST) |
| 2025-01-01 MICCAI | [Adaptive Spatial Transcriptomics Interpolation via Cross-modal Cross-slice Modeling (C2-STi)](https://papers.miccai.org/miccai-2025/paper/0326_paper.pdf) | Slice Interpolation | H&E + ST | ST (3D) | [Repo](https://github.com/XiaofeiWang2018/C2-STi) |
| 2025-01-01 SPIE | [Renal Cell Type and State Estimation in Brightfield Histology Images](https://doi.org/10.1117/12.3047996) | Cell Type Estimation | H&E + Text | Visium | - |
| 2025-01-01 MIDL | [MagNet: Multi-Level Attention Graph Network for Predicting High-Resolution Spatial Transcriptomics](https://arxiv.org/abs/2502.21011) | High-res ST Prediction | Histology + ST | Visium + High-res | [repo]( https://github.com/Junchao-Zhu/MagNet) |
| 2024-06-17 CVPR | [Accurate Spatial Gene Expression Prediction by Integrating Multi-Resolution Features (TRIPLEX)](https://arxiv.org/abs/2403.07592) | Spatial Gene Expression Prediction | H&E + ST | ST (General) | [Repo](https://github.com/NEXGEM/TRIPLEX) |
| 2024-01-01 MICCAI | [Enhancing Gene Expression Prediction from Histology Images with Spatial Transcriptomics Completion](https://arxiv.org/abs/2407.13027) | Imputation / Prediction | H&E + ST | ST (General) | - |
| 2024-01-01 MICCAI | [Spatial Transcriptomics Analysis of Zero-shot Gene Expression Prediction](https://papers.miccai.org/miccai-2024/paper/2573_paper.pdf) | Zero-shot Prediction | H&E + ST + Text | ST (General) | - |
| 2024-01-01 MICCAI | [Cross-modal Diffusion Modelling for Super-resolved Spatial Transcriptomics](https://papers.miccai.org/miccai-2024/paper/2317_paper.pdf) | Super-resolution | H&E + ST | ST (General) | - |
| 2024-01-01 ISBI | [Forecasting Embryonic Development: A Spatial Transcriptomics Approach](https://ieeexplore.ieee.org) | Spatiotemporal Forecasting | ST + Morphology | ST (General) | - |
| 2023-09-25 NeurIPS | [Spatially Resolved Gene Expression Prediction from H&E Histology Images via Bi-modal Contrastive Learning](https://arxiv.org/abs/2306.01859) | Gene expression prediction | H&E + ST | Both | - |
| 2023-01-03 IEEE/CVF WACV | [Exemplar guided deep neural network for spatial transcriptomics analysis of gene expression prediction](https://openaccess.thecvf.com/content/WACV2023/papers/Yang_Exemplar_Guided_Deep_Neural_Network_for_Spatial_Transcriptomics_Analysis_of_WACV_2023_paper.pdf) | Gene expression | H&E | Spatial Transcriptomics | [Repo](https://github.com/Yan98/EGN) |

See also: [Related Papers](RELATED.md) for datasets, integration methods, representation learning, and other non-prediction papers.