# Gleolan (5-ALA HCl) Glioma Fluorescence-Guided Resection — SPC Analytics
**Employer:** Medexus Pharmaceuticals Canada | **Role:** Healthcare IT / Data Analytics
**Product:** Gleolan (5-Aminolevulinic Acid HCl 1.5g oral solution) — fluorescence agent for intraoperative visualization of malignant glioma tissue during surgery

## Business Context
Gleolan enables surgeons to visualize glioma tissue under blue-violet light, maximizing gross total resection (GTR) rates and improving patient outcomes. Medexus distributes Gleolan in Canada for adult patients with suspected WHO Grade III–IV glioma. Monitoring active surgical oncology patient volumes and GTR response rates is essential for assessing market penetration and clinical effectiveness.

## Analytic Approach
Applied Statistical Process Control (SPC) using an XmR chart for active patient counts and a p-chart for glioma GTR (gross total resection) response rates across 24 monthly periods.

**XmR Chart — Active Patients:**
- Centre line (mean): 84.2 patients/month
- Control limits calculated via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- Three out-of-control (OOC) signals identified at months 4, 13, and 21

**p-Chart — Glioma GTR Rate:**
- Baseline proportion: p̄ = 0.724 (72.4% GTR rate), n = 100 evaluable cases/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- Three OOC events at months 5, 14, and 22

## Key Findings
- Active patient volume is stable within control limits for the majority of the monitoring period, with OOC signals warranting investigation for assignable causes (e.g., surgical scheduling backlogs, referral pattern changes, formulary access)
- GTR response rate OOC events suggest intermittent shifts in surgical team performance or patient selection criteria
- The SPC framework enables Medexus field teams to distinguish common-cause variation from special-cause events requiring intervention

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology (Wheeler & Chambers), seed 264
