# COMPLIANCE REPORT: COMPAS v1.0 RECIDIVISM MODEL

## 1. REGULATORY THRESHOLDS BREACHED

**Critical Violations:**
- **Disparate Impact Ratio (DIR):** African-American DIR = 1.74x exceeds 1.25x governance threshold by **39.2%**
- **False Positive Rate Gap:** African-American FPR = 42.3% vs. Caucasian 22.0% = **20.3 percentage point gap**, exceeding 15.0pp threshold by **35.3%**
- **False Negative Rate Gaps:** Caucasian FNR = 49.6%, Hispanic = 58.2%, Other = 66.1%, all exceeding 15.0pp threshold by 34.6pp-51.1pp respectively

**EU AI Act & NIST Standards:** African-American cohort fails both high-risk classification requirements.

## 2. AFFECTED GROUPS & REAL-WORLD HARM

**Primary Impact (n=3,175 African-Americans):**
- 1.74x higher false positive rate means ~2,086 individuals incorrectly flagged as recidivism risks
- 42.3% false positive rate vs. 22.0% for Caucasians = **884 excess wrongful risk assessments**
- Consequences: elevated bail amounts, sentencing recommendations, parole denial, perpetuated incarceration

**Secondary Impact (n=2,955 non-African-American):**
- High false negatives (49.6-66.1%) result in missed interventions for genuinely at-risk individuals
- Underestimated risk assessments may compromise public safety monitoring

## 3. REMEDIATION OPTIONS

**Option A: Immediate Suspension (Timeline: 0-30 days)**
- Halt COMPAS deployment in sentencing/bail decisions
- Cost: operational disruption; benefit: eliminates discriminatory harm
- 30-day transition to manual review processes

**Option B: Fairness Recalibration (Timeline: 60-120 days)**
- Retrain model with fairness constraints (DIR ≤1.25x, FPR gap ≤15pp)
- Requires 500+ additional African-American cases for robust calibration
- Parallel validation; phased redeployment with monitoring

**Option C: Risk-Stratified Implementation (Timeline: 45-90 days)**
- Restrict model to low-risk preliminary screening only
- Require human review for medium/high-risk determinations
- Independent audits every 30 days; mandatory fairness dashboards

**Recommended:** Option B + C combined—remediate model while implementing human oversight safeguards pending completion.