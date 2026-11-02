# COMPLIANCE REPORT: COMPAS v1.0 RECIDIVISM MODEL

**REGULATORY THRESHOLDS BREACHED**

The model violates multiple critical standards:

- **Disparate Impact Ratio (DIR)**: African-American cohort at 1.74x vs. 1.25x threshold—**39% overage**
- **False Positive Rate (FPR)**: African-American FPR of 42.3% vs. 15.0pp threshold gap—**27.3 percentage points over limit**
- **False Negative Rate (FNR)**: All groups exceed 15.0pp threshold; Hispanic/Other populations at 58.2%/66.1%—**43.2pp and 51.1pp overages respectively**
- **4/5ths Rule**: African-American approval disparity (DIR 1.74x) fails equivalency requirement

**AFFECTED GROUPS AND HARM**

- **Primary harm**: 3,175 African-American defendants face 1.74x higher false positive rates (42.3%), resulting in systematic over-flagging for high-risk classification. This inflates incarceration/monitoring recommendations without predictive justification.
- **Secondary harm**: 2,612 defendants across Caucasian, Hispanic, and Other groups experience elevated false negatives (49.6%-66.1%), creating public safety gaps where moderate-risk individuals are underclassified.
- **Real-world consequence**: Biased risk scoring feeds sentencing, parole, and bail decisions, perpetuating systemic incarceration disparities.

**REMEDIATION OPTIONS**

1. **Immediate Suspension (0-30 days)**: Halt deployment; conduct bias audit and rebalancing. Implement demographic parity constraints. Timeline: 30-60 days to revalidation.

2. **Constrained Redeployment (30-90 days)**: Retain model with mandatory human review for African-American and Hispanic flagged cases; implement override protocols. Parallel development of fairness-aware alternative. Timeline: 90-180 days to replacement.

3. **Full Replacement (60-180 days)**: Commission independent model development using intersectional fairness metrics (equalized odds, calibrated fairness). Implement threshold auditing across all demographic strata before deployment. Timeline: 180-270 days.

**Recommendation**: Option 1 → Option 3. Current harm severity warrants suspension pending redesign.