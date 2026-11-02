**MEMORANDUM**

**TO:** Chief Risk Officer  
**FROM:** AI Compliance Analysis  
**DATE:** [Current Date]  
**RE:** DEPLOYMENT BLOCK — COMPAS v1.0 Criminal Justice Model  
**CLASSIFICATION:** DOUBLE-CRITICAL

---

**DEPLOYMENT PROHIBITION**

COMPAS v1.0 is **prohibited from deployment** effective immediately. The model violates:

- **EU AI Act, Article 6** (prohibited high-risk disparate impact): African-American disparity index of 1.74x exceeds 1.25x threshold by 39%
- **NIST AI RMF standards**: False positive rate gap of 20.3 percentage points (42.3% vs. 22.0%) exceeds 15.0pp threshold by 35%
- **4/5ths Rule compliance**: Hispanic approval ratio of 0.84x falls below 0.8 minimum

**MOST SEVERELY AFFECTED GROUP & CONSEQUENCE**

African-American defendants (n=3,175, 52% of dataset) face **critical fairness violations**:
- 42.3% false positive rate (1.9x higher than Caucasian cohort) → systematic over-flagging for high-risk classification
- **Real-world consequence**: Increased denial of bail, parole, and sentence enhancements for low-risk individuals, perpetuating systemic criminal justice inequities

**REQUIRED REMEDIATION BEFORE REDEPLOYMENT**

1. Conduct bias mitigation analysis; retrain with fairness constraints (DIR ≤ 1.10x, FPR gap ≤ 10pp)
2. Perform external validation on independent recidivism dataset (n≥5,000)
3. Implement continuous monitoring thresholds and audit triggers
4. Obtain legal review confirming compliance with applicable state sentencing statutes

---

**Recommendation:** Suspend all deployment decisions pending remediation completion.