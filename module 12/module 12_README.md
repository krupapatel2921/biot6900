# BIOT 6900 – Module 12: Computational Analysis of Clinical Trial Data

**Name:** Krupa Patel
**Course:** BIOT 6900 – AI-Powered Biotech Workflows (Fall 2026)
**Disease:** Parkinson's disease
**Signature:** 15-gene Parkinson's target signature from Modules 2–3 (`targets_parkinsons_w3.csv`): MAP4K4, PBXIP1, SNCA, LMNA, KTN1, NDUFAF2, PAM, WDR1, FYN, BAG3, SH3GL2, CHL1, STK39, PPP6R2, MAPT. Each gene's Module 3 `final` score is used as its weight on per-patient expression z-scores.

## Files
| File | Description |
|---|---|
| `BIOT6900_Module12_Graded_ClinicalTrials_Parkinsons.ipynb` | Completed graded notebook (Notebook 3), run top to bottom with Restart & Run All |
| `Module12_Trial_Design_Parkinsons.pdf` | Trial design document (4 pages) |
| `data/cohort.csv` | **SYNTHETIC** Parkinson's cohort (500 simulated patients), generated in Part A |
| `ctgov_cache.csv` | ClinicalTrials.gov API v2 pull for "Parkinson Disease" (600 records) |

## Data note
No public Parkinson's cohort with both per-patient expression and time-to-event outcomes is freely downloadable (PPMI requires a data-use agreement). Parts A–D therefore use a clearly labelled **synthetic** cohort: 500 patients, outcome = time to sustained Hoehn & Yahr stage 3, randomized 1:1 to a hypothetical disease-modifying therapy or placebo. The simulation's settings are PROG_HR_PER_SD = 1.6, TREAT_HR = 0.80 and INTER_HR = 1.00, listed in Part A and in the document's limitations. The gene weights (Modules 2–3) and the ClinicalTrials.gov landscape (Part E, pulled December 10, 2026) are real data.

## Summary of results
- **Signature:** prognostic in the synthetic cohort (log-rank χ² = 20.60, p = 3.4 × 10⁻⁵; HR 1.73 per SD). No evidence of a treatment × signature interaction (HR 1.03, 95% CI 0.70–1.52, p = 0.87).
- **Design:** stratified randomization on the signature (top 33% vs bottom 67%).
- **Power:** a target HR of 0.75 needs about 380 events, which is about 1,993 patients at a 22.4% event rate and 15% dropout.
- **Feasibility:** not feasible as designed. At 40 sites and 0.5 patients/site/month, enrollment takes a median of 99.8 months (95th percentile 114.1 months). About 180 sites would be needed to enroll within 24 months.

## Anything that did not run
- **Part E (registry filtering):** the "Parkinson Disease" search also returns off-target records where "PD" matches PD-L1 (e.g. NCT06345729, a KRAS G12C lung cancer trial), as well as non-treatment imaging studies (e.g. NCT03457493). I identified these by checking individual NCT IDs and wrote code to keep only records listing Parkinson's as a condition and to restrict competitors to interventional Phase 2/3 trials. The filtered re-run was not completed before submission, so the Part E landscape figures (phase, status, enrollment, sponsors, stop reasons, 16 active Phase 2/3 records) are **unfiltered** and overstate the Parkinson's-specific competition.
- Everything else ran top to bottom without errors.
