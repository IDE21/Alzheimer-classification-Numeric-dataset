# Alzheimer's Classification from Clinical Data (Ensembles + XAI)

Classifies people as **Nondemented, Demented or Converted** from 9 clinical and MRI-derived measurements, using Random Forest, XGBoost, LightGBM, CatBoost and voting/stacking ensembles, then explains the predictions with **SHAP** and **LIME**.

> ⚠️ **Research and education only.** This is not a medical device and must not be used for clinical diagnosis.

## Results (test set, 75 samples)

| Model | Accuracy |
|---|---|
| XGBoost | 0.88 |
| LightGBM | 0.91 |
| Stacking ensemble | 0.91 |
| CatBoost | 0.92 |
| Random Forest | 0.92 |
| Voting ensemble | 0.92 |

## Dataset (`data/alzheimer-10 cols ver2 - classification.csv`)

373 rows. The features are `M/F`, `Age`, `EDUC`, `SES`, `MMSE`, `CDR`, `eTIV`, `nWBV` and `ASF`, and the target is `Group`. The columns follow the OASIS-2 longitudinal MRI dataset.

## Limitations

- **CDR almost decides the label.** In this file every `CDR ≥ 1` row is *Demented*, and 188 of 190 *Nondemented* rows have `CDR = 0`. A model using CDR is partly reading the diagnosis back. Results **without CDR** (and without MMSE) would show the real predictive value of the other features.
- OASIS-2 has several visits per person. A random row split can put the same person in train and test.
- The test set is small (75 rows), so ±0.03 differences between models are not meaningful.

## Repository layout

```
Alzheimer_classification_cols.ipynb   # preprocessing, training, tuning, SHAP/LIME
data/                                 # the CSV dataset
models/                               # saved models (.joblib, .pkl, .cbm)
```

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Alzheimer_classification_cols.ipynb
```

The notebook was written for Colab and reads `/content/alzheimer-10 cols ver2 - classification.csv`. Locally, change that path to the file in `data/`.

## Related work

- [Diagnosis of Alzheimer's Disease in Early Stages Using Deep Learning: An XAI and Ground Truth Analysis Approach](https://ieeexplore.ieee.org/document/11521152/) (IEEE, ICAIII 2026)
- [Leveraging Early Diagnosis of Alzheimer's Disease Using Deep Learning and XAI](https://ieeexplore.ieee.org/document/11341770/) (IEEE, FICAC 2025)

## License

Code: [MIT](LICENSE). Data follows the OASIS terms of use.
