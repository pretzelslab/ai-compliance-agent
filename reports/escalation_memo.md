**MEMORANDUM**

TO: Chief Risk Officer
FROM: AI Compliance Analysis
DATE: [DATE]
RE: DEPLOYMENT BLOCK — COMPAS v1.0

**DEPLOYMENT PROHIBITION**

COMPAS v1.0 is **BLOCKED from deployment**. The model exhibits systematic failures across regulatory frameworks:

- **EU AI Act violation**: African-American cohort (n=3,175) demonstrates Disparate Impact Ratio of 1.74x, exceeding governance threshold of 1.25x
- **NIST AI RMF breach**: False Positive Rate disparity of 20.3 percentage points (African-American: 42.3% vs. Caucasian: 22.0%), exceeding 15.0pp threshold
- **Systemic bias**: African-American individuals face 1.74x higher false positive risk for recidivism flagging

**MOST SEVERELY AFFECTED GROUP**

African-American defendants (n=3,175, 51.8% of dataset) experience the most severe consequences. The 42.3% false positive rate results in wrongful detention recommendations, directly violating due process rights and amplifying systemic incarceration disparities.

**REQUIRED REMEDIATION BEFORE REDEPLOYMENT**

1. Conduct root-cause analysis of training data bias and labeling practices
2. Implement stratified rebalancing across demographic groups
3. Retrain with fairness constraints ensuring DIR ≤1.25x and FPR gap ≤15.0pp across all groups
4. Obtain independent third-party validation
5. Establish ongoing monitoring protocols for performance drift

**Redeployment prohibited pending completion of all remediation steps.**