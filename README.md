# PHYSIS

**Pediatric Height Yielded through Skeletal Interpretation System**

Pediatric endocrine clinical decision support — bone age scoring, adult height prediction, growth charting, and additional calculators for inpatient and outpatient practice. PHYSIS is a **standalone application built from scratch** for pediatric endocrinology workflows. 

**Inspiration**

PHYSIS draws on published methods and clinical references with its main focus of making important clinical tools available and easily accessible. While entirely developed by myself, PHYSIS takes inspiration from [Bone Age](https://play.google.com/store/apps/details?id=uk.co.eatyourpeas.tannerwhitehouse) and [endocrinologist](https://github.com/eatyourpeas/endocrinologist), both developed by [eatyourpeas](https://github.com/eatyourpeas). Inspiration for additional clinical tools from [Child Metrics](https://www.ceddcozum.com/), developed and maintained by the Turkish Society for Pediatric Endocrinology and Diabetes (TSPED).

**Disclaimer**

Please be sure to read the [Disclaimer](https://physiscalcs.dev/disclaimer) and [Terms of Use](ToU.md) before using PHYSIS.

**P.H.Y.S.I.S. Production:** [https://physiscalcs.dev](https://physiscalcs.dev)

**Current release:** **v0.8.10** (22 Oct 2026) — Changelog sync from completed GitHub issues; pending-updates UI and related shipped work (see [`CHANGELOG.md`](CHANGELOG.md)).

## Primary workflow: growth & height prediction

The main workflow (`/growth`) guides TW3-RUS bone age scoring through adult height prediction and CDC growth chart visualization.


| Step                 | Feature                                                                                                                                                                                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **TW3 bone age**     | Hand-navigator scoring for all 13 RUS landmarks with per-stage drawings and criteria text (individual atlas PNGs + markdown descriptions), discrete stage slider, and SMS → bone age lookup (sex-specific Tables A1/A3, A5/A6) |
| **Parental stature** | Father/mother heights (cm, in, or ft+in) or direct MPH entry; distinguishes **MPH** (Tanner, TW3) from **MPS** (parental average, adjusted RWT & Khamis-Roche)                                                                 |
| **APH methods**      | Bone-age mode: **TW3**, **adjusted RWT**, **original RWT**. No-bone-age mode: **Khamis-Roche** only. Missing-input checklists on result cards before calculation.                                                              |
| **CDC growth chart** | Plots stature and weight vs chronological age and bone-age–shifted age; overlays MPH/MPS and selected predicted adult height                                                                                                   |
| **Show work / QC**   | Audit trail of inputs, coefficient lookup, landmark scoring, and discrepancy flags (`ShowWorkSection`)                                                                                                                         |
| **Clinical copy**    | Configurable charting summary with method references and TW3 atlas citations                                                                                                                                                   |




## Other calculators -- C.A.L.C.S.

**C**omprehensive **A**ction-**L**everaging **C**alculator **S**uite

On [`/calculators`](https://physiscalcs.dev/calculators), the **quik-nav** box jumps to a tool by acronym or keyword (website and offline APK). A unique keyword opens that calculator. A partial keyword that already matches fewer than three tools lists them. A shared keyword lists matches until you add a tie-breaker (for example `ISS diluted`).

### Adrenals/ Sex Steroids (`/calculators/adrenal`)

| Tool | Route | quik-nav |
| --- | --- | --- |
| BSA (Haycock or Costeff weight-only) & steroid potency wean/converter | `/bsa-steroid` | BSA, wean, hydrocortisone |
| 17OHP Intrepretation in Prematurity (Olgemöller 2003 and Pode-Shakked 2018) | `/cah-screening` | 17OHP, prematurity, NBS |
| CAH surveillance interpretation — hydrocortisone and fludrocortisone (Florinef) adjustments | `/cah-interpretation` | CAH, florinef, HCT, fludrocortisone, 21OHD |
| XY DSD Steroid Panel — post-hCG T/DHT, T/Δ4A, ASI; Esoterix T/DHT/Δ4A conversion | `/xy-dsd-steroid-panel` | DSD, hCG, DHT |

### Bone Health (`/calculators/bone-health`)

| Tool | Route | quik-nav |
| --- | --- | --- |
| Renal electrolyte indices (TRP, CCR, spot UCa/UCr, TTKG) | `/renal-electrolytes` | TRP, CaCr, TTKG |
| Calcium dosing (enteral / parenteral) | `/calcium-dosing` | Ca, CaCO3, calcium, elemental |
| Figueras-Aloy MBDP risk-score | `/figueras-aloy-mbdp` | MBDP, Figueras |
| DXA BMD Interpretation | `/dxa-bmd-interpretation` | DXA, BMD, DEXA |
| Bone turnover (P1NP and β-CTX) | `/bone-turnover-labs` | CTX, turnover, P1NP |

Legacy routes `/trp` and `/ccr` redirect to `/renal-electrolytes`.

### Diabetes (`/calculators/diabetes`)

| Tool | Route | quik-nav |
| --- | --- | --- |
| A1c ↔ GMI ↔ fructosamine ↔ eAG (Cohen et al. preferred; Young et al. alternate) | `/a1c-converter` | GMI, A1c, fructosamine, eAG, HbA1c |
| Insulin MDI → sliding scale (ISS) | `/insulin-mdi-iss` | ISS, MDI |
| Diluted ISS generation | `/insulin-diluted-iss` | ISS, diluted, dilute |
| MDI Calculator + TDD Estimator — raw bolus with ISF and ICR composites, or TDD / % basal / ISF / ICR | `/tdd-mdi` | TDD, bolus, ISF, ICR |
| Insulin Resistant Indices — HOMA-IR, QUICKI, SPISE, Matsuda (optional OGTT) | `/insulin-resistant-indices` | HOMA-IR, QUICKI, Matsuda, SPISE |
| MODY Clinical Calculator — at diagnosis (age &lt; 20) or Exeter post-6-month PPV (≤35 y) | `/mody-clinical-calculator` | MODY, Exeter |
| Glycemia Risk Index (GRI) Calculator — AGP % → TIR, GRI, hypo/hyper components, zones A–E | `/glycemia-risk-index` | GRI, TIR, AGP |
| New Onset T1DM TDD Wizard — point index, TDD, Lantus, ISF, ICR, rounding & pins | `/new-onset-t1dm-tdd` | T1DM, new onset, Lantus |

### Electrolytes/Fluids (`/calculators/electrolytes`)

| Tool | Route | quik-nav |
| --- | --- | --- |
| Sodium balance & replacement (FWD, hypo/hypernatremia infusion guidance) | `/sodium-balance` | FWD, Na, hyponatremia |
| Hyperglycemia sodium correction | `/hyperglycemia-sodium-correction` | BG, Na, corrected Na |
| Calcium correction for albumin | `/calcium-albumin` | Ca, Alb, calcium, albumin |
| Maintenance IVF (Holliday–Segar) | `/maintenance-ivf` | mIVF, Holliday, 4-2-1 |
| Glucose infusion rate — IV and enteral | `/gir` | GIR, HI, dextrose |

### Gonad Auxology (`/calculators/gonad-auxology`)

| Tool | Route | quik-nav |
| --- | --- | --- |
| Stretched penile length (newborn) — Halil et al. and Feldman/Aaronson nomograms | `/spl-newborn` | SPL, newborn, Halil |
| Stretched penile length (child) — Bulgarian, Schonfeld, and Feldman references | `/spl-child` | SPL, child, Schonfeld |
| Clitoral length/width (neonate) — Alaei et al. nomogram | `/clitoral-dimension` | clitoris, CL |
| Uterine / ovarian SDS — Gilligan 2019 pelvic US mean±SD | `/uterine-ovary-sds` | uterus, ovary, pelvic |
| Physical Exam Staging Guide — Tanner/SMR, EGS, Prader, Quigley, Sinnecker, modified Ferriman–Gallwey | `/physical-exam-staging-guide` | SMR, Prader, Tanner, EGS, mFG |

Legacy route `/calculators/normograms` redirects to `/calculators/gonad-auxology`.

### Outpatient Auxology (`/calculators/outpatient-auxology`)

| Tool | Route | quik-nav |
| --- | --- | --- |
| Pediatric hypertensive BP percentiles (AAP 2017) | `/pediatric-bp` | BP, HTN, AAP |
| Pediatric Extended BMI — CDC 95th %ile + Classes I–III and 4–5 | `/pediatric-extended-bmi` | BMI, obesity |
| Growth Velocity SDS — infant WHO–Tanner (≤5.9 y) or pediatric HV both ancestries (>5.9 y) | `/gv-sds` | GV, HV |
| Anthropometric ratio tools — SHOX/XO sit–stand and arm-span screening; sitting height SDS; ACH SH/LL SDS | `/anthropometric-ratio-tools` | SHOX, height, sit, wingspan, arm span |
| Diagnosis-Specific Growth — Shyr GAMLSS height SDS/%ile (2–20 y) plus PHP1A height/weight (Polish 2026, 3–18 y; optional CDC overlay) | `/diagnosis-specific-growth` | growth chart, PHP1A |
| Quick BW-for-GA tool — SGA/AGA/LGA (Chou 2026) plus ELBW, VLBW, LBW, graded macrosomia (Blencowe 2025) | `/quick-bw-for-ga` | SGA, AGA, LGA, ELBW, macrosomia |

### Outpatient Endocrinology (`/calculators/outpatient-endocrinology`)

| Tool | Route | quik-nav |
| --- | --- | --- |
| Long-Acting GH IGF Correction — Table 2 SDS timing factors (Ngenla / Skytrofa / Sogroya) | `/lagh-igf-correction` | LAGH, GH, Skytrofa, Ngenla |
| IGF-1 / IGFBP-3 Z-score — multi-assay SDS + optional Tanner/SMR | `/igf1-zscore-roche` | IGF-1, IGFBP-3, Roche |
| GH dosing — Initiate & Titrate (daily/weekly; doses/week schedule; obese Costeff/Mosteller BSA; indication start ranges; calculated vs pen dose; selectable pen strengths with exact/rounded 28-day supply) | `/gh-dosing` | GH, GH dose, somatropin |
| Levothyroxine dosing — age-based mcg/kg; optional BSA (100 mcg/m²) after 1 y | `/levothyroxine-dosing` | LT4, levothyroxine, Synthroid |
| NHLBI/PES/ADA Lipid Guideline — NHLBI/AHA bands, risk stratification, CHILD-1/CHILD-2, statin pathways | `/lipid-guideline` | lipid, LDL, statin, TG |

### Lab References (`/calculators/lab-assays`)

| Tool | Route | quik-nav |
| --- | --- | --- |
| EMR Lab import + Plotting — paste Epic or Cerner exports; age/sex/SMR/draw-time Esoterix USA ranges with flags | `/lab-interpretation` | Epic, Cerner, EMR |
| Esoterix Reference Range + Unit Conversion | `/esoterix-labs` | Esoterix, Reference, Labcorp |

### PEARLS (`/calculators/pearls`) — planned; hub hidden in CALCS UI

| Tool | Route |
| --- | --- |
| Hormone and Receptor review | Coming soon |
| Genes and Genetics | Coming soon (`data/calc/genes-genetics.csv`) |

Collection meaning: Peds Endo Applied Review & Learning Strategies. Catalog entries remain in code for a future hub; not listed on `/calculators` until promoted. Pending work is tracked on [GitHub issues](https://github.com/doctor-dom/physis-calcs/issues).
