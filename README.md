Loan Default Prediction (SAS Enterprise Miner & Tableau)

Business Problem
A financial institution needs to predict which loan applicants are likely to default. The goal is to minimize financial losses by catching high-risk applicants without unfairly rejecting creditworthy ones.

Methodology
Data Preparation: Cleaned a 45,000-record dataset. Handles extreme outliers (income up to $7.2M) using log transformation. Removed multicollinearity by rejecting age and employment experience.
Exploratory Analysis (Tableau): Segmented borrowers using clustering an identified key risk drivers (Debt-to-Income ration, prior defaults, and home ownership). 
Predictive Modeling (SAS): Partitioned data 60/20/20. Compared Logistic Regression, Neural Networks, and Classification Trees.

Champion Model: ClassTree B3D6
Validation Accuracy: 92.01%
Holdout Accuracy (Unseen Data): 91.53%
Default Recall: 87.38% (Captured 1,454 of 1,664 actual defaults)
F1 Score: 79.24%

The Decision Tree outperformed the Neural Network because it provided highly accurate, transparent "if-then" rules that can be audited by regulators.

Business Recommendations
1. Deploy as a Triage Engine: Use the tree's rules to flag high-risk applicants automatically.
2. Route Borderline Cases: Applicants with a probability between 0.35 and 0.65 should be sent to manual review to prevent unfairly rejecting good borrowers.
3. DTI Guardrails: Enforce stricter requirements for renters whose loan exceeds 25% of their income.
