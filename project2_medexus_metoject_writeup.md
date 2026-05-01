# Metoject (Methotrexate 50mg/mL SC Autoinjector) RA/Plaque Psoriasis — SPC Analytics
**Employer:** Medexus Pharmaceuticals Canada | **Role:** Healthcare IT / Data Analytics
**Product:** Metoject (Methotrexate 50mg/mL subcutaneous autoinjector) — disease-modifying antirheumatic drug (DMARD) for rheumatoid arthritis and plaque psoriasis

## Business Context
Metoject delivers methotrexate via a prefilled subcutaneous autoinjector, improving bioavailability over oral formulations and enhancing patient adherence. Medexus promotes Metoject in Canada for RA and plaque psoriasis patients. Tracking active patient volumes and ACR20 (American College of Rheumatology 20% improvement) response rates enables the commercial team to assess therapy uptake and treatment effectiveness.

## Analytic Approach
Applied SPC using an XmR chart for active patient counts and a p-chart for RA ACR20 response rates across 24 monthly periods.

**XmR Chart — Active Patients:**
- Centre line (mean): 184.2 patients/month
- Control limits via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- OOC signals at months 4, 13, and 21 (scale=22; OOC values: 264.2, 124.2, 264.8)

**p-Chart — RA ACR20 Response Rate:**
- Baseline proportion: p̄ = 0.724 (72.4%), n = 200 evaluable patients/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- OOC events at months 5, 14, and 22

## Key Findings
- Larger patient cohort (n=200/month) produces tighter p-chart control limits, enabling detection of smaller true shifts in ACR20 response rates
- OOC surges in patient volume may reflect successful HCP targeting campaigns or seasonal rheumatology referral patterns
- Drops below LCL in patient volume (month 13: 124.2) signal potential access barriers, payer coverage changes, or competitive entrant activity
- The SPC dashboard provides Medexus account managers with an objective, data-driven framework for territory performance reviews

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology, seed 265
