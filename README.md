# Lead Scoring Case Study

This is a case study I did for an EdTech company. They get a lot of leads, but only some of them actually enroll. The idea is simple: score each lead by how likely they are to convert, so the sales team calls the good leads first instead of calling everyone in the same order.

## Results

I used logistic regression. On the test data:

| Metric | Score |
| --- | --- |
| Accuracy | ~80.5% |
| Precision | ~79.6% |
| Recall | ~70.9% |

## What I did

1. **Cleaned the data.** Checked missing values, dropped columns that were mostly empty, handled the rest.
2. **EDA.** Looked at each variable on its own and against conversion, and wrote down what I found.
3. **Prepared the data.** Converted Yes/No and category columns to numbers, split train/test, scaled the features.
4. **Selected features with RFE**, so the model only uses the variables that actually help.
5. **Built the model** with logistic regression, using statsmodels to check which variables are statistically significant.
6. **Checked different thresholds.** A higher cut-off means fewer but better leads. I compared accuracy, precision and recall at each level so the business can pick what suits them.

## Files

| File | What it is |
| --- | --- |
| `Lead_Case_Study/Lead_case_study_mohan.ipynb` | The full notebook, from cleaning to evaluation |
| `Lead_Case_Study/Presentation 5.pdf` | My presentation of the analysis and the solution |
| `Lead_Case_Study/Q& A_lead_score_mohan.pdf` | Questions and answers on the concepts used |
| `Lead_Case_Study/Summary.pdf` | Short summary report |
| `requirements.txt` | Packages needed to run the notebook |

## How to run

```bash
git clone https://github.com/manemsai/Lead_Case_Study.git
cd Lead_Case_Study
pip install -r requirements.txt
jupyter notebook Lead_Case_Study/Lead_case_study_mohan.ipynb
```

## Tools used

Python, Pandas, NumPy, scikit-learn, statsmodels, Matplotlib, Seaborn

## License

MIT. See [LICENSE](LICENSE).
