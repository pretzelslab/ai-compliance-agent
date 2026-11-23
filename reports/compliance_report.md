# COMPLIANCE REPORT: COMPAS v1.0 RECIDIVISM MODEL

## REGULATORY BREACHES

**Critical Violations:**
- **Disparate Impact Ratio (DIR)**: African-American group at 1.74x exceeds 1.25x threshold by **39.2%**
- **False Positive Rate (FPR)**: African-American group at 42.3% exceeds 15.0pp threshold by **27.3 percentage points**
- **EU AI Act violations**: High-risk classification system fails proportionality requirements for protected group

**Secondary Violations:**
- False Negative Rates across all groups exceed 15.0pp threshold (Caucasian: +34.6pp; Hispanic: +43.2pp; Other: +51.1pp)

## AFFECTED GROUPS & HARM

**Primary Impact (African-American, n=3,175):**
- 1.74x higher recidivism flagging creates systemic bail denial and sentencing enhancement
- 42.3% FPR means ~1,342 individuals falsely labeled high-risk, increasing incarceration likelihood
- Compounding disadvantage: harsher monitoring, reduced parole eligibility

**Secondary Impact (All minorities, n=3,027):**
- Elevated FNRs (28.5%-66.1%) create disparate protection gaps
- Hispanic/Other groups: 50-66% of actual recidivists unreported, undermining victim safety equity

## REMEDIATION OPTIONS

**Option 1: Immediate Suspension (0-30 days)**
- Halt deployment pending bias audit
- Redeploy human risk assessment protocols
- Timeline: 2-week validation, 2-week stakeholder notification

**Option 2: Algorithmic Retraining (60-90 days)**
- Retrain with stratified sampling (DIR target: ≤1.15x)
- Implement fairness constraints (FPR cap: ≤20pp differential)
- Validation on holdout test set
- Cost: $50-80K; Risk: Insufficient historical data quality

**Option 3: Hybrid Human-AI System (45-120 days)**
- Deploy as advisory only (removes deterministic weight)
- Require human review for all high-risk classifications
- Real-time monitoring dashboard tracking DIR, FPR by demographic
- Path to re-certification with governance oversight

**Recommendation:** Option 3 provides operational continuity while eliminating autonomous harm. Options 1 and 2 require parallel risk assessment infrastructure.