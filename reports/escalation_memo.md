**MEMORANDUM**

**TO:** Chief Risk Officer
**FROM:** Compliance Analytics
**DATE:** [Current Date]
**RE:** DEPLOYMENT BLOCK — COMPAS v1.0 | Criminal Justice Application

---

**RECOMMENDATION: DO NOT DEPLOY**

COMPAS v1.0 fails critical compliance requirements across multiple regulatory frameworks.

**SPECIFIC BREACHES:**
- **EU AI ACT violation:** African-American cohort demonstrates 1.74x disparate impact ratio (threshold: ≤1.25x)
- **NIST FPR threshold breach:** African-American false positive rate of 42.3% exceeds acceptable gap by 27.3 percentage points (threshold: ≤15.0pp)
- **US 4/5ths Rule violation:** Hispanic approval ratio of 0.84x approaches regulatory failure

**MOST SEVERELY AFFECTED GROUP & CONSEQUENCE:**
African-American defendants (n=3,175) face disproportionate false positive classifications at 42.3%, resulting in inflated recidivism risk assessments. Real-world consequence: systematic over-detention and sentencing disparities affecting over 3,100 individuals in initial deployment cohort alone.

**REQUIRED REMEDIATION BEFORE REDEPLOYMENT:**
1. Conduct root-cause analysis on training data composition and feature engineering
2. Implement stratified rebalancing or fairness-constraint optimization
3. Achieve DIR ≤1.25x and FPR gap ≤15.0pp across all demographic groups
4. Commission independent third-party validation
5. Establish continuous monitoring with quarterly disparity audits

**Status:** BLOCKED pending corrective action.