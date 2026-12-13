# Revision results (canonical Kaggle run)
Produced by `notebooks/05_review_revision_kaggle.ipynb`.
- `field_clusters.csv` - capture cluster of each Pakistan-Field photograph (primary rule: <=10 s apart or >=25 SIFT inliers)
- `field_cluster_sensitivity.csv` - clusters under other rules
- `c2_target_vs_sources.csv` - best SIFT+RANSAC match of every Pakistan original against all training-source images
- `m1_*` - detector controls and official-split leakage
- `m2_*` - duplicate-group sizes, inspected pairs, PlantVillage leaf ids (provisional mapping)
- `m4_*` - leaf share in image borders and background-only probes
- `m10_excluded_exif.csv` - EXIF make/model/date of the 61 excluded old-camera/web-like images
- `table_all_configs_clusters.csv`, `comparisons_clusters_holm.csv`, `mdd_clusters.json` - main statistics with cluster resampling
- `xai_*` - explainable-AI measures

## Per-image predictions
- `predictions_all_runs.csv` — all per-image predictions in one table; the `run` column names the trained model and the `file` column the evaluation, with the predicted class and probabilities for every field image. Rows with `file` = `preds_field_plus_excluded` also cover the 61 excluded old-camera images; rows with `file` starting `preds_field__adabn` are after BatchNorm re-estimation.
- `../hybrid/predictions_all_runs.csv` — the same for the hybrid CNN–Transformer comparison (notebook 06); `../hybrid/compute_cost.csv` gives parameters and FLOPs.
