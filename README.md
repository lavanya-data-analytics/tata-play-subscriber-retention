# Tata Play Subscriber Retention & Support Copilot

## Overview

This project focuses on analysing Tata Play subscriber data, predicting customer churn, identifying customer segments, estimating revenue at risk, and exploring LLM-based customer support automation.

The project uses Python, Pandas, SQL, Scikit-learn, SQLite, and LangChain.

**Project status:** Parts A, B, C and Part D Tasks 1–3 completed. Part D Tasks 4–5 are incomplete.

## Reproduce

The submitted Jupyter Notebook contains the project code cells and saved outputs.

**Current repository limitation:** The notebook has been uploaded, but the separate Python source files, generated datasets, database, model files and output CSV/JSONL files have not yet been uploaded as individual repository files. Therefore, the complete project cannot currently be reproduced from a fresh environment using this repository alone.

To inspect the work:

1. Clone the repository:
   ```bash
   git clone https://github.com/lavanya-data-analytics/tata-play-subscriber-retention.git
   cd tata-play-subscriber-retention
   ```
2. Open the uploaded `Copy_of_Tata_Play_Project.ipynb` notebook in Google Colab or Jupyter Notebook.
3. Review the saved code cells and outputs.

## Part A

### Data Foundation

Completed data auditing, cleaning, SQLite database creation and SQL analysis.

Key results:

- Original subscriber records: 2,400.
- Duplicate subscriber records identified: 15.
- Duplicate recharge records identified: 60.
- Clean subscriber records: 2,400.
- Clean recharge records: 12,985.
- Plan records: 6.
- Invalid subscriber references removed: 10.
- SQLite tables created: subscribers, recharges and plans.
- Subscribers without a successful recharge identified: 76.

SQL analysis included revenue by subscription plan, unsuccessful recharge analysis, city ranking and running recharge totals.

## Part B

### Churn Prediction You Can Trust

Developed and evaluated churn prediction models using a leakage-aware machine learning workflow.

Key results:

- Total subscribers: 2,400.
- Retained subscribers: 1,886.
- Churned subscribers: 514.
- Overall churn rate: 21.42%.
- Training records: 1,440.
- Validation records: 480.
- Test records: 480.
- Model features: 16 before preprocessing.
- Processed feature dimensions: 31.

Leakage experiment:

- Validation accuracy with leakage: 98.3%.
- Churn F1-score with leakage: 0.961.
- Validation accuracy without leakage: 82.3%.
- Churn F1-score without leakage: 0.514.

Final test results:

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | — | — |
| Precision | 0.457 | 0.525 |
| Recall | 0.835 | 0.718 |
| F1-score | 0.591 | 0.607 |
| Business cost | ₹51,000 | ₹54,900 |

Model selection was based on validation business cost. Random Forest was selected because its validation cost was ₹53,100, compared with ₹56,400 for Logistic Regression.

The selected Random Forest model achieved a test recall of 0.718 and F1-score of 0.607.

Top churn factors included:

1. Support calls in the last 90 days.
2. Recency of recharge.
3. Subscriber tenure.
4. Successful recharges in the last six months.
5. HD viewing hours per week.

## Part C

### Customer Segmentation, Spend Model and Revenue at Risk

Completed customer segmentation, revenue prediction and retention prioritisation.

**Customer segmentation**

K-Means clustering was evaluated for K values from 2 to 8. Four customer segments were selected.

| Segment | Customers | Average Tenure | Churn Rate |
|---|---:|---:|---:|
| Budget Casual Users | 593 | 23.58 months | 22% |
| Loyal Standard Users | 543 | 34.16 months | 13% |
| Premium Engaged Users | 480 | 34.20 months | 11% |
| New At-Risk Users | 784 | 6.32 months | 33% |

**Revenue prediction**

Regression models were evaluated to estimate next-cycle recharge revenue for active subscribers.

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 0.993 | ₹20.16 | ₹24.70 |
| Ridge Regression | 0.993 | ₹20.12 | ₹24.66 |
| Lasso Regression | 0.993 | ₹19.99 | ₹24.54 |

Ridge and Lasso regularisation were also evaluated using cross-validation.

Ridge showed better coefficient stability than Linear Regression in the stability experiment.

**Revenue at risk**

Revenue at risk was estimated using:

Churn Probability × Predicted Next-Cycle Recharge

Key results:

- Total estimated revenue at risk across the 480 test subscribers: ₹63,005.13.
- Revenue at risk among the top 15 priority subscribers: ₹8,716.53.
- Churned subscribers among the top 15: 12 (80%).

These figures are based on the test dataset and are illustrative rather than a forward-looking business evaluation.

## Part D

### Support Copilot: Prompts, Validation, Retrieval and Retention Briefs

**Task 1 – LLM Client: Completed**

Created and tested an LLM client using a mock LLM endpoint.

Tested authentication errors, invalid URLs, token limits, conversation memory and rate-limit retry behaviour.

Thirty simple calls resulted in three rate-limited responses that recovered after retries, with 33 total post calls.

**Task 2 – Ticket Classification: Completed**

Analysed 150 customer support tickets.

- Readable tickets: 146.
- Unreadable tickets: 4.
- Zero-shot accuracy: 84.25%.
- Few-shot accuracy: 97.26%.
- Improvement: 13.01 percentage points.
- Few-shot classification errors: 4.

The four classification errors highlighted the importance of handling negation in cancellation-related messages.

**Task 3 – Structured Ticket Extraction: Completed**

Implemented structured extraction with Pydantic validation.

- Total tickets processed: 150.
- Valid first attempts: 118.
- Recovered through retries: 28.
- Manual review cases: 4.
- Valid extractions: 146.
- Records requesting refunds: 31.
- Records with missing subscriber IDs: 75.

**Task 4 – Retrieval-Augmented Generation (RAG): Incomplete**

RAG implementation and evaluation were not completed.

**Task 5 – Retention Copilot: Incomplete**

The retention copilot and retention brief generation were not completed.

## Limitations and Next Steps

1. Complete the RAG implementation and evaluation.
2. Develop the retention copilot and generate retention briefs.
3. Upload the separate source code files and required project dependencies.
4. Upload generated datasets, SQL files, model files and output files.
5. Add the required `.gitignore` and `requirements.txt`.
6. Verify that the entire project can be reproduced from a fresh environment.

This submission represents the work completed up to Part D Task 3. The incomplete tasks and missing standalone project artifacts are acknowledged.
