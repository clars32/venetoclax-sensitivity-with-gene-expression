# Ex vivo venetoclax sensitivity in AML (BeatAML2)

BIO 362 final project · Aidan Fewkes & Carter Larsen

Which combination of mutations and gene expression best explains ex vivo venetoclax sensitivity in primary AML
samples, and is apparent venetoclax resistance just general drug insensitivity? The notebook downloads the public
BeatAML 2.0 data (https://biodev.github.io/BeatAML2/), builds a pre-specified feature set, compares mutation-only,
expression-only and combined models with patient-grouped cross-validation, and reports the results and discussion.

## Running
```bash
python -m venv venv && source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook venetoclax_beataml.ipynb             # then Run All
```
The first run downloads about 320 MB into `data/`. A full run takes about 5-10 minutes. Random seeds are fixed, so
results are reproducible.

## Outputs
- `figures/fig1_roc.png`: ROC curves for the mutation-only, expression-only and combined models
- `figures/fig2_odds_ratios.png`: feature effects in the combined model, with and without the general-sensitivity adjustment
- `figures/fig3_general_sensitivity.png`: AUROC with and without the adjustment
- `outputs/table1_auroc.csv`: cross-validated AUROC with 95% CIs for every model
- `outputs/auroc_comparisons.csv`, `outputs/continuous_spearman.csv`, `outputs/fig2_odds_ratios.csv`,
  `outputs/triplet_candidates.csv`, `outputs/analysis_matrix.csv`
