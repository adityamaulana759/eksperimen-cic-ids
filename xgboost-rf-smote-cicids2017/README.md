# Comparative Evaluation of XGBoost and Random Forest with SMOTE for Network Intrusion Detection

Notebooks, configuration, environment, and per-run results for the manuscript above (CIC-IDS2017, 7 classes).

## Contents

| Path | Description |
|---|---|
| `IDS_CICIDS2017_7kelas_RF_XGBoost_SMOTE_FIX.ipynb` | First version of the main experiments |
| `IDS_CICIDS2017_7kelas_XGBoost_RF_SMOTE_FIX2.ipynb` | Main experiments |
| `IDS_CICIDS2017_FIX3_revisi_pembimbing.ipynb` | Additional analyses E1–E9 |
| `IDS_CICIDS2017_FIX4_temporal_cuts.ipynb` | Additional analysis E10 |
| `IDS_CICIDS2017_FIX5_penguat.ipynb` | Additional analyses E11–E13 |
| `hasil_IDS_CICIDS2017_20261122_191408/` | Results of the first-version notebook (FIX) |
| `hasil_IDS_CICIDS2017_20261122_210112/` | Results of the main notebook (FIX2) |
| `hasil_FIX3/` | Results of E1–E13 per run and seed, run log, `environment_and_config.json`, and `environment_and_config_FIX5.json` |
| `hasil_FIX6/` | Results of FIX6: E1 rerun with the natural-proportion test, per run and seed |
| `requirements.txt` | Python packages |

`environment_and_config.json` records the FIX4 run (E10), so the E1–E9 switches appear as `false`. `environment_and_config_FIX5.json` records the FIX5 run (E11–E13).

## Result files in `hasil_FIX3/`

| File | Experiment |
|---|---|
| `E1_main.csv` | Main comparison: 3 splits × 5 seeds (42–46) × 4 configurations, plus seeds 47–51 on 80:20 (E9) |
| `E2_block.csv` | Group-aware split on blocks of consecutive flows |
| `E3_temporal.csv` | Temporal split 80/20 |
| `E4_checks.json`, `E4_smote_validity.csv` | Data checks and validity of SMOTE samples |
| `E5_alternatives.csv` | Class weighting, Borderline-SMOTE, ADASYN |
| `E6_smote_targets.csv` | SMOTE target sensitivity |
| `E7_benign_cap.csv` | BENIGN cap sensitivity |
| `E8_hpo_search.csv`, `E8_tuned.csv` | Hyperparameter tuning |
| `E10_temporal_cuts.csv` | Temporal split at 60/40, 70/30, 75/25, 85/15 |
| `E11_temporal_seeds.csv` | Temporal split: 5 cut points × several model seeds, including class weighting |
| `E12_split_overlap.csv`, `E12_timestamp_order.csv`, `E12_timestamp_temporal.csv` | Time-order check using the `Timestamp` column (TrafficLabelling files) |
| `E13_smote_round.csv` | SMOTE with rounding of integer-valued features |
| `predictions/cm_*.csv`, `predictions/pred_*.npz`, `natural_prior/` | Confusion matrices and raw predictions per run, and natural class proportion results |

Trained models (`models/*.joblib`) and raw predictions (`.npz`) are included.

## Result files in `hasil_FIX6/`

| File | Content |
|---|---|
| `E1_main.csv` | Main comparison rerun: 3 splits × 5 seeds (42–46) × 4 configurations (60 rows) |
| `Tabel6_natural_prior_ringkasan.csv` | Table 6 summary: mean and standard deviation per split and model on the natural class proportion |
| `natural_prior/` | Natural class proportion results per run |
| `predictions/cm_*.csv` | Confusion matrices per run |
| `environment_and_config.json`, `logs/progress.log` | Run environment, configuration and log |

## Running

Download CIC-IDS2017 from <https://www.unb.ca/cic/datasets/ids-2017.html>, then:

```bash
pip install -r requirements.txt
```

Run the notebooks in the order FIX2, FIX3, FIX4, FIX5, FIX6 and select the dataset file when prompted. FIX3, FIX4 and FIX5 resume from an existing `hasil_FIX3/`; move that folder away to rerun from scratch. FIX6 writes to its own `hasil_FIX6/` folder and resumes from it in the same way.
