# Early trio exome sequencing: health economic modeling

Independent educational two-arm reconstruction of Crawford et al. (2021), *Genetics in Medicine*, 23, 1854–1863. DOI: [10.1038/s41436-021-01210-0](https://doi.org/10.1038/s41436-021-01210-0).

## Objective
Compare early trio WES with typical care followed by trio WES when diagnosis remains unconfirmed in newborns suspected of severe mitochondrial disorders. The hybrid model combines a diagnostic decision tree and post-discharge cohort state-transition model. Costs are in 2019 USD; the horizon is 25 years with annual cycles and 3% discounting.

## Run
Install dependencies with `pip install -r requirements.txt`, open `early_wes_economic_evaluation.ipynb` in Jupyter and run all cells. Results and figures are written to `results/`.

## Scope and limitations
- Partial reconstruction, not an exact replication or official EGSOE/HCHE model. No patient-level data were used.
- Published diagnostic probabilities, lengths of stay, mortality and utilities are used; rounded residual probabilities are calculated to preserve probability mass. Published conditional probabilities imply different disease prevalence across arms, limiting causal interpretation.
- Post-discharge reward timing (half-cycle correction), annual age bands and cost allocation are reconstruction assumptions. The discharge node is treated as an entry point to the alive/dead model. The exact original reward implementation is not established.
- PSA uses illustrative 10% coefficients of variation, with probability constraints and shared parameters across arms; it is not an exact replication of the publication's uncertainty calibration. DSA covers selected parameters only.
- Diagnostic accuracy is checked against published rounded values. Other discrepancies are shown in `results/validation.csv`; matching selected outcomes is not external validation.
- WGS and German GKV costs are future extensions, requiring appropriate evidence. Hypothetical WTP thresholds are not German reimbursement rules.
- Some published costs/utilities are proxies from other diseases, and mortality assumptions rely partly on expert opinion. Model results should not guide individual clinical decisions.

## Outputs
Base case, comparison with publication, one-way sensitivity analysis, probabilistic sensitivity analysis (2,500 draws), survival curves, tornado diagram, cost-effectiveness plane and acceptability curve.

## Base-case comparison

| Outcome | Early WES published | Early WES reconstructed | Typical care published | Typical care reconstructed |
|---|---:|---:|---:|---:|
| Correct classification | 0.900 | 0.900 | 0.790 | 0.795 |
| NICU survival | 0.640 | 0.642 | 0.640 | 0.639 |
| NICU cost (USD, healthcare) | 208,923 | 198,348 | 259,832 | 256,819 |
| Discounted QALYs | 1.090 | 1.372 | 1.120 | 1.403 |
| Total cost (USD, societal) | 282,281 | 508,012 | 334,170 | 568,098 |

Long-term costs and QALYs differ substantially. The implied disease prevalence (TP + FN) is approximately 88.4% versus 82.1%, limiting causal interpretation.

## Figures

![survival](results/survival.png)

![tornado](results/tornado.png)

![ce_plane](results/ce_plane.png)

![ceac](results/ceac.png)

## Development disclosure

Developed with AI assistance as an educational portfolio project. The code and interpretation should be reviewed by the portfolio author before presentation.
