# Lead Scoring Case Study — EdTech Lead Conversion

A data science case study on improving an EdTech company's **lead-to-enrollment conversion rate** by scoring leads with a machine learning model, so the sales team can focus on the leads most likely to convert.

## Results

Logistic regression model, evaluated on the held-out test set:

| Metric | Score |
| --- | --- |
| Accuracy | ~80.5% |
| Precision | ~79.6% |
| Recall | ~70.9% |

The model assigns each lead a conversion probability (lead score), letting the business prioritize follow-up by expected conversion likelihood and choose an operating threshold based on the precision/recall trade-off.

## Business Problem

The EdTech company receives many leads, but only a fraction enroll. Calling every lead equally wastes sales effort. The goal: identify the leads with the highest probability of converting, so effort is spent where it pays off.

## Approach

1. **Data inspection & cleaning** — missing-value analysis, dropping columns with >40% missing, handling nulls
2. **Exploratory data analysis** — univariate and bivariate analysis with inferences for each variable
3. **Data preparation** — encoding Yes/No and categorical variables, train/test split, feature scaling
4. **Feature selection** — Recursive Feature Elimination (RFE) to keep the most predictive variables
5. **Model building** — logistic regression with statsmodels for statistical significance, threshold analysis across probability cut-offs
6. **Evaluation** — accuracy, precision, recall, sensitivity/specificity at multiple thresholds

## Tech Stack

Python · Pandas · NumPy · scikit-learn · statsmodels · Matplotlib · Seaborn · Jupyter Notebook

## Repository Contents

| File | What it is |
| --- | --- |
| `Lead_Case_Study/Lead_case_study_mohan.ipynb` | Full analysis notebook — preprocessing, EDA, model building, evaluation (276 cells) |
| `Lead_Case_Study/Presentation 5.pdf` | Case study presentation with charts, inferences, and the proposed solution |
| `Lead_Case_Study/Q& A_lead_score_mohan.pdf` | Subjective questions and answers explaining the concepts in detail |
| `Lead_Case_Study/Summary.pdf` | Summary report of the lead scoring case study |
| `requirements.txt` | Python dependencies for the notebook |

## How to Run

```bash
git clone https://github.com/manemsai/Lead_Case_Study.git
cd Lead_Case_Study
pip install -r requirements.txt
jupyter notebook Lead_Case_Study/Lead_case_study_mohan.ipynb
```

## Skills Highlighted

Exploratory Data Analysis · Feature Engineering & RFE Feature Selection · Logistic Regression · Model Evaluation & Threshold Tuning · Business Problem Framing · Data Storytelling

## License

MIT — see [LICENSE](LICENSE).
