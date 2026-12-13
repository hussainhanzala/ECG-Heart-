# Label-efficient ECG classification under dataset shift

Does pretraining help ECG classification when only a few patients have labels, and does that benefit survive a change of country?

This project compares a small supervised 1D ResNet with two pretrained ECG models (ECG-CPC and ECGFounder) on six conditions. Models are trained on PTB-XL (Germany) with 10%, 25% and 100% of training patients labelled, and tested without retraining on CODE-test (Brazil).

**Status:** Week 3 of 12 (code ready for Weeks 1–3). Full report: `docs/REPORT.md` / `docs/REPORT.docx`.

## Six target conditions

| Target | Condition | PTB-XL code | CODE-test column |
| --- | --- | --- | --- |
| 1dAVb | First-degree AV block | 1AVB | 1dAVb |
| RBBB | Right bundle branch block | CRBBB | RBBB |
| LBBB | Left bundle branch block | CLBBB | LBBB |
| SB | Sinus bradycardia | SBRAD | SB |
| AF | Atrial fibrillation | AFIB | AF |
| ST | Sinus tachycardia | STACH | ST |

The mapping is provisional until the definition audit in `docs/label_mapping.md` is finished.

## Repository layout

```
src/ecgdata.py        data loading, label mapping, checks, plots
src/preprocess.py     resampling, padding, filtering, normalisation
src/models.py         download and smoke-test the pretrained models
src/budgets.py        nested patient-level label budgets (10/25/100%)
src/xresnet1d.py      supervised baseline network
src/train.py          baseline training and validation-only evaluation
src/metrics.py        AUROC, average precision, grouped bootstrap
scripts/make_report.py builds docs/REPORT.md and .docx from saved outputs
notebooks/            Colab notebooks in order: 01 data, 02 models, 03 baseline
docs/protocol.md      the study protocol (frozen in Week 6)
docs/label_mapping.md label-definition audit
tests/                quick checks that run without downloading data
results/              small outputs only (tables, figures); no raw data
```

## How to run

1. Open `notebooks/01_week1_data_setup.ipynb` in Google Colab.
2. Set `REPO_URL` in the first cell to this repository.
3. Run all cells. Data is stored in Google Drive under `MyDrive/ecg_project/`.

Quick checks (no data needed): `python tests/test_ecgdata.py`, `python tests/test_preprocess.py`, `python tests/test_week3.py`. In Colab also: `python tests/test_model_torch.py`.

Rebuild the report after any notebook: `python scripts/make_report.py --results /content/drive/MyDrive/ecg_project/results`

## Data

- PTB-XL 1.0.3: Wagner et al., Scientific Data 2020. https://physionet.org/content/ptb-xl/1.0.3/
- CODE-test: Ribeiro et al., Nature Communications 2020. https://doi.org/10.5281/zenodo.3625006

Raw data is never committed to this repository. Check each dataset's licence before reuse.

## Rules this project follows

1. Splits are by patient, using PTB-XL's official folds (1–8 train, 9 validation, 10 test).
2. Test sets are not looked at until all settings are frozen (Week 6).
3. CODE-test is never used to choose models, thresholds or preprocessing.
4. Every run records its seed, configuration, checkpoint and code commit.
