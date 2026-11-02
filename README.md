# PRNet-TL: Pathway-Score Transfer Learning for Drug Response Prediction

PRNet-TL predicts drug response from pathway-level scores using transfer learning. A residual neural network is pre-trained on GDSC cell lines, then fine-tuned and evaluated on CCLE, PDX, TCGA and an independent clinical GEO cohort, with 5-fold cross-validation and a disease-module analysis.

| Component | Description |
|---|---|
| Source domain | GDSC cell lines, drug sensitivity (AUC) |
| Target domains | CCLE, PDX, TCGA, GEO external cohort (GSE9782, 169 patients) |
| Features | Pathway-level scores shared by source and target |
| Preprocessing | `StandardScaler` + PCA (98% variance), fit on GDSC only |
| Model | Residual MLP (BatchNorm, dropout, L2) |
| Transfer | Source pre-training → head-only fine-tuning → full fine-tuning (BatchNorm frozen) |
| Evaluation | Held-out test sets and 5-fold cross-validation |
| Metrics | ROC-AUC, AUPR, balanced accuracy, F1, MCC, precision, recall, specificity |


## Installation

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow xgboost imbalanced-learn
```

## Usage

1. Put the GDSC and target CSV files in the working directory and set `GDSC_FILE`, `GEO_FILE` and `SAVE_DIR` at the top of each script.
2. Run the main pipeline first (it saves the source and transfer models), then the baselines and CV scripts:

```bash
python bortezomib_gdsc_geo_no_smote_test15.py
python bortezomib_baselines_gdsc_to_geo.py
python bortezomib_5fold_cv_gdsc_to_geo.py
python bortezomib_cv5_heldout_test.py
```

**Input format:** the GDSC file needs an `AUC` column; the target file needs a binary `Response` column (0 = resistant, 1 = sensitive); both use the same pathway-score column names. Data files are not included.




## Citation

```bibtex
@article{prnet_tl,
  title   = {PRNet-TL- Pathway residual neural network for transfer learning and disease-specific drug response prediction},
  author  = {Yerra Ushakiran, Vishal Singh, Debmalya Sen, Sana Munquad, Asim Bikas Das1*},
  journal = {Scientific reports},
  year    = {2026}
}
```

## License

Add a license (for example MIT) before publishing.

## Contact

Usha, Department of Biotechnology, NIT Warangal — _<yu22btr1r05@student.nitw.ac.in>_
