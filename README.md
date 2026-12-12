# Tomato leaf disease classifiers: a leakage-controlled cross-dataset audit

Code and results for the paper
**"Leakage-controlled auditing of tomato leaf disease classifiers: verified train–test duplication, shortcut cues, and field transfer below trivial baselines"**
(Ghulam Jelani, Maria Tariq — Lahore Garrison University; submitted to *Smart Agricultural Technology*).

## What this repository contains
| Notebook | Platform | What it does |
|---|---|---|
| `00_data_setup.ipynb` | Colab | Downloads PlantVillage, Netrokona, PlantDoc and the Pakistan dataset; preprocessing (EXIF transpose, ≤512 px, JPEG q95) |
| `01_inventory_and_leakage_audit.ipynb` | Colab | Duplicate audit (SHA-1, ResNet-50 cosine, invariant pHash), Pakistan provenance, naive-split leakage |
| `01b_pakistan_official_split.ipynb` | Colab | SIFT + RANSAC verification of leakage in the official Pakistan split, positive/negative controls |
| `02_splits_and_training.ipynb` | Kaggle | Group-aware splits, E2 (single-source) and E3 (multi-source) training, shortcut probes |
| `03_rq3d_e5_stats_figures.ipynb` | Colab | Border-colour analysis (RQ3-D), colour interventions (E5), group bootstrap + Holm statistics, figures |
| `04_revision_experiments.ipynb` | Colab | Field-trained reference (E6), AdaBN and MixStyle (E7), DINOv2 linear probe (E8), sensitivity analyses |

`results/` holds the split manifest, provenance and duplicate lists, and all result tables used in the paper.

## Data
All four datasets are public; this repository does **not** redistribute images.
- PlantVillage — https://github.com/spMohanty/PlantVillage-Dataset (CC BY-SA 3.0)
- Netrokona tomato dataset — Mendeley Data, doi:10.17632/swtt5wy2pr.1 (CC BY 4.0)
- PlantDoc — https://github.com/pratikkayal/PlantDoc-Dataset (CC BY 4.0)
- Tomato Leaf Disease Classification Dataset in Pakistan — Mendeley Data, doi:10.17632/3mbnb82mxd.2 (CC BY 4.0)

## How to reproduce
1. Run `00` and `01` in Google Colab (they write to `MyDrive/tomato_xdomain/`).
2. Run `02` on Kaggle with a T4 GPU (E2, E3, probes).
3. Run `03` and `04` in Colab with a T4 GPU (**Runtime → Run all**; both are resumable).

Software: Python 3.13, PyTorch 2.11 (Kaggle) / 2.14 (Colab), torchvision 0.26 / 0.29, timm, scikit-learn, OpenCV.
Seeds: splits 42; training 0, 1, 2; bootstrap 0.

## Key results (Pakistan-Field, 142 in-field phone images, macro-F1)
| Setting | Macro-F1 |
|---|---|
| Always predicting "healthy" | 0.159 |
| ResNet-18 trained on PlantVillage | 0.149 |
| ResNet-18 trained on Netrokona → + AdaBN | 0.095 → 0.364 |
| DINOv2 linear probe, three sources | 0.545 |
| Field-trained reference (5-fold CV) | 0.599 |

Official Pakistan split: 62.4% of test images have a SIFT-verified copy in training.

## Citation
If you use this code, please cite the paper (citation will be added after publication).

## License
Code: MIT (see `LICENSE`). Dataset licences remain with their original authors.
