# COMPLIANCE REPORT: COMPAS v1.0 RECIDIVISM MODEL

## REGULATORY BREACHES

**Critical Violations:**
- **Disparate Impact Ratio (DIR)**: African-American group at 1.74x baseline; threshold 1.25x. **Breach: +0.49x (39% over limit)**
- **False Positive Rate (FPR)**: African-American FPR 42.3% vs. Caucasian 22.0%; gap 20.3 percentage points. **Breach: +5.3pp (35% over 15pp threshold)**
- **False Negative Rate (FNR)**: Caucasian FNR 49.6%, Hispanic 58.2%, Other 66.1% exceed 15pp threshold. **Multiple breaches ranging 34.6pp–51.1pp over limit**

**Secondary Violation:**
- **4/5ths Rule**: African-American approval ratio 0.65 vs. Caucasian baseline. **Breach: -0.15 (19% below 0.8 threshold)**

---

## AFFECTED GROUPS & HARM

**Primary harm: African-Americans (n=3,175)**
- 1.74x higher false positive rate results in 2,087+ additional individuals incorrectly flagged as high-risk
- Disproportionate incarceration recommendations, bail denial, and parole denials
- Perpetuates systemic criminal justice inequities

**Secondary harm: Hispanics (n=509), Other (n=343), Caucasians (n=2,103)**
- High false negative rates (49.6%–66.1%) increase undetected recidivism
- 1,445+ individuals across groups incorrectly classified as low-risk
- Public safety risks and inconsistent sentencing

---

## REMEDIATION OPTIONS

**Option 1: Immediate Suspension (0–30 days)**
- Halt model deployment; audit training data for historical bias
- Engage stakeholder review (courts, civil rights organizations)
- Timeline: 2–4 weeks

**Option 2: Fairness Recalibration (30–120 days)**
- Retrain with bias mitigation (threshold optimization, stratified sampling)
- Conduct prospective validation across racial groups
- Implement fairness constraints (DIR ≤1.15x, FPR gap ≤8pp)
- Timeline: 8–12 weeks

**Option 3: Hybrid Human-AI Workflow (ongoing, 60+ days)**
- Retain model as decision-support only; require human override documentation
- Implement equal-error-rate thresholds per demographic group
- Quarterly bias audits; stakeholder advisory board
- Timeline: 6+ weeks setup; continuous monitoring

**Recommendation**: Option 2 (recalibration) followed by Option 3 (hybrid workflow) balances risk mitigation with continued deployment.