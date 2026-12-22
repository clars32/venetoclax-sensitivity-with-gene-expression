# What makes leukemia samples sensitive to venetoclax?

Venetoclax is a common treatment for acute myeloid leukemia (AML), but
responses vary widely. This project uses public data from
[BeatAML 2.0](https://biodev.github.io/BeatAML2/) to ask three questions about
samples tested against the drug in the lab:

1. Which mutations and gene expression features best explain sensitivity?
2. Do mutations alone, as used in many clinical risk tools, explain it as well?
3. Is apparent resistance to venetoclax just resistance to drugs in general?

## Results

**Gene expression separated sensitive from resistant samples far better than
mutations did.** Adding mutations to expression made almost no difference, and
neither did adjusting for general drug sensitivity.

| Logistic regression model | AUROC | 95% CI |
|---|---|---|
| Mutations only | 0.667 | 0.595–0.739 |
| Gene expression only | 0.985 | 0.972–0.994 |
| Mutations + expression | 0.986 | 0.972–0.995 |
| Mutations + expression + general drug sensitivity | 0.985 | 0.972–0.995 |
| General drug sensitivity only | 0.537 | 0.461–0.610 |

All models also include age and sample source. An AUROC of 0.5 is no better
than guessing, and 1.0 is perfect. Random forest models gave a similar
pattern.

![ROC curves for the mutation-only, expression-only and combined models](figures/fig1_roc.png)

## How it works

- **Data:** 364 samples from 336 patients had venetoclax response, mutation and
  gene expression data.
- **Outcome:** the main comparison is the most sensitive third against the
  least sensitive third: 244 samples from 229 patients.
- **Features:** 8 mutations and 10 expression features, chosen in advance from
  published work on venetoclax, the BCL2 family and monocytic markers.
- **Testing:** 5-fold cross-validation repeated 5 times. Samples from the same
  patient never appear in both the training and test sets.

## Limitations

- **The middle third is left out** of the main comparison, which makes the
  groups easier to tell apart. AUROC would likely be lower across all samples.
- **These are lab results, not patient outcomes.** The samples were tested
  outside the body, without the azacitidine that is often given with
  venetoclax.
- **There is no outside validation.** The models were trained and tested on
  BeatAML data only.

## Run it yourself

```bash
git clone https://github.com/clars32/venetoclax-sensitivity-with-gene-expression.git
cd venetoclax-sensitivity-with-gene-expression
python -m venv venv
source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook venetoclax_beataml.ipynb
```

Then choose **Run All**. The first run downloads about 320 MB into `data/`, and
a full run takes about 5–10 minutes. Random seeds are fixed.

## Files

| File | Contents |
|---|---|
| `venetoclax_beataml.ipynb` | The full analysis and discussion |
| `figures/fig1_roc.png` | ROC curves for the three main models |
| `figures/fig2_odds_ratios.png` | Feature effects, with and without the general sensitivity adjustment |
| `figures/fig3_general_sensitivity.png` | AUROC with and without the adjustment |
| `outputs/table1_auroc.csv` | AUROC and confidence intervals for every model |
| `outputs/auroc_comparisons.csv` | Differences in AUROC between models |
| `outputs/continuous_spearman.csv` | Results when predicting the response value instead of the two groups |
| `outputs/fig2_odds_ratios.csv` | Numbers behind figure 2 |
| `outputs/triplet_candidates.csv` | Number of samples tested and fraction sensitive for other drugs |
| `outputs/analysis_matrix.csv` | The combined dataset, one row per sample |
| `outputs/pred_sensitive_vs_venetoclax_exposure.csv` | Predicted sensitivity alongside treatment history |

## Credits

By Aidan Fewkes and Carter Larsen, for BIO 362 at Brigham Young University,
December 2026.

Data: Bottomly D, et al. Integrative analysis of drug response and clinical
outcome in acute myeloid leukemia. *Cancer Cell* 40(8):850–864, 2022.
[doi.org/10.1016/j.ccell.2022.07.002](https://doi.org/10.1016/j.ccell.2022.07.002).
The notebook lists the other papers this work builds on.