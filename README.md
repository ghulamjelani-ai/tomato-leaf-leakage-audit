Tomato leaf disease classifiers: a leakage-controlled cross-dataset audit

Code, split manifests, duplicate lists and per-image results for the paper "Auditing Tomato Leaf Disease Classifiers Under Leakage Control: Verified Duplication, Shortcut Cues, and Transfer to In-Field Phone Images" (Ghulam Jelani, Maria Tariq — Department of Computer Science, Lahore Garrison University, Lahore, Pakistan). Manuscript in preparation.

What this repository contains
Notebook	Platform	What it does
00_data_setup.ipynb	Colab	Downloads PlantVillage, Netrokona, PlantDoc and the Pakistan dataset; preprocessing (EXIF transpose, ≤512 px, JPEG q95)
01_inventory_and_leakage_audit.ipynb	Colab	E1 duplicate audit (SHA-1, ResNet-50 cosine, invariant pHash), Pakistan provenance, naive-split leakage
01b_pakistan_official_split.ipynb	Colab	SIFT + RANSAC verification of leakage in the official Pakistan split
02_splits_and_training.ipynb	Kaggle	Group-aware splits, E2 (single-source) and E3 (multi-source) training, E4 shortcut probes
03_rq3d_e5_stats_figures.ipynb	Colab	Border-colour analysis, E5 colour interventions, statistics, figures
04_revision_experiments.ipynb	Colab	E6 field-trained references, E7 AdaBN and MixStyle, E8 DINOv2 linear probe, sensitivity analyses
05_review_revision_kaggle.ipynb	Kaggle	Field capture clusters, cluster-bootstrap statistics with Holm correction, detector controls, Pakistan copy check against all sources, duplicate-group and leaf-level checks, background-only probes, canonical E7/E8 runs, E10 explainable AI (Grad-CAM, attention rollout)
06_hybrid_cnn_transformer_kaggle.ipynb	Kaggle	E9 hybrid CNN–Transformer (ResNet-18 stem + DeiT-S blocks) compared with its components
Results folder
results/ — split manifest (splits_v1.csv), image inventory with duplicate groups, duplicate-pair lists (pairs_cosine.csv, pairs_phash.csv), Pakistan provenance and official-split leakage, and the E2/E3 result tables.
results/revision/ — field capture clusters, cluster-based statistics, controls, explainable-AI measures and all per-image predictions (predictions_all_runs.csv). See its own README.md.
results/hybrid/ — per-image predictions and compute cost of the hybrid model comparison.
Data

All four datasets are public; this repository does not redistribute images.

PlantVillage — https://github.com/spMohanty/PlantVillage-Dataset (CC BY-SA 3.0)
Netrokona tomato dataset — Mendeley Data, doi:10.17632/swtt5wy2pr.1
PlantDoc — https://github.com/pratikkayal/PlantDoc-Dataset (CC BY 4.0)
Tomato Leaf Disease Classification Dataset in Pakistan — Mendeley Data, doi:10.17632/3mbnb82mxd.2
How to reproduce
Run 00 and 01 (and 01b) in Google Colab; they write to MyDrive/tomato_xdomain/.
Run 02 on Kaggle with a T4 GPU.
Run 03 and 04 in Colab with a T4 GPU (Runtime → Run all; both are resumable).
Run 05 and 06 on Kaggle with a T4 GPU (Run All in an interactive session).

Software versions are in requirements.txt (Kaggle: PyTorch 2.11.0, torchvision 0.26.0, timm 1.0.30, OpenCV 4.14.0, Python 3.13). Seeds: splits 42; training 0, 1, 2; bootstrap 0.

Key results (Pakistan-Field: 142 in-field phone photographs in 45 capture clusters, ensemble macro-F1)

Confidence intervals and p-values resample the 45 capture clusters, not single images.

Setting	Macro-F1
Always predicting "healthy"	0.159
ResNet-18 trained on PlantVillage	0.149
ResNet-18 trained on Netrokona → + AdaBN	0.087 → 0.374
DeiT-S, three sources, domain-balanced	0.488
DINOv2 linear probe, three sources	0.545 [0.452, 0.632]
Field-trained references (5-fold, cluster-grouped)	0.595–0.617
Official Pakistan split: 62.5% (95% CI 58.9–66.0%) of test images have a SIFT-verified copy in training.
348 of the 830 original Pakistan photographs (41.9%) are copies of PlantDoc images.
No field photograph has a copy in any training source.
MixStyle and the hybrid CNN–Transformer did not improve field transfer.
Citation

If you use this code, please cite the paper (citation will be added after publication).

License

Code: MIT (see LICENSE). Dataset licences remain with their original authors.
