# Comparative Evaluation of XGBoost and Random Forest with SMOTE for Network Intrusion Detection

Notebooks, configuration, environment, and per-run results for the manuscript above (CIC-IDS2017, 7 classes).

## Contents

| Path | Description |
|---|---|
| `IDS_CICIDS2017_7kelas_RF_XGBoost_SMOTE_FIX.ipynb` | First version of the main experiments |
| `IDS_CICIDS2017_7kelas_XGBoost_RF_SMOTE_FIX2.ipynb` | Main experiments |
| `IDS_CICIDS2017_FIX3_revisi_pembimbing.ipynb` | Additional analyses E1–E9 |
| `IDS_CICIDS2017_FIX4_temporal_cuts.ipynb` | Additional analysis E10 |
| `hasil_IDS_CICIDS2017_20261122_191408/` | Results of the first-version notebook (FIX) |
| `hasil_IDS_CICIDS2017_20261122_210112/` | Results of the main notebook (FIX2) |
| `hasil_FIX3/` | Results of E1–E10 per run and seed, run log, and `environment_and_config.json` |
| `requirements.txt` | Python packages |

`environment_and_config.json` records the last run (E10), so the E1–E9 switches appear as `false`.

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
| `predictions/cm_*.csv`, `predictions/pred_*.npz`, `natural_prior/` | Confusion matrices and raw predictions per run, and natural class proportion results |

Trained models (`models/*.joblib`) and raw predictions (`.npz`) are included.

## Running

Download CIC-IDS2017 from <https://www.unb.ca/cic/datasets/ids-2017.html>, then:

```bash
pip install -r requirements.txt
```

Run the notebooks in the order FIX2, FIX3, FIX4 and select the dataset file when prompted. FIX3 and FIX4 resume from an existing `hasil_FIX3/`; move that folder away to rerun from scratch.
