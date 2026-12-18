# Supplementary Appendix

**Objective response obscures the prognostic difference between complete and partial response in ovarian cancer: a TCGA-OV landmark analysis**

**Authors:** Qingqing Mo^1,2^, Pingbo Chen^1,2^, Cheng Xu^1,2^, Ya Wang^1,2^, Ting Hu^1,2^, Qian Sun^1,2^, Tao Zhu^1,2^

^1^ Department of Obstetrics and Gynecology, National Clinical Research Center for Obstetrics and Gynecology, Tongji Hospital, Tongji Medical College, Huazhong University of Science and Technology, Wuhan, China

^2^ Key Laboratory of Cancer Invasion and Metastasis (Ministry of Education), Hubei Key Laboratory of Tumor Invasion and Metastasis, Tongji Hospital, Tongji Medical College, Huazhong University of Science and Technology, Wuhan, China

**Corresponding author:** Tao Zhu; e-mail: zhutao@tjh.tjmu.edu.cn; ORCID: 0009-0001-0779-2245.

**This appendix contains:** Supplementary Methods; Supplementary Results; Supplementary Tables S1–S7; Supplementary Figures S1–S6; Supplementary Data 1–4 (CSV files) and Supplementary Data 5 (ZIP reporting bundle); Supplementary References.

**Abbreviations:** AIC, Akaike information criterion; AUC, area under the curve; BIC, Bayesian information criterion; CI, confidence interval; CR, complete response; FDR, false discovery rate; FIGO, International Federation of Gynecology and Obstetrics; GDC, Genomic Data Commons; GEO, Gene Expression Omnibus; HGSOC, high-grade serous ovarian cancer; HKSJ, Hartung–Knapp–Sidik–Jonkman; HR, hazard ratio; IPW, inverse probability of inclusion weighting; LGG, lower-grade glioma; NCR, non-complete response; ORR, objective response rate; OS, overall survival; PD, progressive disease; PFI, progression-free interval; PR, partial response; REML, restricted maximum likelihood; RMST, restricted mean survival time; SD, stable disease; TCGA, The Cancer Genome Atlas; TCGA-CDR, TCGA Pan-Cancer Clinical Data Resource; TCGA-OV, TCGA ovarian cancer cohort; UCSC, University of California, Santa Cruz.

{{SUPPLEMENTARY_TOC}}

## Supplementary Methods

### TCGA-OV clinical data and response labels

Clinical data came from TCGA-CDR^S1^ and the TCGA-OV clinical matrix (UCSC Xena).^S2^ First-line response used the TCGA-CDR field `treatment_outcome_first_course`, whose values are "Complete Remission/Response", "Partial Remission/Response", "Stable Disease" and "Progressive Disease"; the clinical-matrix field `primary_therapy_outcome_success` was used only to audit concordance. Neither field records the assessment date or the criteria applied, and PD denotes a recorded first-course outcome of progressive disease, not a protocol-scheduled RECIST 1.1 progression event. The recorded CR proportion (319/454, 70%) reflects chart abstraction after cytoreductive surgery in a serous cohort and the remission-oriented categories of the source field; it should not be read as a RECIST 1.1 CR rate. OS and PFI came from TCGA-CDR. Covariates were age, FIGO stage (I–II, III, IV) and residual disease (none macroscopic, 1–10 mm, 11–20 mm, >20 mm); grade defined analysis populations only.

Of 630 clinical records, 595 were primary tumours and 567 were linked to Affymetrix HT_HG-U133A expression data. Of these, 454 patients had a canonical response label (CR 319, PR 64, SD 30, PD 41), and OS was available for 453. TCGA-CDR supplied labels for 70 patients without a clinical-matrix label (62 CR, 8 PR), 65 of whom were in the landmark cohort. Where both sources had a label, they disagreed in one patient (CR in TCGA-CDR, PD in the clinical matrix); the TCGA-CDR label was kept, and the patient was excluded in a sensitivity analysis.

### First-line treatment dates and landmark

Treatment records for all TCGA cases were retrieved from the Genomic Data Commons (GDC)^S3^ API (`/cases` endpoint). Each record gives treatment type, agents, and start and end days relative to diagnosis. The first-line systemic regimen was the earliest systemic treatment starting between −120 and 365 days from diagnosis, together with any agent starting within 42 days of it. Its end date was the latest end date among these agents. A regimen was classified as a platinum–taxane doublet when it contained only carboplatin or cisplatin plus paclitaxel or docetaxel. Plausible end dates lay between 60 and 365 days after diagnosis. The −120-day start and 42-day agent-join rules were operational definitions chosen to capture a first-line regimen beginning near diagnosis and its concurrently started agents; they were not validated. The 60–365-day window was prespecified to exclude implausibly short or prolonged first-line records, and dates outside it were treated as missing. A deterministic audit (Supplementary Data 3) re-derived the first-line dates of all 454 labelled patients exactly from these records and flagged record features without changing any date; drug names were not standardised and chart review was not possible. Radiotherapy starts were selected over the same window without the 42-day join rule, and when recorded extended the therapy end to the later date; intent could be palliative and was not adjudicated.

For each patient, *L*~*i*~ was the recorded first-line therapy end.^S4,S5^ OS and PFI risk sets were constructed separately from the labelled cohort: the endpoint time had to be finite, its event indicator known, and its event or censoring time strictly later than *L*~*i*~. Analysis time was (endpoint days − *L*~*i*~)/30.4375 months, with the original event indicator retained. PFI times on or before the landmark were excluded, not shifted. PFI is the TCGA-CDR endpoint, not a response-assessment date; its risk set was not assumed identical to the OS set. Supplementary Data 4 records these eligibility checks; the checks did not alter dates or selection. Sensitivity analyses used: diagnosis as time zero, in all labelled patients and in the same patients as the primary landmark cohort; fixed landmarks at 6, 9 and 12 months; the recorded treatment end plus 30 days; all recorded end dates without the plausibility restriction; and replacement of missing or implausible end dates by the median plausible end date (152 days). Diagnosis-origin analyses were treated as sensitivity analyses, not as estimates of post-treatment prognostic effects.

### Model constraints and selection

Cox models used Efron's method for ties.^S6^ Constraints were tested by likelihood-ratio tests as described in the main text (M3 and M2 versus M1, 2 df each; M_PD versus M3, 1 df). BIC used the number of events as the effective sample size.^S7^ Akaike weights, exp(−ΔAIC/2) normalised across the four codings, were reported as the relative support for each coding (post hoc).^S8^ The objective-response constraint was decomposed post hoc into its two 1-df components, PR equal to CR and SD equal to PD. In each of 1000 case-resampling bootstrap samples, we recorded the lowest-AIC model and whether the plateau and objective-response constraints were rejected at α=0.05.

### Equivalence and power

Pairwise equivalence used two one-sided tests^S9^ with a log-scale margin of 0.67–1.50 (relaxed 0.50–2.00), fixed in the analysis code before estimation; pairwise HRs and 90% CIs came from Cox models within NCR patients, and HGSOC estimates were M1 coefficient contrasts. Minimal detectable HRs for pairwise contrasts within NCR and for NCR versus CR were computed with Schoenfeld's formula^S10^ from the observed events and group proportions (two-sided α=0.05, 80% power).

### Covariates and imputation

Residual disease is a surgical outcome and may partly lie on the pathway to response. The adjusted formula was `Surv(time, event) ~ response coding + age_10y + stage_group + residual_group`, with age linear per 10 years and reference categories CR, stage I–II and no macroscopic residual disease. Response used 3 (M1), 1 (M2, M3) or 2 (M_PD) degrees of freedom; complete-case comparisons used identical patients. Missing covariates (stage for 1 patient and residual disease for 28) were multiply imputed by chained equations (30 imputations, five iterations; seed 20261015; polytomous regression for stage and residual disease, with complete age included as a predictor).^S11^ The default predictor matrix included the other covariates, four-category response and its two binary codings, death and untransformed post-landmark follow-up, not the cumulative hazard; mice could remove redundant response predictors internally. These observed outcomes and response codings were not imputed. Imputation diagnostics were not archived, so convergence could not be re-checked. These constraints were also tested in all 372 landmark-eligible patients with a multivariate Rubin's-rules Wald statistic (D1)^S12^; complete-case analyses used likelihood-ratio tests.

### Discrimination and diagnostics

In the 343 covariate-complete landmark patients, cross-validated discrimination used 20 repeats of five-fold cross-validation stratified by four-category response. Each validation patient was scored only by the model fitted without that patient's fold; all models used identical splits. Harrell's C-index^S13^ was calculated within each validation fold using comparable survival pairs, with tied risk scores contributing one half. Concordant, discordant and score-tied pair counts were summed over the five folds to obtain one C-index per repeat; each model was evaluated on the same validation patients, and concordance counts were not pooled across models. This evaluates models trained on approximately four fifths of these 343 patients. Missing predictions and validation folds without comparable pairs were treated as errors. The same aggregation was used in the HGSOC and external response-only analyses. Empirical 5th–95th percentiles of repeat-level C-indices and paired differences describe split variability in this fixed sample, not patient-sampling confidence intervals or evidence of predictive equivalence.

Two post hoc checks examined landmark-timing sensitivity: delayed-entry Cox models on the diagnosis time scale and models with *L*~*i*~ (months) as a covariate; neither eliminated time-related selection. Proportional hazards used scaled Schoenfeld residuals^S14^; RMST differences were estimated at 36 and 60 months.^S15,S16^

### Selection sensitivity analyses

*Inverse probability of inclusion weighting*.^S17^ The target was a proxy-eligible set of 435 labelled patients observed beyond the recorded plausible treatment end or, when unavailable, the median plausible end date (152 days). Inclusion was modelled by logistic regression on response category, age, stage, residual disease, label source and tissue source site. Missing age was mean-imputed; stage and residual disease had missing categories. Stabilised weights were truncated at the 1st and 99th percentiles. Of the two proxy-eligible patients with missing stage, one (site 30) was included and one (site 24) was not. Sparse stage–site patterns and extreme coefficients with large standard errors indicated instability in the inclusion model; one tissue-source-site group, all of whose patients were included, had a non-estimable coefficient. The inclusion model was fitted in the original 435-person target, not refitted to a recorded-stage target. Its 372 weighted patients therefore provide exploratory sensitivity estimates rather than a validated correction for selection; adjusted Cox analyses used 343 covariate-complete patients without further completeness-selection correction. Robust variances treated estimated weights as fixed, and constraints were tested by Wald tests. Interpretation assumes an adequate eligibility proxy, positivity and selection explained by the fitted terms; the analysis does not establish elimination of selection bias.

*Descriptive treatment-end-date scenarios.* Missing or implausible end dates were drawn 200 times from the empirical distribution of plausible end dates in the same response category, re-applying landmark eligibility in each draw. Same-response donor exchangeability was unverified. Sampling did not condition on individual survival, and the donor distribution was treated as fixed; risk-set membership varied, and actual response-assessment dates could not be reconstructed. These scenarios were summarised descriptively, and pooled intervals or tests across draws were not used for inference. They are distinct from the covariate multiple imputation in the fixed primary landmark cohort.

*Tipping analysis.* For patients without a plausible recorded end date, a fixed imputed end date was varied from 90 to 300 days (90, 120, 152, 180, 210, 240 and 300 days); recorded plausible dates were retained. Only these seven pre-specified dates were evaluated. In Figure S1B, the rise in the likelihood-ratio plateau *P* beyond 180 days coincided with two PD patients and one CR patient leaving the analysed set at 210 days (PD n 36→34).

*Outcome-level selection tipping.* Patients who died before a recorded treatment end cannot enter the landmark cohort, and their exclusion may depend on response. To explore hypothetical extreme-allocation scenarios, all 82 labelled patients outside the landmark cohort (including one without a recorded OS time) were re-inserted under two allocations. In the adverse allocation, every excluded CR patient was assigned an event at 0.01 months and every excluded NCR patient censoring at 0.01 months; the favourable allocation reversed these assignments. The unadjusted NCR-versus-CR Cox model was refitted under each hypothetical allocation and compared with the observed estimate of 3.91 (2.91–5.26). These synthetic populations are not the original landmark population, and the allocations cannot verify that response was determined before the landmark. They do not establish HR bounds or the direction of selection bias; outcomes within the observed landmark cohort were unchanged, and informative censoring within it was not addressed.

### Treatment, population and power analyses

The main analysis was repeated in six restriction subsets—platinum–taxane doublet only (n=300); standard duration, 84–210 days (n=326); start within 84 days of diagnosis (n=367); stage III–IV (n=346); grade G3–G4 (n=318; 317 G3 and 1 G4); and no first-line radiation (n=368)—and in their intersection (n=214). Duration was the first-line systemic treatment end minus start in days. Among all 372 landmark patients, grade counts were G1=3, G2=42, G3=317, G4=1, GX=8 and missing=1. Neoadjuvant chemotherapy was essentially absent (one patient).

*Figure S1 estimation details.* Panel A has nine unadjusted rows: the main cohort, IPW and seven restriction rows including the intersection. Main/IPW rows use robust intervals and Wald tests; restrictions use model-based intervals and likelihood-ratio tests. For the same main-cohort PD-versus-PR+SD estimate, the robust 95% CI in Figure S1A is 0.75–1.98, whereas the model-based interval in Table 2 and Figure 3C is 0.76–1.95. The restriction criteria are listed above; the inclusion model and its limitations are described under Selection sensitivity analyses.

*Operational HGSOC analysis (post hoc).* The TCGA-OV clinical file has no separate histology field because the project enrolled serous ovarian cancer by design. We defined an operational HGSOC population as TCGA-OV patients with grade G2–G4 and FIGO stage III–IV. The four codings were fitted, unadjusted and adjusted for age, stage and residual disease, under four settings: diagnosis as time zero in all eligible HGSOC patients; diagnosis as time zero in the HGSOC patients who formed the therapy-end landmark cohort; a fixed 6-month (183-day) landmark; and the patient-specific therapy-end landmark. For the therapy-end landmark we additionally ran 1000 bootstrap samples (recording the lowest-AIC model and rejection of the plateau, objective-response and PD-step constraints), pairwise equivalence tests, proportional-hazards tests based on scaled Schoenfeld residuals and 20 repeats of stratified five-fold cross-validation (script `19_analyze_hgsoc_sensitivity.R`).

*Power for the PD step.* Among NCR patients in the main cohort, the minimal detectable HR for PD versus PR+SD was computed with Schoenfeld's formula^S10^ (two-sided α=0.05, 80% power) and explored under separate simulation assumptions. Event and sample-size requirements for future cohorts were derived for target HRs of 1.3–2.0. The simulation fixed the 99 observed NCR labels, including 30 PD, and drew exponential event times with baseline rate log(2)/median observed NCR follow-up and a multiplier equal to the assumed PD HR. Censoring times independently resampled observed follow-up, multiplied by 1.2; this was not a reverse-KM censoring distribution. Power was the rejection frequency of the unadjusted PD-term Cox Wald test at two-sided α=0.05 over 1000 draws. No clinical covariates were simulated or adjusted. The resulting 68% power at HR 2.0 is not validation of the Schoenfeld 80% approximation at HR 1.98.

*Residual disease strata (post hoc).* At the therapy-end landmark, the NCR versus CR HR was estimated separately in patients with residual disease of 10 mm or less (a group that includes patients with no macroscopic residual) and more than 10 mm, and, in a second, overlapping partition, in patients with no macroscopic residual versus any residual, unadjusted and adjusted for age and stage. Effect modification of the binary CR/NCR contrast was tested by a 1-df likelihood-ratio test of a response × stratum interaction; no overall four-category interaction was tested. The four codings were also compared within each stratum when every response category contained at least three patients.

### Exploratory response-partition, calibration and confounding analyses

These analyses were added after the main analysis and are descriptive.

*Response-partition scan.* All non-empty subsets of the four response categories were scanned. The fourteen directed contrasts from proper subsets collapse to seven bipartitions (opposite directions are mirror images), each reported once with the CR-containing side as the reference. Death hazard ratios were estimated with Cox models at the therapy-end landmark, unadjusted and adjusted for age (per 10 years), stage and residual disease, in the same patients as the main analyses. For each adjustment, the seven bipartitions were the unit of Benjamini–Hochberg correction, and partitions were ordered by the adjusted q value. *P* values were two-sided Wald tests; likelihood-ratio *P* values gave the same ordering.

*Calibration.* Calibration of the adjusted CR-versus-NCR model was assessed in the development set at 36 and 60 months. Predicted risks were calculated from the fitted coefficients and the Breslow baseline cumulative hazard; observed risks were Kaplan–Meier estimates. Calibration-in-the-large was the intercept of a quasi-binomial model for death by the horizon with the predicted logit as an offset and inverse-probability-of-censoring weights. The calibration slope was the coefficient of the predicted logit in the same weighted model, corrected for optimism by 1,000 case-resampling bootstrap samples; the same bootstrap samples provided percentile limits for the uncorrected slope. The observed-to-expected ratio compared the Kaplan–Meier risk with the mean predicted risk, and predicted risks were cross-checked against `riskRegression::predictRisk`. Calibration was examined by decile of predicted risk and by response category; the category-specific points are descriptive because each category contributes only one point. Calibration-in-the-large, observed-to-expected ratios and grouped points are apparent development-set checks; only the reported slope was optimism-corrected. Subgroup deviations are imprecise, and these checks do not establish external calibration.

*E-values.* E-values were calculated for the adjusted and unadjusted NCR-versus-CR hazard ratios.^S18^ Because death was common, the primary E-values converted the hazard ratio to a risk ratio for a common outcome with the approximation of VanderWeele and Ding^S18^; values that applied the formula directly to the hazard ratio were retained only for comparison. The E-value is the minimum confounder–exposure and confounder–outcome risk-ratio association needed to explain the observed association; the CI E-value used the bound nearer the null. These analyses do not establish causality.

### External replication cohorts

Ovarian cancer datasets in curatedOvarianData (version 1.46.2)^S19^ and GEO were screened using GEOquery^S20^ for first-line response labels with OS. Duplicate samples across datasets were identified by gene-centred expression correlation (r>0.9).^S21^ PMID19318476^S22^ (n=42) was excluded: 34 arrays duplicated PMID17290060 tumours with identical response labels, six shared tumour identifiers with GSE23554 and the other two lacked response labels. Those six GSE23554 tumours had similar recorded death times or updated follow-up for survivors, but correlated below the duplicate threshold; independence of their clinical annotation from the excluded series could not be verified. GSE23554 was retained in the pre-specified primary pool, so these six tumours contribute to the primary estimate, and the pooled estimate omitting GSE23554 is reported as a sensitivity analysis (Supplementary Table S3). Three cohorts were used (Supplementary Table S1): GSE63885,^S23,S24^ four-class first-line response, Affymetrix U133 Plus 2; GSE23554,^S25^ cisplatin-based CR versus incomplete response, U133A; and GSE30161,^S26^ author "chemoresponse" field (CR or PR in all but one case), U133 Plus 2 FFPE. PMID17290060^S27^ was excluded because the retraction notice identified genomic–clinical outcome misalignment,^S28^ without verified correction of the analysed data. Neither its individual estimates nor pooled estimates including it are used as evidence; the exclusion and legacy calculations remain documented with the code. Analyses were restricted to serous histology. A fixed 6-month (183-day) landmark was applied. Per-cohort Cox estimates were pooled by REML random-effects meta-analysis with I²^S29,S30^; Hartung–Knapp–Sidik–Jonkman (HKSJ) intervals^S31^ were given for expression-score differences and, post hoc, for the pooled NCR versus CR HR, together with the normal-based REML 95% prediction interval (fitted without the HKSJ adjustment) and a re-pooling of Firth-penalised per-cohort Cox estimates using penalised-likelihood standard errors; per-cohort Firth intervals are profile penalised-likelihood intervals.^S32^ In a post hoc leave-one-out influence analysis, each cohort was omitted in turn and the remainder re-pooled; funnel-plot asymmetry tests were not done because only three cohorts were pooled. Four-class topology tests were possible only in GSE63885.

### Source-cohort settings and recruitment periods

TCGA-OV is a multi-institution resource assembled from TCGA Tissue Source Sites.^S33^ The public clinical releases used in this secondary analysis^S1,S2^ do not attach a common calendar accrual interval or a centre-specific enrolment denominator to the 630 response-labelled records, and participating-centre lists and enrolment dates were not re-abstracted from source records. We therefore report TCGA-OV as a multicentre resource without assigning it a single recruitment period. The settings below describe the source cohorts, not sites where this secondary analysis was performed.

GSE63885 surgical tumour samples were collected at the Maria Skłodowska-Curie Memorial Cancer Center and Institute of Oncology in Warsaw, Poland. The source publication describes patients treated in the mid-1990s with platinum–cyclophosphamide and in the early 2000s with taxane–platinum; exact calendar accrual dates were not reported.^S23^ GSE23554 deposited a 28-sample advanced serous cohort through the H. Lee Moffitt Cancer Center and Research Institute, Tampa, Florida, USA. The source study combined expression data from patients treated at Duke University Medical Center and Moffitt and described these 28 samples as new; exact accrual dates were not reported.^S25^ GSE30161 comprised patients identified through the University of Virginia Cancer Registry and treated at the University of Virginia, Charlottesville, Virginia, USA, between 1995 and 2004.^S26^ The fixed 6-month (183-day) landmark was imposed by the present analysis for all three external cohorts because response-assessment and treatment-end dates were unavailable.

### Exploratory cross-cancer comparison

The TCGA-CDR first-course response field was audited in all 23 tumour types with labels (5,377 patients). Two pre-specified eligibility rules applied: E1 (power), at least 10 PR, 10 SD and 10 PD, at least 30 NCR and at least 30 OS events; and E2 (treatment-defined response), at least 50% of labelled patients receiving first-line systemic therapy or radiotherapy. We also reported how often CR coincided with R0 resection. Topology models and landmarks were applied as in TCGA-OV to cancers meeting both rules and to bladder cancer restricted to treated patients; the unrestricted bladder set was also fitted for comparison. Four-state estimates for each displayed set are given in Supplementary Data 5. The CR versus NCR HR at the end of first-line therapy was meta-analysed across cancers with at least 30 NCR patients, at least 10 CR patients and at least 30 OS events in the analysed subset. A molecular comparison across cancers was pre-specified only if at least two non-ovarian cancers showed a reproducible CR threshold.

### Exploratory molecular analyses

TCGA-OV HT_HG-U133A expression (593 samples; 10,837 genes after removing the 10% least variable) was analysed with limma^S34^ for gene-level contrasts with false discovery rate (FDR) control^S35^; by ranked GSEA (fgsea)^S36^ and CAMERA^S37^ on MSigDB Hallmark,^S38^ Reactome^S39^ and GO Biological Process sets (MSigDB C5),^S40^ with GSVA^S41^ for sample-level pathway scores; and by WGCNA,^S42^ with module-overlap analyses across gene-number thresholds. Nine consistently enriched replication and cell-cycle pathways were collapsed, before any external data were examined, into four pre-specified axis scores (general proliferation, 289 genes; replication licensing, 33; DNA synthesis, 108; ATR checkpoint, 27) and a replication composite (116 genes) formed from the union of the three replication axes. Score associations with the CR threshold were adjusted hierarchically for clinical covariates, general proliferation and histological tumour-cell fraction. Effect modification was tested with 30 pre-specified interaction terms involving HRD score,^S43^ CCNE1 copy number, BRCA1 methylation, reverse-phase protein array features and somatic BRCA/HRR mutations (cBioPortal PanCancer Atlas; MC3 calls).^S44–S46^ Incremental value for predicting CR was assessed in 409 patients by 20 repeats of five-fold cross-validation stratified by response (CR versus NCR), fitting logistic-regression models and summarising discrimination by AUC. External validation used the pre-specified gene sets and algorithm; genes were standardised within each cohort, and per-cohort NCR minus CR differences were pooled by REML.

### Software

R 4.5.0 with survival 3.8.3, survRM2 1.0.4, mice 3.19.0, timeROC 0.4,^S47^ metafor 4.8.0, coxphf 1.13.4, limma 3.64.3, fgsea 1.34.2, GSVA 2.2.1, WGCNA 1.73, msigdbr 25.1.1, curatedOvarianData 1.46.2 and GEOquery 2.76.0.^S20^ Random seeds were fixed by analysis stage: 20261014 (default), 20261015 (external validation, pan-cancer topology, therapy-end landmark, HGSOC sensitivity and multiple imputation), 20261016 (selection power and manuscript outputs) and 20261101 (response sensitivity). The complete version lists (`locked_software_versions.csv`, `r_package_versions.csv` and `python_requirements.txt`, all in the environment directory) and per-analysis sessionInfo records accompany the analysis and build scripts.

### Evidence navigation and recorded external criteria

Supplementary Data 5 contains the claim-to-source index, input hashes and data dictionaries, together with the existing results listed in its description below. External-score results are identified by score, adjustment and cohort membership (Supplementary Table S6). The expression input had 593 samples, whereas 567 primary tumours matched clinical data, 454 had response labels and 453 had OS. The pan-cancer OV entry used all 466 TCGA-CDR-labelled patients, with 465 in its diagnosis-origin OS analysis; it is not the expression-linked clinical cohort.

External results were interpreted against criteria recorded on 15 October 2026 and not publicly registered: the number of negative cohort effects, the pooled estimate and interval, and compatibility with TCGA. A pooled estimate near zero or in the opposite direction would have been unsupportive, although “near zero” was not given a quantitative threshold. The recorded criteria and the provenance of the earlier analysis are archived in Supplementary Data 5.

## Supplementary Results

### Landmark cohort exclusions and label sources

All SD and PD labels, and 78–86% of CR and PR labels, also had a concordant clinical-matrix label; the remaining labels were taken from TCGA-CDR (one CR label was discordant with the clinical matrix). Excluded patients were more often SD or PD (χ² *P* = 0.002), with similar age, stage and recorded residual disease (*P* = 0.40, 0.38 and 0.54). Median recorded first-line therapy duration was 119–129 days across response groups (about 4 months). The median landmark was 5.0 months for CR, 5.1 for PR, 5.2 for SD and 5.3 for PD (Kruskal–Wallis *P* = 0.61). Median follow-up by reverse Kaplan–Meier was 73.2 months from the landmark and 78.4 months from diagnosis.

In the treatment-date audit (Supplementary Data 3), 141 of the 372 landmark patients had a systemic record starting more than 42 days after the first start, mostly after the computed first-line end; in 11 (7 CR, 2 PR, 1 SD, 1 PD) it started before that end, a possible regimen switch. Bevacizumab alone set the systemic end date in 3 patients and radiotherapy extended it in 3; 25 had duplicate records and 2 had some, but not all, regimen end dates missing. Without the expression requirement, the pan-cancer TCGA-OV analysis (all TCGA-CDR-labelled patients, no plausibility window, adjustment for age and stage only) showed the same unadjusted pattern at the therapy-end landmark (n=396; 233 deaths; plateau *P* = 0.49; M3 lowest AIC and BIC); after adjustment, the plateau *P* was 0.29, BIC favoured M3 and AIC marginally favoured M_PD. In the main landmark cohort, excluding the one patient with a discordant source label left the result unchanged (n=371; NCR HR 3.89, 2.89–5.22; plateau *P* = 0.67; M3 lowest AIC). Excluding the 65 patients whose label had no second clinical-matrix record left 307 patients (186 deaths); the NCR HR was 3.25 (2.38–4.43) unadjusted and the adjusted HR 3.45 (2.46–4.83; n=289), the plateau was not rejected (*P* = 0.93 unadjusted; 0.82 adjusted), the objective-response constraint was rejected (*P* = 5.6×10⁻⁷ unadjusted; 6.7×10⁻⁷ adjusted), and M3 retained the lowest AIC and BIC. Further restricting to the 306 patients whose two records agreed gave an NCR HR of 3.21 (2.35–4.39) unadjusted and 3.43 (2.45–4.80) adjusted (n=288), with plateau *P* = 0.93 and 0.81 and objective-response *P* = 6.9×10⁻⁷ and 7.3×10⁻⁷; M3 again retained the lowest AIC and BIC (Supplementary Table S3f; source data indexed in Supplementary Data 5).

### Additional results for the main landmark cohort

Adjusted HRs versus CR (n=343) were 3.14 (2.14–4.62) for PR, 3.73 (1.86–7.45) for SD and 4.60 (2.89–7.32) for PD. Global proportional-hazards *P* was 0.78 for M1 and 0.68 for M3. Across the seven landmark-based definitions (excluding diagnosis as time zero), M3 had the lowest BIC in all 14 unadjusted and adjusted analyses; AIC marginally favoured M_PD in four analyses (AIC[M3] − AIC[M_PD] 0.19–1.04), including the adjusted fixed 6-month landmark (0.37). After multiple imputation, the NCR HR was 3.82 (2.79–5.23) and the pooled D1 plateau *P* was 0.26.

*RMST and tail support.* At 60 months, the NCR-minus-CR RMST difference was −18.0 months (95% CI −22.1 to −13.9). The numbers at risk at 36 months were 151 CR and 24 NCR, and at 60 months 80 CR and 1 NCR. The complete OS results for all eight time-origin definitions, and these RMST summaries, are provided in Supplementary Table S5 and Supplementary Data 5.

*Components of the objective-response constraint.* Rejection of the objective-response coding was driven by PR differing from CR (1-df *P* = 1.1×10⁻¹⁰ unadjusted; 5.7×10⁻⁸ adjusted); no SD–PD difference was detected (*P* = 0.83 and 0.59).

*Relative support and power.* With the observed events, the Schoenfeld minimal detectable HRs at 80% power were 2.36 for SD versus PR, 2.00 for PD versus PR, 2.66 for PD versus SD, 1.98 for PD versus PR+SD and 1.53 for NCR versus CR.

*Equivalence within NCR.* No 90% CI for pairwise comparisons within NCR fell within 0.67–1.50 (PD versus SD 1.05, 0.56–1.95; other pairwise estimates in the main text). Under the relaxed 0.5–2.0 margin, the unadjusted PD versus PR and PD versus SD comparisons met equivalence, but SD versus PR did not, and no adjusted comparison did.

*Patient-specific landmark.* With delayed entry at the landmark on the diagnosis time scale, the NCR HR was 3.89 (2.89–5.23) and the plateau *P* was 0.74 (adjusted 0.41); with the landmark time as a covariate, the plateau *P* was 0.73 (adjusted 0.44). M3 had the lowest AIC in all four analyses (Supplementary Table S3).

*PFI (secondary).* Applying the endpoint-specific eligibility rule gave n=364; the case-level eligibility and exclusion counts are in Supplementary Data 4. From the end of therapy, unadjusted HRs versus CR were 2.54 for PR, 1.93 for SD and 2.50 for PD (NCR 2.41, 1.86–3.11). The PFI proportional-hazards test for the NCR contrast was borderline (*P* = 0.069; four-category *P* = 0.18), so these HRs should be read as time-averaged. The PFI risk set had 283 recorded events and the adjusted set had 337 patients with 263 events. Among patients with a plausible origin, PFI events on/before the landmark excluded 1 CR, 2 PR, 1 SD and 5 PD; censoring on/before it excluded 7 CR, 1 PR, 2 SD and no PD. The independently constructed PFI set happened to be a subset of the OS set, with 8 OS-eligible patients excluded from PFI. Actual response-assessment dates were unavailable, so this descriptive audit cannot verify the temporal concordance of the PD label with the recorded PFI event.

*Discrimination.* Cross-validated C-index, median (empirical 5th–95th percentiles): clinical covariates 0.615 (0.600–0.628); plus objective-response coding 0.641 (0.631–0.654); plus CR threshold 0.679 (0.673–0.688); plus M_PD 0.679 (0.673–0.691); plus four-category 0.677 (0.673–0.688). Median paired gains over the clinical-only model were 0.028 (0.021–0.035), 0.067 (0.054–0.075), 0.066 (0.056–0.075) and 0.065 (0.054–0.075), respectively. Median paired ΔC for CR-threshold minus four-category coding was 0.001 (empirical 5th–95th percentiles −0.0023 to 0.0059; 13 of 20 repeats positive). These percentiles describe repeat-to-repeat split variability in the fixed sample, not patient-sampling confidence intervals.

### Selection analyses

*Outcome-level selection tipping.* Of the 82 excluded labelled patients, 46 were CR and 36 NCR; 23 CR (50%) and 29 NCR (81%) died, and the 11 excluded PD patients had a median OS of 6.2 months. The adverse hypothetical extreme allocation gave an NCR HR of 2.23 (1.69–2.95) and the favourable allocation 5.17 (3.95–6.77), compared with the observed 3.91 (2.91–5.26). In the adverse scenario, all 46 excluded CR patients were assigned immediate deaths; neither synthetic population is the original landmark population, and neither allocation verifies response timing before the landmark.

From diagnosis in all 453 labelled patients with OS, the plateau *P* was 0.11, M3 was best in only 24% of bootstrap samples and the plateau was rejected in 44%. In IPW, inclusion was associated with response (*P* = 0.042; SD odds ratio 0.25 versus CR) and tissue source site (*P* = 0.006). Weights ranged from 0.86 to 2.24, and weighted standardised differences against the target population were all below 0.04. In 200 descriptive date scenarios, the median per-draw PD-versus-PR+SD HR was 1.37; the median cohort size was 434 and median PD count 36. M3 and M_PD had the lowest AIC in 48% and 52% of scenarios, respectively. These frequencies describe scenario variation, not probabilities that a model is correct. In the tipping analysis, M_PD was AIC-preferred when the imputed date was 180 days or earlier, and M3 when it was later.

### Treatment subsets

Across the six individual subsets, the NCR HR was 3.5–3.9 unadjusted and 3.2–3.7 adjusted, with plateau *P* 0.33–0.92 unadjusted and 0.27–0.73 adjusted. In the platinum–taxane doublet subset (n=300), the unadjusted NCR HR was 3.48, plateau *P* was 0.92 and PD versus PR+SD was 1.07 (0.61–1.89). With all restrictions combined (n=214), the unadjusted NCR HR was 3.34, the plateau *P* was 0.70 and BIC selected M3. The objective-response constraint was rejected in each of the six subsets and in the combined-restriction analysis, unadjusted and adjusted (*P* ≤ 8×10⁻⁴).

### Operational HGSOC

The HGSOC cohort flow is shown in Supplementary Table S2. At the therapy-end landmark (n=334; 206 deaths), adjusted HRs versus CR (complete cases, n=313) were 3.26 for PR, 3.52 for SD and 4.79 for PD; in the adjusted models, plateau *P* = 0.38, objective-response constraint *P* = 2.6×10⁻⁷ and PD-step *P* = 0.17, and M3 had the lowest AIC and BIC. In the unadjusted therapy-end models, AIC[M_PD] − AIC[M3] was 0.03. In 1000 bootstrap samples of this unadjusted therapy-end analysis, M3 had the lowest AIC in 42.7%, M_PD in 44.2% and M1 in 13.1%; the objective-response constraint was rejected in 100%, the plateau in 25.4% and the PD step in 32.2%. No pairwise comparison within NCR met the pre-specified equivalence margin (for example, PD versus PR HR 1.47, 90% CI 0.96–2.25). Proportional-hazards tests based on scaled Schoenfeld residuals did not detect a violation (response terms *P* ≥ 0.77; global *P* ≥ 0.71). Cross-validated C-index (n=313) was 0.598 for clinical covariates, 0.633 with objective-response coding, 0.674 with four categories, 0.675 with the CR threshold and 0.676 with M_PD.

From diagnosis in all 401 eligible HGSOC patients, PD appeared worse without adjustment (unadjusted plateau *P* = 0.015 and PD-step *P* = 0.004; adjusted *P* = 0.045 and 0.013; M_PD preferred by AIC and BIC), but in the same 334 patients who formed the landmark cohort the plateau was not rejected without adjustment (*P* = 0.36; PD-step *P* = 0.16) and M3 and M_PD were indistinguishable by AIC (AIC[M_PD] − AIC[M3] 0.05). With a fixed 6-month landmark, the PD-step *P* was 0.045 without adjustment (0.10 adjusted); AIC preferred M_PD and BIC preferred M3. The HGSOC restriction therefore reproduced both the main result and the selection pattern.

### Power for the PD step

The NCR-only Cox model `Surv(time, event) ~ pd + age_10y + stage_group + residual_group` gave the adjusted PD versus PR+SD HR of 1.52 (0.89–2.58), based on 92 covariate-complete patients and 75 deaths. This estimate comes from the NCR-only model, so it differs from the full-cohort M_PD estimate of 1.42 (0.86–2.34), a coefficient contrast in 343 patients with 207 deaths using the same covariate terms. The separate unadjusted simulation gave 68% power for an assumed HR of 2.0. Detecting an HR of 1.5 with 80% power would require about 228–299 deaths among NCR patients. Assuming PD makes up 20–30% of NCR patients, that corresponds to about 371 NCR patients with 75 PD (20%) or 283 with 85 PD (30%).

### Residual disease

The NCR HR was 3.55 (2.43–5.19) in patients with residual disease of 10 mm or less (n=246; 48 NCR) and 3.32 (1.92–5.72) with more than 10 mm (n=98; 45 NCR); interaction *P* = 0.81 (0.84 after adjustment for age and stage). Only 8 of 77 patients without macroscopic residual were NCR, so the estimate in that stratum was imprecise (1.54, 0.46–5.15; interaction *P* = 0.31). Stratum-specific four-category estimates suggested possible heterogeneity (post hoc), but no four-category interaction test was performed. With residual disease of 10 mm or less (CR 198, PR 24, SD 9, PD 15), the plateau was not rejected (unadjusted *P* = 0.68) and M3 had the lowest AIC and BIC. With more than 10 mm (CR 53, PR 24, SD 8, PD 13), the plateau was rejected (*P* = 0.028; adjusted 0.046), as were the objective-response constraint (*P* = 0.008) and the PD-step constraint (*P* = 0.013); HRs versus CR were 2.56 for PR, 4.64 for SD and 7.78 for PD, and M_PD had the lowest AIC and BIC (ΔAIC 1.0 for M1, 6.6 for M2 and 4.2 for M3). With any macroscopic residual (n=267), the plateau was not rejected (unadjusted *P* = 0.38; M3 lowest AIC). The stratum without macroscopic residual (PR 1, SD 5, PD 2) could not be tested (Supplementary Table S3).

### External pooled estimate

In leave-one-out analyses at the 6-month landmark, the pooled NCR versus CR HR of the three primary external cohorts ranged from 2.78 to 6.92. Omitting GSE63885 left two heterogeneous cohorts (I² 84%) and a 95% CI that included 1 (5.90, 0.67–51.64). In the three primary cohorts, the REML estimate was 4.25 (1.43–12.6) with a 95% prediction interval of 0.60–30.2; the HKSJ interval (0.30–59.3) included 1, whereas pooling Firth-penalised estimates gave 4.05 (1.51–10.9). GSE23554 contributed the largest and least precise estimate (Firth HR 17.3, 4.52–94.6). Full primary-cohort sensitivity estimates are in Supplementary Table S3.

### External four-class cohort

In GSE63885 (CR 47, PR 13, SD 3, PD 6 at the landmark), adding a separate PR/SD distinction did not improve on M_PD (*P* = 0.34). The plateau was rejected (*P* = 0.010) and M_PD was preferred. The PD-versus-PR+SD estimate rests on six patients, and its confidence interval overlaps the upper part of the corresponding TCGA interval.

### Exploratory cross-cancer findings

R0 resection among CR versus NCR patients was 98% versus 58% in colon adenocarcinoma, 84% versus 46% in pancreatic adenocarcinoma, 97% versus 82% in stomach adenocarcinoma and 98% versus 84% in lung adenocarcinoma (Supplementary Table S4). In LGG, the unadjusted PR versus CR HR was 0.92 in treated patients from the end of therapy, and M1 had the lowest AIC in 73.6% of bootstrap samples. From diagnosis, treated bladder cancer (n=109) gave unadjusted HRs of 4.80 for PR, 4.28 for SD and 7.84 for PD; in the unrestricted bladder set (n=354), the unadjusted HRs were 4.65, 3.56 and 6.40, with a plateau *P* of 0.073 and M_PD preferred by AIC but M3 by BIC. Because only one non-ovarian cancer partly met the pre-specified criterion, the pan-cancer molecular comparison was not undertaken. The cross-cancer CR-versus-NCR association does not establish a common four-category topology. Bladder cancer was an exploratory comparison, and differences in treatment and response-label definitions limit cross-cancer comparability.

### Exploratory molecular analyses

No robust molecular correlate of the CR threshold was identified; external validation was limited to the pre-specified scores. Exploratory findings and effect sizes, including an isolated four-category module association, are summarised below rather than displayed as genome-wide figures.

No gene reached FDR<0.05 for the CR-threshold contrast. One WGCNA module reached FDR 0.049 in the four-category model adjusted for age, stage, tissue source and diagnosis year in the full 10,837-gene network, but not with response-only or full adjustment or in the 8,000- and 5,000-gene networks. Sample-level GSVA scores for 50 Hallmark and 948 Reactome pathways showed no FDR-significant association. Ranked GSEA and CAMERA consistently showed lower E2F, G2M, replication-licensing, DNA-synthesis and ATR-activation activity in NCR tumours. NCR minus CR differences in the pre-specified scores, in SD units, were −0.16 for general proliferation without adjustment (FDR 0.15; −0.17 after clinical adjustment, FDR 0.21); −0.177 for the replication composite after clinical adjustment and −0.016 after further adjustment for general proliferation (Spearman ρ=0.970 between the two scores); and −0.094 for replication licensing after adjustment for proliferation (*P* = 0.023; FDR 0.080). The licensing difference was unchanged after additional adjustment for histological tumour-cell fraction (−0.094; *P* = 0.025; FDR 0.088). All 30 interactions had FDR≥0.74. Adding the scores to clinical predictors of CR changed the cross-validated AUC by less than 0.005 (clinical 0.695). Externally, the general proliferation estimate was compatible with the TCGA estimate (*P* = 0.36); the licensing estimate after adjustment for proliferation was −0.06 SD (95% CI −0.19 to 0.08).

## Supplementary Tables

### Table S1

**Supplementary Table S1. External cohorts (serous histology).** (a) Response-defined cohort characteristics and OS events counted from diagnosis. (b) Source-sample-to-landmark counts at the 183-day landmark. (c) Original response fields, mappings and death definitions. (d) Per-cohort inputs to the pooled NCR-versus-CR estimate: patients and deaths after the 183-day landmark, the natural-log hazard ratio and its standard error from the cohort-specific Cox model, and the corresponding hazard ratio (95% CI). The pooled estimate is computed from the log HR and SE columns; no estimate is recomputed for this table, and n and deaths agree with (b). The CR-versus-NCR contrast is CR versus PR+SD+PD (GSE63885), CR versus incomplete response (GSE23554), and CR versus PR+PD (GSE30161, whose NCR group comprised 18 PR and 1 PD before the landmark); the pooled HR combines these cohort-specific definitions, and separate PR, SD and PD categories were unavailable for GSE23554. GSE23554 remains in the locked primary pool, but six tumours share identifiers with excluded PMID19318476; independence of their clinical annotation could not be verified. The existing pool omitting GSE23554 is shown in Table S3. Median recorded OS time is the median time from diagnosis to recorded death or last follow-up, not a Kaplan–Meier median survival. Deaths in (b) are counted after the landmark. Optimal debulking is n/N among patients with a recorded debulking status, and a dash (–) marks a category that was not recorded. DOD, death of disease; AWD, alive with disease; NED, no evidence of disease.

**(a)**

| Cohort | Platform | Retracted source | n | CR | NCR | PR | SD | PD | OS events | Optimal debulking | Median recorded OS time, months |
|---|---|---|---|---|---|---|---|---|---|---|---|
| GSE63885 | U133 Plus 2 (RMA) | No | 70 | 47 | 23 | 13 | 3 | 7 | 62 | 14/70 | 36.1 |
| GSE23554 | U133A (MAS5, log2) | No | 28 | 18 | 10 | – | – | – | 14 | 13/27 | 38.8 |
| GSE30161 | U133 Plus 2 FFPE (curated) | No | 45 | 26 | 19 | 18 | 0 | 1 | 31 | 18/44 | 33.9 |

**(b)**

| Cohort | Source samples | Serous | Serous with response | Landmark | Deaths after landmark |
|---|---|---|---|---|---|
| GSE63885 | 101 | 73 | 70 | 69 | 61 |
| GSE23554 | 28 | 28 | 28 | 25 | 13 |
| GSE30161 | 58 | 47 | 45 | 44 | 30 |

**(c)**

| Cohort | Original response field | Original response values and mapping | Death definition |
|---|---|---|---|
| GSE63885 | GEO: clinical status post 1st line | CR, PR, SD, *P* (mapped to PD) | DOD = event; AWD/NED censored |
| GSE23554 | GEO: cisplatin response | CR; IR (incomplete response, mapped to NCR) | vital status = Dead; otherwise censored |
| GSE30161 | curatedOvarianData author metadata: chemoresponse | CR, PR, PD; no SD in the analysed serous cases | vital_status = deceased; otherwise censored |

**(d)**

| Cohort | n | Deaths | log HR | SE | NCR vs CR (95% CI) |
|---|---|---|---|---|---|
| GSE63885 | 69 | 61 | 1.176 | 0.289 | 3.24 (1.84–5.72) |
| GSE23554 | 25 | 13 | 3.006 | 0.812 | 20.21 (4.12–99.15) |
| GSE30161 | 44 | 30 | 0.780 | 0.367 | 2.18 (1.06–4.48) |

{{PAGE_BREAK}}

### Table S2

**Supplementary Table S2. Operational high-grade serous ovarian cancer (HGSOC) sensitivity analysis (post hoc).** (a) Nested cohort flow and response composition: 454 labelled TCGA-OV patients, 402 meeting the operational HGSOC definition (401 with an OS time), and 334 of these beyond the patient-specific therapy-end landmark. (b) Death hazard ratios (95% CI), constraint tests and information criteria by eligibility, time origin and adjustment. The two Main TCGA-OV rows and the unadjusted HGSOC therapy-end row repeat Table 2; the main therapy-end landmark cohort comprises 372 patients (Figure 1A). HGSOC settings differ in eligibility and origin: diagnosis in all eligible patients; diagnosis restricted to patients who reached the therapy-end landmark; a fixed 183-day landmark; and the recorded end of first-line therapy, accepted 60–365 days after diagnosis. The two n=334 settings contain the same patients; the diagnosis-origin setting retains pre-landmark person-time, whereas the landmark setting starts follow-up at the landmark. n and Events are patients and deaths in each model; adjusted models are complete-case for age (per 10 years), stage and residual disease. PR, SD and PD versus CR come from the four-category model (M1); NCR versus CR from the CR-versus-NCR model (M3); PD versus PR+SD from the CR | PR+SD | PD model (M_PD). Plateau *P*, M2 *P* and PD-step *P* are likelihood-ratio tests of PR=SD=PD (2 df), PR=CR and SD=PD jointly (2 df), and PD=PR+SD (1 df); M2 *P* is the objective-response constraint, not a test of the response rate. Best AIC and Best BIC identify the coding with the lowest criterion in that row; differences below 2 do not distinguish models.

**(a)**

| Cohort | Definition | Total | CR | PR | SD | PD |
|---|---|---|---|---|---|---|
| All labelled TCGA-OV | Unified labelled TCGA-OV cohort | 454 | 319 | 64 | 30 | 41 |
| Operational HGSOC labelled | TCGA-OV (serous by study design), grade G2–G4, FIGO stage III–IV | 402 | 275 | 61 | 28 | 38 |
| Operational HGSOC therapy-end landmark | Same HGSOC restriction; alive/observed beyond patient-specific plausible therapy end | 334 | 241 | 49 | 17 | 27 |

**(b)**

| Setting | Adjustment | n | Events | PR vs CR | SD vs CR | PD vs CR | NCR vs CR | PD vs PR+SD | Plateau *P* | M2 *P* | PD-step *P* | Best AIC | Best BIC |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Main TCGA-OV therapy-end | none | 372 | 220 | 3.61 (2.54–5.13) | 4.16 (2.16–8.00) | 4.50 (2.90–6.98) | 3.91 (2.91–5.26) | 1.22 (0.76–1.95) | 0.67 | 8.5×10⁻¹⁰ | 0.43 | M3 | M3 |
| Main TCGA-OV therapy-end | age+stage+residual | 343 | 207 | 3.14 (2.14–4.62) | 3.73 (1.86–7.45) | 4.60 (2.89–7.32) | 3.59 (2.61–4.94) | 1.42 (0.86–2.34) | 0.37 | 3.6×10⁻⁷ | 0.18 | M3 | M3 |
| HGSOC diagnosis, all eligible | none | 401 | 253 | 3.64 (2.61–5.08) | 3.36 (2.02–5.61) | 6.78 (4.56–10.08) | 4.19 (3.19–5.51) | 1.90 (1.25–2.88) | 0.015 | 2.6×10⁻¹² | 0.004 | M_PD | M_PD |
| HGSOC diagnosis, all eligible | age+stage+residual | 367 | 233 | 3.55 (2.47–5.10) | 3.77 (2.17–6.55) | 6.33 (4.16–9.62) | 4.20 (3.11–5.67) | 1.76 (1.14–2.70) | 0.045 | 4.3×10⁻¹⁰ | 0.013 | M_PD | M_PD |
| HGSOC diagnosis, therapy-end patients | none | 334 | 206 | 3.51 (2.44–5.04) | 3.86 (1.93–7.69) | 5.11 (3.22–8.10) | 3.92 (2.89–5.33) | 1.43 (0.88–2.35) | 0.36 | 4.0×10⁻⁹ | 0.16 | M3 | M3 |
| HGSOC diagnosis, therapy-end patients | age+stage+residual | 313 | 196 | 3.30 (2.23–4.89) | 3.45 (1.66–7.17) | 4.78 (2.95–7.73) | 3.69 (2.65–5.12) | 1.44 (0.86–2.40) | 0.40 | 1.9×10⁻⁷ | 0.18 | M3 | M3 |
| HGSOC fixed 6-month landmark | none | 376 | 246 | 3.69 (2.64–5.15) | 3.24 (1.91–5.47) | 5.75 (3.75–8.82) | 3.99 (3.02–5.27) | 1.61 (1.03–2.52) | 0.12 | 5.4×10⁻¹² | 0.045 | M_PD | M3 |
| HGSOC fixed 6-month landmark | age+stage+residual | 342 | 226 | 3.58 (2.49–5.14) | 3.61 (2.05–6.38) | 5.32 (3.40–8.33) | 3.96 (2.92–5.38) | 1.48 (0.93–2.36) | 0.26 | 6.9×10⁻¹⁰ | 0.10 | M_PD | M3 |
| HGSOC therapy-end landmark | none | 334 | 206 | 3.51 (2.44–5.03) | 3.96 (1.99–7.88) | 5.14 (3.24–8.15) | 3.94 (2.90–5.35) | 1.44 (0.88–2.35) | 0.35 | 4.1×10⁻⁹ | 0.16 | M3 | M3 |
| HGSOC therapy-end landmark | age+stage+residual | 313 | 196 | 3.26 (2.20–4.84) | 3.52 (1.70–7.30) | 4.79 (2.96–7.76) | 3.67 (2.64–5.09) | 1.45 (0.87–2.42) | 0.38 | 2.6×10⁻⁷ | 0.17 | M3 | M3 |

{{PAGE_BREAK}}

### Table S3

**Supplementary Table S3. Post hoc robustness analyses (TCGA-OV therapy-end landmark and external pooling).** (a) Hazard ratios (95% CI) for death, NCR versus CR, within residual-disease strata. The two partitions overlap: ≤10 mm includes the 77 patients with no macroscopic residual (246+98=344; 77+267=344), and Any comprises 1–10 mm and >10 mm. Of 372 landmark patients, 344 had a recorded residual category (343 complete-case for age and stage); the 28 without one enter only (c), whose adjusted n is 343 (one further patient lacks stage). The HR ratio is the NCR × stratum interaction (second versus first stratum) from a common-baseline model, not the ratio of the separately fitted stratum HRs (1.82 versus 3.54/1.54=2.30); its *P* value is from a 1-df likelihood-ratio test. (b) Four-category topology within the same strata; strata with fewer than three patients in any response category are not tested. Model codes, constraint tests and ΔAIC are defined in Table S2; *P* values are unadjusted, and Best BIC agreed with Best AIC in every tested row. (c) Delayed entry at the landmark on the diagnosis time scale, and on the landmark time scale with L (months from diagnosis to the end of first-line therapy) as a covariate; these models address left truncation only. (d) Leave-one-out REML re-pooling of the primary external NCR versus CR hazard ratio at the 6-month landmark: each row omits one cohort and pools the remaining k, Events counts deaths in the remaining cohorts (so cohorts recur across rows), and *P* is from the re-pooled estimate. Omitting GSE23554 also removes six tumours sharing identifiers with PMID19318476 (Table S1). (e) Pooled estimates: REML with Wald or HKSJ confidence intervals, the REML 95% prediction interval, and a pooled Firth-penalised Cox estimate, not per-cohort Firth estimates. Role marks the predefined primary pooled estimator; the HKSJ and Firth rows are small-sample sensitivity analyses. PMID17290060 is not among the three pooled cohorts; it is excluded because its source publication was retracted. (f) Label-source sensitivity: the 307 patients with an available clinical-matrix response label (65 exclusions) and the 306 with concordant labels only (66 exclusions, also removing the one discordant label). These are source-label checks, not independent response re-adjudication. All four codings were refitted on each shared complete-case set, so hazard ratios, constraint tests and information criteria remain comparable within a row; adjusted models lose a further 18 patients without complete covariates. Both label sets are locked outputs of the therapy-end analysis.

**(a)**

| Residual-disease split | Adjustment | Stratum | n | Events | CR | NCR | NCR vs CR | HR ratio (interaction) | Interaction *P* |
|---|---|---|---|---|---|---|---|---|---|
| ≤10 mm vs >10 mm | none | ≤10 mm | 246 | 144 | 198 | 48 | 3.55 (2.43–5.19) |  |  |
| ≤10 mm vs >10 mm | none | >10 mm | 98 | 64 | 53 | 45 | 3.32 (1.92–5.72) | 0.93 (0.50–1.71) | 0.81 |
| ≤10 mm vs >10 mm | age+stage | ≤10 mm | 245 | 143 | 198 | 47 | 3.87 (2.61–5.75) |  |  |
| ≤10 mm vs >10 mm | age+stage | >10 mm | 98 | 64 | 53 | 45 | 3.72 (2.14–6.49) | 0.94 (0.51–1.73) | 0.84 |
| R0 vs any | none | R0 | 77 | 28 | 69 | 8 | 1.54 (0.46–5.15) |  |  |
| R0 vs any | none | Any | 267 | 180 | 182 | 85 | 3.54 (2.56–4.88) | 1.82 (0.53–6.27) | 0.31 |
| R0 vs any | age+stage | R0 | 77 | 28 | 69 | 8 | 1.82 (0.53–6.23) |  |  |
| R0 vs any | age+stage | Any | 266 | 179 | 182 | 84 | 3.76 (2.70–5.22) | 1.81 (0.52–6.26) | 0.32 |

**(b)**

| Stratum | Adjustment | n (CR/PR/SD/PD) | PR vs CR | SD vs CR | PD vs CR | Plateau *P* | M2 *P* | PD-step *P* | ΔAIC M1/M2/M3/M_PD | Best AIC |
|---|---|---|---|---|---|---|---|---|---|---|
| ≤10 mm | none | 246 (198/24/9/15) | 4.04 (2.53–6.44) | 2.90 (1.17–7.17) | 3.16 (1.76–5.67) | 0.68 | 2.1×10⁻⁶ | 0.59 | 3.2/25.4/0.0/1.7 | M3 |
| >10 mm | none | 98 (53/24/8/13) | 2.56 (1.39–4.72) | 4.64 (1.52–14.13) | 7.78 (3.51–17.25) | 0.028 | 0.008 | 0.013 | 1.0/6.6/4.2/0.0 | M_PD |
| ≤10 mm | age+stage | 245 (198/23/9/15) | 4.38 (2.69–7.14) | 2.57 (1.03–6.40) | 3.94 (2.14–7.24) | 0.53 | 1.1×10⁻⁶ | 0.98 | 2.7/26.2/0.0/2.0 | M3 |
| >10 mm | age+stage | 98 (53/24/8/13) | 2.89 (1.55–5.37) | 6.90 (2.15–22.21) | 7.57 (3.36–17.03) | 0.046 | 0.005 | 0.040 | 0.1/6.8/2.2/0.0 | M_PD |
| R0 | none | 77 (69/1/5/2) | – | – | – | – | – | – | – | – |
| Any | none | 267 (182/47/12/26) | 3.12 (2.14–4.55) | 3.90 (1.87–8.12) | 4.50 (2.81–7.19) | 0.38 | 2.5×10⁻⁷ | 0.20 | 2.1/28.4/0.0/0.4 | M3 |
| R0 | age+stage | 77 (69/1/5/2) | – | – | – | – | – | – | – | – |
| Any | age+stage | 266 (182/46/12/26) | 3.32 (2.26–4.88) | 4.06 (1.95–8.49) | 4.85 (2.99–7.86) | 0.36 | 9.3×10⁻⁸ | 0.18 | 2.0/30.4/0.0/0.2 | M3 |

**(c)**

| Model | Adjustment | n | NCR vs CR | PR vs CR | SD vs CR | PD vs CR | Plateau *P* | M2 *P* | PD-step *P* | ΔAIC M1/M2/M3/M_PD | Best AIC |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Delayed entry at L, diagnosis time scale | none | 372 | 3.89 (2.89–5.23) | 3.62 (2.54–5.15) | 4.10 (2.13–7.91) | 4.38 (2.82–6.81) | 0.74 | 8.0×10⁻¹⁰ | 0.49 | 3.4/41.3/0.0/1.5 | M3 |
| Delayed entry at L, diagnosis time scale | age+stage+residual | 343 | 3.61 (2.62–4.96) | 3.18 (2.16–4.67) | 3.68 (1.84–7.36) | 4.56 (2.87–7.26) | 0.41 | 2.8×10⁻⁷ | 0.20 | 2.2/28.4/0.0/0.4 | M3 |
| Landmark time scale, adjusted for L | none + L | 372 | 3.80 (2.82–5.12) | 3.54 (2.49–5.04) | 4.07 (2.11–7.85) | 4.29 (2.75–6.69) | 0.73 | 1.6×10⁻⁹ | 0.49 | 3.4/39.8/0.0/1.5 | M3 |
| Landmark time scale, adjusted for L | age+stage+residual + L | 343 | 3.57 (2.59–4.90) | 3.16 (2.15–4.63) | 3.69 (1.84–7.38) | 4.47 (2.81–7.12) | 0.44 | 3.2×10⁻⁷ | 0.22 | 2.3/28.3/0.0/0.5 | M3 |

{{PAGE_BREAK}}

**(d)**

| Pooled set | Omitted cohort | Remaining cohorts | k | Events | NCR vs CR | *P* | I², % |
|---|---|---|---|---|---|---|---|
| Primary external | GSE63885 | GSE23554, GSE30161 | 2 | 43 | 5.90 (0.67–51.64) | 0.11 | 84 |
| Primary external | GSE23554 | GSE63885, GSE30161 | 2 | 91 | 2.78 (1.78–4.35) | 6.6×10⁻⁶ | 0 |
| Primary external | GSE30161 | GSE63885, GSE23554 | 2 | 74 | 6.92 (1.18–40.47) | 0.03 | 78 |

**(e)**

| Pooled set | Role | k | Estimator | NCR vs CR | 95% prediction interval | I², % |
|---|---|---|---|---|---|---|
| Primary external | Primary | 3 | Cox, REML (Wald CI) | 4.25 (1.43–12.62) | 0.60–30.15 | 80 |
| Primary external | Sensitivity (small k) | 3 | Cox, REML (HKSJ CI) | 4.25 (0.30–59.29) | – | 80 |
| Primary external | Sensitivity (penalised) | 3 | Firth Cox, REML (Wald CI) | 4.05 (1.51–10.86) | – | 76 |

**(f)**

| Label set | Adjustment | n | Deaths | NCR vs CR | Plateau *P* | M2 *P* | Best AIC | Best BIC |
|---|---|---|---|---|---|---|---|---|
| Clinical-matrix label | none | 307 | 186 | 3.25 (2.38–4.43) | 0.93 | 5.6×10⁻⁷ | M3 | M3 |
| Clinical-matrix label | age+stage+residual | 289 | 178 | 3.45 (2.46–4.83) | 0.82 | 6.7×10⁻⁷ | M3 | M3 |
| Concordant labels only | none | 306 | 186 | 3.21 (2.35–4.39) | 0.93 | 6.9×10⁻⁷ | M3 | M3 |
| Concordant labels only | age+stage+residual | 288 | 178 | 3.43 (2.45–4.80) | 0.81 | 7.3×10⁻⁷ | M3 | M3 |

{{PAGE_BREAK}}

### Table S4

**Supplementary Table S4. Pan-cancer label-semantics audit of TCGA first-course response.** Cancer, TCGA tumour-type abbreviation; n, patients with a first-course response label; percentages use these labelled patients as denominator, except the two R0 columns, which come from the UCSC Xena clinical matrices, are restricted to patients with a recorded R status (counts in the CSV) and group CR versus NCR by the Xena response field. OS events, deaths; % therapy end known, a recorded end of first-line systemic therapy or radiotherapy; % non-surgical first-line, systemic therapy or radiotherapy starting between 120 days before and 365 days after diagnosis, the E2 criterion; E1, power rule; Eligible, both rules met; –, not recorded. Agreement between first-course and regimen-level labels and all further columns are in TableS4_pancancer_label_audit.csv (Supplementary Data 5).

| Cancer | n | CR | PR | SD | PD | OS events | % first-line systemic | % non-surgical first-line | % therapy end known | % R0 in CR | % R0 in NCR | E1 | E2 | Eligible |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| UCEC | 478 | 440 | 12 | 6 | 20 | 75 | 32 | 45 | 44 | – | – | No | No | No |
| OV | 466 | 329 | 65 | 30 | 42 | 278 | 92 | 92 | 88 | – | – | Yes | Yes | Yes |
| LGG | 445 | 135 | 63 | 146 | 101 | 111 | 49 | 65 | 62 | – | – | Yes | Yes | Yes |
| PRAD | 436 | 338 | 39 | 30 | 29 | 9 | 11 | 16 | 12 | – | – | No | No | No |
| HNSC | 435 | 386 | 6 | 6 | 37 | 154 | 37 | 64 | 63 | – | – | No | Yes | No |
| LUAD | 430 | 319 | 6 | 37 | 68 | 146 | 32 | 36 | 34 | 98 | 84 | No | No | No |
| STAD | 371 | 274 | 7 | 18 | 72 | 135 | 45 | 46 | 42 | 97 | 82 | No | No | No |
| LUSC | 363 | 311 | 4 | 17 | 31 | 137 | 30 | 33 | 32 | 97 | 90 | No | No | No |
| BLCA | 355 | 234 | 23 | 30 | 68 | 146 | 26 | 31 | 29 | – | – | Yes | No | No |
| COAD | 237 | 196 | 12 | 4 | 25 | 37 | 41 | 41 | 40 | 98 | 58 | No | No | No |
| CESC | 219 | 183 | 8 | 6 | 22 | 48 | 51 | 65 | 63 | – | – | No | Yes | No |
| KIRP | 199 | 185 | 2 | 5 | 7 | 25 | 5 | 5 | 4 | – | – | No | No | No |
| PCPG | 172 | 160 | 1 | 1 | 10 | 5 | 1 | 1 | 1 | – | – | No | No | No |
| PAAD | 144 | 70 | 10 | 8 | 56 | 82 | 65 | 66 | 61 | 84 | 46 | No | Yes | No |
| KIRC | 138 | 120 | 2 | 5 | 11 | 12 | 8 | 9 | 8 | – | – | No | No | No |
| ESCA | 110 | 91 | 3 | 7 | 9 | 29 | 31 | 45 | 43 | 96 | 83 | No | No | No |
| TGCT | 83 | 69 | 13 | 0 | 1 | 1 | 45 | 57 | 57 | – | – | No | Yes | No |
| ACC | 79 | 54 | 1 | 2 | 22 | 24 | 4 | 16 | 16 | – | – | No | No | No |
| READ | 62 | 50 | 3 | 1 | 8 | 4 | 58 | 63 | 63 | – | – | No | Yes | No |
| UCS | 49 | 31 | 4 | 1 | 13 | 28 | 63 | 71 | 71 | – | – | No | Yes | No |
| DLBC | 46 | 35 | 3 | 3 | 5 | 9 | 91 | 91 | 87 | – | – | No | Yes | No |
| KICH | 34 | 29 | 2 | 1 | 2 | 2 | 3 | 3 | 3 | – | – | No | No | No |
| GBM | 26 | 3 | 2 | 9 | 12 | 17 | 73 | 81 | 81 | – | – | No | Yes | No |

{{PAGE_BREAK}}

### Table S5

**Supplementary Table S5. Existing overall-survival, RMST and risk-set results across eight time origins (TCGA-OV).** (a) Model denominators (n, deaths and CR/PR/SD/PD counts), death hazard ratios (95% CI) and likelihood-ratio constraint tests. (b) ΔAIC and ΔBIC relative to the lowest-criterion model in each row, with the best AIC and BIC codings. (c) Unadjusted RMST and tail support at the main therapy-end landmark. (d) Denominators of the existing models; no model was refitted. (e) Hierarchical PFI exclusions, applied in the order shown.

Diagnosis rows use 453 of the 454 labelled patients, those with a recorded OS time, and retain pre-landmark follow-up; fixed-origin rows use the 426, 404 and 386 patients whose follow-up reached 183, 270 and 365 days; therapy-end rows use the 372-patient main cohort (Table 2). Fixed origins are days from diagnosis. Therapy end accepts a recorded end 60–365 days after diagnosis; End + 30 d adds 30 days; Any recorded end applies no window; Imputed end uses the existing deterministic scenario for unusable dates. None means unadjusted; adjusted models include age (per 10 years), stage and residual disease and are complete-case. M1–M3, M_PD and the plateau, M2 objective-response and PD-step tests are defined in Table S2; all *P* values are unadjusted.

In (c), differences are NCR minus CR in months from the landmark; negative values indicate shorter RMST in NCR, *P* is from the asymptotic RMST test, and at 60 months only 80 CR and 1 NCR patient remain at risk, so this difference should be interpreted cautiously. In (d), Events counts deaths for OS and progression or death for PFI; NCR-only rows exclude CR by design, the unadjusted count is the power-design denominator and the adjusted count the complete-case set for within-NCR comparisons. The 90 exclusions in (e) reduce the 454 labelled patients to the 364 unadjusted Full PFI patients in (d); the adjusted row is the 337-patient subset. No estimate, interval or *P* value was recalculated; unrounded fields are in TableS5_landmark_OS_results.csv (Supplementary Data 5).

**(a)**

| Origin | Adjustment | n / deaths | CR/PR/SD/PD | PR vs CR | SD vs CR | PD vs CR | NCR vs CR | Plateau *P* | M2 *P* | PD-step *P* |
|---|---|---|---|---|---|---|---|---|---|---|
| Diagnosis | none | 453 / 271 | 319/63/30/41 | 3.86 (2.79–5.33) | 3.58 (2.18–5.89) | 5.89 (4.02–8.62) | 4.28 (3.28–5.57) | 0.11 | 2.8×10⁻¹³ | 0.04 |
| Diagnosis | age+stage+residual | 408 / 247 | 283/58/28/39 | 3.49 (2.45–4.98) | 3.92 (2.29–6.70) | 6.09 (4.06–9.12) | 4.18 (3.12–5.59) | 0.06 | 4.1×10⁻¹⁰ | 0.02 |
| Fixed 183 d | none | 426 / 264 | 304/62/26/34 | 3.91 (2.83–5.40) | 3.46 (2.08–5.76) | 5.02 (3.33–7.56) | 4.08 (3.11–5.33) | 0.42 | 3.8×10⁻¹³ | 0.21 |
| Fixed 183 d | age+stage+residual | 382 / 240 | 269/57/24/32 | 3.53 (2.47–5.03) | 3.77 (2.17–6.55) | 5.16 (3.35–7.95) | 3.95 (2.94–5.32) | 0.30 | 5.7×10⁻¹⁰ | 0.12 |
| Fixed 270 d | none | 404 / 258 | 291/61/22/30 | 3.89 (2.81–5.39) | 3.11 (1.82–5.33) | 4.60 (3.00–7.05) | 3.90 (2.97–5.12) | 0.48 | 6.9×10⁻¹³ | 0.35 |
| Fixed 270 d | age+stage+residual | 361 / 234 | 256/56/20/29 | 3.50 (2.44–5.00) | 3.35 (1.86–6.02) | 4.72 (3.01–7.42) | 3.76 (2.78–5.08) | 0.45 | 1.0×10⁻⁹ | 0.21 |
| Fixed 365 d | none | 386 / 248 | 282/58/19/27 | 3.84 (2.76–5.36) | 2.82 (1.59–5.01) | 4.30 (2.74–6.75) | 3.74 (2.83–4.96) | 0.45 | 3.9×10⁻¹² | 0.46 |
| Fixed 365 d | age+stage+residual | 345 / 225 | 248/53/18/26 | 3.47 (2.40–5.01) | 3.25 (1.77–5.97) | 4.45 (2.77–7.16) | 3.66 (2.68–4.99) | 0.59 | 4.2×10⁻⁹ | 0.31 |
| Therapy end | none | 372 / 220 | 273/51/18/30 | 3.61 (2.54–5.13) | 4.16 (2.16–8.00) | 4.50 (2.90–6.98) | 3.91 (2.91–5.26) | 0.67 | 8.5×10⁻¹⁰ | 0.43 |
| Therapy end | age+stage+residual | 343 / 207 | 251/47/17/28 | 3.14 (2.14–4.62) | 3.73 (1.86–7.45) | 4.60 (2.89–7.32) | 3.59 (2.61–4.94) | 0.37 | 3.6×10⁻⁷ | 0.18 |
| End + 30 d | none | 362 / 218 | 266/51/17/28 | 3.62 (2.55–5.15) | 3.79 (1.91–7.53) | 4.34 (2.78–6.79) | 3.84 (2.85–5.17) | 0.78 | 7.3×10⁻¹⁰ | 0.48 |
| End + 30 d | age+stage+residual | 334 / 206 | 244/47/17/26 | 3.14 (2.14–4.61) | 3.74 (1.87–7.48) | 4.44 (2.77–7.11) | 3.55 (2.58–4.88) | 0.45 | 3.9×10⁻⁷ | 0.24 |
| Any recorded end | none | 385 / 228 | 277/54/21/33 | 3.58 (2.54–5.05) | 3.98 (2.12–7.45) | 4.73 (3.09–7.24) | 3.93 (2.94–5.24) | 0.53 | 2.8×10⁻¹⁰ | 0.28 |
| Any recorded end | age+stage+residual | 355 / 214 | 254/50/20/31 | 3.28 (2.25–4.78) | 3.66 (1.89–7.08) | 4.85 (3.10–7.61) | 3.73 (2.73–5.10) | 0.32 | 5.1×10⁻⁸ | 0.14 |
| Imputed end | none | 435 / 265 | 310/62/27/36 | 3.88 (2.81–5.37) | 3.49 (2.10–5.81) | 5.29 (3.53–7.93) | 4.12 (3.15–5.39) | 0.30 | 3.9×10⁻¹³ | 0.13 |
| Imputed end | age+stage+residual | 392 / 241 | 276/57/25/34 | 3.47 (2.43–4.95) | 3.80 (2.19–6.60) | 5.34 (3.48–8.19) | 3.96 (2.95–5.33) | 0.21 | 8.1×10⁻¹⁰ | 0.08 |

{{PAGE_BREAK}}

**(b)**

| Origin | Adjustment | ΔAIC M1/M2/M3/M_PD | ΔBIC M1/M2/M3/M_PD | Best AIC | Best BIC |
|---|---|---|---|---|---|
| Diagnosis | none | 1.9/55.7/2.3/0.0 | 6.8/53.4/0.0/1.3 | M_PD | M3 |
| Diagnosis | age+stage+residual | 1.8/41.1/3.6/0.0 | 5.4/37.6/0.1/0.0 | M_PD | M_PD |
| Fixed 183 d | none | 2.3/55.4/0.0/0.5 | 9.4/55.4/0.0/4.0 | M3 | M3 |
| Fixed 183 d | age+stage+residual | 1.9/40.5/0.4/0.0 | 8.5/40.2/0.0/3.1 | M_PD | M3 |
| Fixed 270 d | none | 2.5/54.5/0.0/1.1 | 9.6/54.5/0.0/4.7 | M3 | M3 |
| Fixed 270 d | age+stage+residual | 2.4/39.8/0.0/0.4 | 9.3/39.8/0.0/3.9 | M3 | M3 |
| Fixed 365 d | none | 2.4/50.9/0.0/1.4 | 9.4/50.9/0.0/5.0 | M3 | M3 |
| Fixed 365 d | age+stage+residual | 2.9/37.5/0.0/1.0 | 9.8/37.5/0.0/4.4 | M3 | M3 |
| Therapy end | none | 3.2/41.0/0.0/1.4 | 10.0/41.0/0.0/4.8 | M3 | M3 |
| Therapy end | age+stage+residual | 2.0/27.7/0.0/0.2 | 8.7/27.7/0.0/3.5 | M3 | M3 |
| End + 30 d | none | 3.5/41.6/0.0/1.5 | 10.3/41.6/0.0/4.9 | M3 | M3 |
| End + 30 d | age+stage+residual | 2.4/27.9/0.0/0.6 | 9.0/27.9/0.0/3.9 | M3 | M3 |
| Any recorded end | none | 2.7/42.7/0.0/0.8 | 9.6/42.7/0.0/4.2 | M3 | M3 |
| Any recorded end | age+stage+residual | 1.9/31.5/0.2/0.0 | 8.4/31.3/0.0/3.2 | M_PD | M3 |
| Imputed end | none | 1.9/55.0/0.2/0.0 | 8.8/54.7/0.0/3.3 | M_PD | M3 |
| Imputed end | age+stage+residual | 1.9/39.8/1.0/0.0 | 7.8/38.7/0.0/2.4 | M_PD | M3 |

**(c)**

| Horizon, months | RMST CR, months | RMST NCR, months | NCR − CR (95% CI), months | *P* | CR at risk | NCR at risk |
|---|---|---|---|---|---|---|
| 36 | 32.6 | 24.8 | −7.9 (−10.4 to −5.3) | 2.3×10⁻⁹ | 151 | 24 |
| 60 | 46.7 | 28.7 | −18.0 (−22.1 to −13.9) | 5.9×10⁻¹⁸ | 80 | 1 |

{{PAGE_BREAK}}

**(d)**

| Existing model | Endpoint | Adjustment | n | Events | CR/PR/SD/PD |
|---|---|---|---|---|---|
| Main analysis | OS | none | 372 | 220 | 273/51/18/30 |
| Main analysis | OS | age+stage+residual | 343 | 207 | 251/47/17/28 |
| NCR only | OS | none | 99 | 80 | 0/51/18/30 |
| NCR only | OS | age+stage+residual | 92 | 75 | 0/47/17/28 |
| Full PFI | PFI | none | 364 | 283 | 272/49/17/26 |
| Full PFI | PFI | age+stage+residual | 337 | 263 | 250/45/17/25 |

**(e)**

| PFI exclusion reason (in order) | n | CR | PR | SD | PD |
|---|---|---|---|---|---|
| therapy end missing | 56 | 35 | 8 | 7 | 6 |
| therapy end nonfinite | 0 | 0 | 0 | 0 | 0 |
| therapy end below plausible window | 9 | 1 | 2 | 2 | 4 |
| therapy end above plausible window | 5 | 3 | 1 | 1 | 0 |
| endpoint days missing | 1 | 0 | 1 | 0 | 0 |
| endpoint days nonfinite | 0 | 0 | 0 | 0 | 0 |
| endpoint event missing | 0 | 0 | 0 | 0 | 0 |
| event at or before landmark | 9 | 1 | 2 | 1 | 5 |
| censor at or before landmark | 10 | 7 | 1 | 2 | 0 |

{{PAGE_BREAK}}

### Table S6

**Supplementary Table S6. Locked proliferation and replication scores versus clinical response in three external ovarian cancer cohorts (five prespecified scores and four exploratory rows).** Differences are non-complete response (NCR) minus complete response (CR); negative values indicate a lower score in NCR, and higher scores indicate higher expression of the corresponding genes. Scores were standardised within each cohort, so units are within-cohort standard deviations (SD). The five locked scores (general proliferation, replication composite, replication licensing, DNA synthesis and ATR checkpoint) were defined before the external data were examined. The four remaining rows are exploratory: a composite of the genes in nine replication and cell-cycle pathways, MKI67 mRNA expression, the replication composite after removing its association with general proliferation, and the locked replication licensing score adjusted for general proliferation. Each cohort contributed one estimate, and cohort estimates were pooled by inverse-variance REML random-effects meta-analysis. All rows use GSE63885, GSE23554 and GSE30161 (k=3 cohorts) and the same 143 patients with a pretreatment score and a response label (70, 28 and 45); 138 of these patients were also in the landmark survival analyses, so the score and survival denominators differ. Response was recorded after first-line therapy, and definitions differed across cohorts (Table S1); no survival outcome is used in this table. None denotes an unadjusted score–response comparison, and no model included age, stage or residual disease. REML, restricted maximum likelihood; HKSJ, Hartung–Knapp–Sidik–Jonkman interval, a sensitivity interval whose width can differ substantially from the REML interval with three cohorts; I², proportion of variability attributable to between-cohort heterogeneity; PI, prediction interval. Estimated heterogeneity was zero in every row, so each PI equals its REML confidence interval. Negative cohorts counts cohorts with a difference below zero and is descriptive. *P* values are unadjusted for the nine comparisons, and every interval includes zero. Per-cohort estimates are in Supplementary Data 5.

| Score | Adjustment | Negative cohorts, n | REML difference (95% CI) | REML *P* | HKSJ 95% CI | HKSJ *P* | I² (%) | 95% prediction interval |
|---|---|---|---|---|---|---|---|---|
| General proliferation | None | 1 | 0.03 (−0.32 to 0.37) | 0.87 | −0.43 to 0.49 | 0.81 | 0 | −0.32 to 0.37 |
| Replication composite | None | 2 | −0.05 (−0.39 to 0.30) | 0.80 | −0.61 to 0.52 | 0.76 | 0 | −0.39 to 0.30 |
| Replication licensing | None | 2 | −0.04 (−0.38 to 0.31) | 0.84 | −0.42 to 0.35 | 0.72 | 0 | −0.38 to 0.31 |
| DNA synthesis | None | 2 | −0.06 (−0.40 to 0.29) | 0.75 | −0.65 to 0.53 | 0.72 | 0 | −0.40 to 0.29 |
| ATR checkpoint | None | 2 | 0.02 (−0.33 to 0.37) | 0.91 | −0.19 to 0.23 | 0.73 | 0 | −0.33 to 0.37 |
| Nine-pathway composite | None | 1 | 0.02 (−0.33 to 0.36) | 0.92 | −0.49 to 0.53 | 0.89 | 0 | −0.33 to 0.36 |
| MKI67 mRNA (z score) | None | 1 | 0.19 (−0.15 to 0.54) | 0.27 | −0.51 to 0.90 | 0.36 | 0 | −0.15 to 0.54 |
| Replication excess | None | 3 | −0.23 (−0.57 to 0.11) | 0.19 | −0.59 to 0.13 | 0.11 | 0 | −0.57 to 0.11 |
| Replication licensing | General proliferation | 3 | −0.06 (−0.19 to 0.08) | 0.39 | −0.13 to 0.02 | 0.08 | 0 | −0.19 to 0.08 |

{{PAGE_BREAK}}

### Table S7

**Supplementary Table S7. Exploratory response-partition scan and E-values for unmeasured confounding.** (a) All 15 non-empty subsets of the four response categories were scanned; 14 had a non-empty complement and defined a directed contrast, and opposite directions of the same split collapsed to seven bipartitions, each shown once with the CR-containing side as the reference. Death hazard ratios (95% CI) come from Cox models at the therapy-end landmark, unadjusted (n=372; 220 deaths) or adjusted for age (per 10 years), stage and residual disease in the 343 covariate-complete patients (207 deaths). *P* values are two-sided Wald tests; q values are Benjamini–Hochberg adjusted across the seven bipartitions within each adjustment. Partitions are ordered by adjusted q. The CR-versus-NCR contrast had the smallest *P* value before and after correction, but every bipartition separated survival (all q≤0.007). The scan was undertaken after the main analysis and no partition was pre-specified, so it is descriptive. (b) E-values for the NCR-versus-CR hazard ratio, adjusted and unadjusted, and for the adjusted PR-versus-CR hazard ratio from Table 2 as context. The E-value is the minimum risk-ratio association that an unmeasured confounder would need with both response and death to explain the observed association; the value in parentheses is the E-value for the 95% CI bound nearest the null. Because death was common (33.2% by 36 months and 51.9% by 60 months), the primary E-values convert the hazard ratio to a risk ratio for a common outcome; the uncorrected values apply the formula directly to the hazard ratio and are shown only for comparison. The PR row is contextual and was not tested for confounding.

**(a)**

| Partition | Contrast | n | Deaths | Adjusted HR (95% CI) | *P* | q | Unadjusted HR (95% CI) | *P* | q |
|---|---|---|---|---|---|---|---|---|---|
| 1 | CR vs PR+SD+PD | 343 | 207 | 3.59 (2.61–4.94) | 3.4×10⁻¹⁵ | 2.4×10⁻¹⁴ | 3.91 (2.91–5.26) | 1.5×10⁻¹⁹ | 1.1×10⁻¹⁸ |
| 2 | CR+SD vs PR+PD | 343 | 207 | 3.34 (2.41–4.63) | 5.5×10⁻¹³ | 1.9×10⁻¹² | 3.59 (2.66–4.86) | 7.4×10⁻¹⁷ | 2.6×10⁻¹⁶ |
| 3 | CR+PR vs SD+PD | 343 | 207 | 3.37 (2.27–5.01) | 1.6×10⁻⁹ | 3.8×10⁻⁹ | 3.37 (2.32–4.91) | 1.9×10⁻¹⁰ | 3.4×10⁻¹⁰ |
| 4 | CR+PD vs PR+SD | 343 | 207 | 2.67 (1.89–3.77) | 2.6×10⁻⁸ | 4.6×10⁻⁸ | 3.10 (2.25–4.27) | 3.9×10⁻¹² | 9.2×10⁻¹² |
| 5 | CR+PR+SD vs PD | 343 | 207 | 3.38 (2.16–5.28) | 1.0×10⁻⁷ | 1.4×10⁻⁷ | 3.29 (2.15–5.03) | 4.2×10⁻⁸ | 4.9×10⁻⁸ |
| 6 | CR+SD+PD vs PR | 343 | 207 | 2.46 (1.70–3.56) | 1.9×10⁻⁶ | 2.2×10⁻⁶ | 2.87 (2.04–4.02) | 1.1×10⁻⁹ | 1.6×10⁻⁹ |
| 7 | CR+PR+PD vs SD | 343 | 207 | 2.58 (1.30–5.10) | 0.007 | 0.007 | 2.77 (1.46–5.28) | 0.002 | 0.002 |

**(b)**

| Estimand | Model | HR (95% CI) | Common-outcome E-value (point; CI bound) | Uncorrected E-value (point; CI bound) |
|---|---|---|---|---|
| NCR vs CR, adjusted | M3, adjusted, n=343 | 3.59 (2.61–4.94) | 4.21 (3.27) | 6.64 (4.67) |
| NCR vs CR, unadjusted | M3, unadjusted, n=372 | 3.91 (2.91–5.26) | 4.49 (3.57) | 7.29 (5.27) |
| PR vs CR, adjusted (context) | M1, adjusted, n=343 | 3.14 (2.14–4.62) | 3.79 (2.77) | 5.73 (3.70) |

## Supplementary Figures

![](../../results/figures/supplementary/FigureS1_selection_regimen_power.png){width=190.0mm}

**Supplementary Figure S1. Selection, treatment and power sensitivity analyses for the PD step (TCGA-OV).** (A) Unadjusted death hazard ratios (95% CI), PD versus PR+SD, and plateau *P* in the main therapy-end cohort and inverse probability of inclusion weighting (IPW; each n=372), plus six restriction subsets and their intersection (seven restriction rows; 214–368 patients; 12–30 with PD; criteria in Supplementary Methods). HR>1 indicates higher PD mortality. Plateau *P* tests PR=SD=PD (M3 versus M1, 2 df; Table 2). Main/IPW use robust intervals and Wald tests; restrictions use model-based intervals and likelihood-ratio tests. Main CI: 0.75–1.98 robust versus 0.76–1.95 model-based (Table 2; Figure 3C). IPW is exploratory: one of two missing-stage patients in the 435-person proxy target was included; sparse stage–site patterns and extreme coefficients with large standard errors indicated instability. Weights are treated as fixed; proxy eligibility and uncorrected complete-case selection preclude claims of bias removal. The dashed line marks HR=1 (log scale). (B) Likelihood-ratio plateau *P* over seven fixed imputed end dates (90–300 days) for unusable dates; recorded plausible dates remain unchanged. The rise beyond 180 days coincides with PD n 36→34 and loss of one CR patient at 210 days. Dashed line: *P* = 0.05. (C) Total NCR (PR+SD+PD) patients required for 80% power (two-sided α=0.05; Schoenfeld's formula), assuming PD shares 0.1, 0.2 and 0.3, target PD-versus-PR+SD HRs 1.3, 1.5, 1.75 and 2.0, and the observed NCR event fraction 0.81. The y axis is logarithmic; the observed NCR set comprised 99 patients (30 with PD).

![](../../results/figures/supplementary/FigureS2_hgsoc_four_state.png){width=120.0mm}

**Supplementary Figure S2. Operational HGSOC sensitivity analysis.** Unadjusted hazard ratios (95% CI, log scale) for death with PR, SD and PD versus CR at the therapy-end landmark in TCGA-OV patients with grade G2–G4, FIGO III–IV disease (n=334; 206 deaths; post hoc). Adjusted estimates and other time origins are given in Supplementary Table S2.

![](../../results/figures/supplementary/FigureS3_pancancer_dichotomy.png){width=190.0mm}

**Supplementary Figure S3. NCR versus CR across TCGA tumour types.** Unadjusted hazard ratios (95% CI, log scale) for death, NCR versus CR, from diagnosis, in all labelled patients with evaluable overall survival (OS) and in the subset who received first-line systemic therapy or radiotherapy. Across the 23 labelled tumour types, estimates are shown where the analysed subset had at least 30 NCR patients, at least 10 CR patients and at least 30 OS events; thresholds were applied separately to each subset. CESC, COAD, UCEC and LUSC therefore have no treated estimate because their treated subsets did not meet the same NCR, CR or event thresholds, although treated patients were present. n is the number of patients with evaluable OS in each subset. Rows are ordered by the all-patient hazard ratio, highest at the top. No pooled estimate is shown; the six-tumour pooled estimate at the end of first-line therapy (HR 4.02, 95% CI 3.29–4.92) is reported in the main text and Supplementary Data 5. CR, complete response; NCR, non-complete response; TCGA, The Cancer Genome Atlas.

![](../../results/figures/supplementary/FigureS4_pancancer_four_state.png){width=190.0mm}

**Supplementary Figure S4. Four-category response topology in ovarian, glioma and bladder cancer.** Unadjusted hazard ratios (95% CI, log scale) for overall survival (OS) with PR, SD and PD versus CR at diagnosis and at the end of first-line therapy. Ovarian cancer and lower-grade glioma (LGG) met both pre-specified four-state eligibility rules; bladder cancer met them only after restriction to patients who received first-line systemic therapy or radiotherapy, and the unrestricted bladder set, which includes surgical response labels, is shown for comparison. For bladder cancer and LGG, the therapy-end all-patient and treated panels are identical because the therapy-end landmark is defined only for patients with first-line non-surgical therapy. The ovarian panel uses TCGA-CDR labels for all labelled patients (n=465 at diagnosis and 396 at the end of therapy) and is a secondary label-source comparison; the primary ovarian estimates are in Table 2 and Figure 2. n and deaths are shown for each panel. Each panel is a separate unadjusted Cox model with CR as the reference; no pooled estimate or test across tumour types is shown. CR, complete response; PR, partial response; SD, stable disease; PD, progressive disease; TCGA, The Cancer Genome Atlas; TCGA-CDR, TCGA Clinical Data Resource.

![](../../results/figures/supplementary/FigureS5_external_proliferation.png){width=190.0mm}

**Supplementary Figure S5. External validation of the locked proliferation score.** NCR minus CR difference in the general proliferation score (SD units, 95% CI) in the three primary external cohorts and, separately, TCGA-OV. The REML random-effects pooled estimate includes only the primary external cohorts (pre-specified primary analysis). Because the score uses pretreatment primary-tumour expression and does not require landmark eligibility, the TCGA-OV row includes all 454 response-labelled patients rather than the 372-patient landmark subset.

![](../../results/figures/supplementary/FigureS6_calibration.png){width=190.0mm}

**Supplementary Figure S6. Calibration of the adjusted NCR-versus-CR Cox model.** Predicted and observed death risk at 36 and 60 months after the therapy-end landmark in the 343 covariate-complete development-set patients (207 deaths). (A, B) By four-category response at 36 months (A) and 60 months (B); each point is the mean predicted risk and the Kaplan–Meier observed risk in that category, and vertical bars show the 95% CI of the observed risk. (C, D) By decile of predicted risk at 36 months (C) and 60 months (D). The diagonal is the line of identity. Inset values are the calibration-in-the-large (CITL; a logit-scale intercept, negative values indicate overprediction), the observed-to-expected (O:E) ratio and the optimism-corrected calibration slope from 1,000 case-resampling bootstrap samples (978 and 985 valid at 36 and 60 months). CITL, O:E and grouped points are apparent development-set checks; only the reported slope is optimism-corrected. Apparent overall calibration was close to ideal at both horizons. At 36 months, overprediction in PR and underprediction in PD were imprecise subgroup deviations; both predictions lie within the observed-risk CIs. At 60 months, tail support was sparse and the Kaplan–Meier estimate was 100% in PR and SD, so no interval is shown for these groups. Predictions use the fitted model and baseline hazard; no model was refitted for this figure.

## Supplementary Data

**Supplementary Data 1** (CSV; 454 rows). TCGA-OV case-level data: patient identifier, response label and source, covariates, survival, first-line regimen and dates, landmark-cohort inclusion and exclusion reason.

**Supplementary Data 2** (CSV; 148 rows, serous samples). External cohort sample-level inventory, including samples without a four-class response: sample identifier, four-class response where available, the binary CR/non-CR indicator (`noncr`), overall survival, debulking status, grade and stage. GSE23554 provides the binary CR versus incomplete response contrast only.

**Supplementary Data 3** (CSV). TCGA-OV treatment-date audit: re-derived first-line dates and descriptive flags for missing end dates, duplicate records, non-chemotherapy or bevacizumab records, radiotherapy-defined ends, later systemic starts, possible regimen switches and atypical durations. Flags did not alter any date or inclusion decision.

**Supplementary Data 4** (`SupplementaryData4_TCGA_OV_risk_set_audit.csv`; 454 rows). One row per labelled TCGA-OV patient, retaining original endpoint dates/statuses and appending OS/PFI eligibility, covariate-completeness and descriptive date-logic flags. Hierarchical PFI exclusion reasons and model-specific n/events are summarised in the risk-set audit summary (Supplementary Data 5) and Supplementary Table S5. No model was fitted and no existing eligibility decision changed.

**Supplementary Data 5** (`SupplementaryData5_reporting_bundle.zip`). Existing-result and data-dictionary bundle: Tables S4–S7 CSVs, RMST and numbers at risk, the risk-set audit summary, the full pan-cancer label audit, four-state topology models, cancer-specific NCR-versus-CR estimates and their pooled meta-analysis, per-cohort external survival inputs (log hazard ratio and standard error) behind the pooled NCR-versus-CR estimate, label-source and strictly concordant sensitivity models, primary external score rows, pre-specified gene lists and coverage, Data 1–4 field dictionaries, a claim-to-source index, input hashes and the original internal external-criteria excerpt. Only publication-eligible external cohorts are included. Missing standard errors or identifier-version information are not reconstructed.

### Data conventions

Data 1–4 dates are days from diagnosis; post-landmark model time is in months. Blank/NA denotes missing, whereas zero is a valid recorded day or event value. Event 1 denotes a recorded event and 0 censoring. CR, FIGO I–II and R0 are model reference categories; `noncr=0` is CR. Data 2 grade, stage and optimal-debulking fields retain cohort-specific source definitions rather than being silently treated as TCGA categories. Data 3 flags can overlap; Data 4 exclusion reasons are hierarchical, whereas its date flags can overlap. The complete Data 1–4 dictionary in Data 5 records field types, units, missingness, reference categories and derivation. No CSV contains a verified response-assessment date.


## Supplementary References

References cited in this appendix are numbered S1–S47 in order of first citation and are listed separately from the main reference list; works also cited in the main text keep their main-text numbers in that list.

S1. Liu J, Lichtenberg T, Hoadley KA, et al. An integrated TCGA pan-cancer clinical data resource to drive high-quality survival outcome analytics. *Cell*. 2018;173(2):400-416.e11. doi:10.1016/j.cell.2018.02.052

S2. Goldman MJ, Craft B, Hastie M, et al. Visualizing and interpreting cancer genomics data via the Xena platform. *Nat Biotechnol*. 2020;38(6):675-678. doi:10.1038/s41587-020-0546-8

S3. Grossman RL, Heath AP, Ferretti V, et al. Toward a shared vision for cancer genomic data. *N Engl J Med*. 2016;375(12):1109-1112. doi:10.1056/NEJMp1607591

S4. Anderson JR, Cain KC, Gelber RD. Analysis of survival by tumor response. *J Clin Oncol*. 1983;1(11):710-719. doi:10.1200/JCO.1983.1.11.710

S5. Dafni U. Landmark analysis at the 25-year landmark point. *Circ Cardiovasc Qual Outcomes*. 2011;4(3):363-371. doi:10.1161/CIRCOUTCOMES.110.957951

S6. Efron B. The efficiency of Cox's likelihood function for censored data. *J Am Stat Assoc*. 1977;72(359):557-565. doi:10.1080/01621459.1977.10480613

S7. Volinsky CT, Raftery AE. Bayesian information criterion for censored survival models. *Biometrics*. 2000;56(1):256-262. doi:10.1111/j.0006-341x.2000.00256.x

S8. Burnham KP, Anderson DR. *Model Selection and Multimodel Inference: A Practical Information-Theoretic Approach*. 2nd ed. Springer; 2002. doi:10.1007/b97636

S9. Schuirmann DJ. A comparison of the two one-sided tests procedure and the power approach for assessing the equivalence of average bioavailability. *J Pharmacokinet Biopharm*. 1987;15(6):657-680. doi:10.1007/BF01068419

S10. Schoenfeld DA. Sample-size formula for the proportional-hazards regression model. *Biometrics*. 1983;39(2):499-503. doi:10.2307/2531021

S11. van Buuren S, Groothuis-Oudshoorn K. mice: multivariate imputation by chained equations in R. *J Stat Softw*. 2011;45(3):1-67. doi:10.18637/jss.v045.i03

S12. Li KH, Raghunathan TE, Rubin DB. Large-sample significance levels from multiply imputed data using moment-based statistics and an F reference distribution. *J Am Stat Assoc*. 1991;86(416):1065-1073. doi:10.1080/01621459.1991.10475152

S13. Harrell FE Jr, Lee KL, Mark DB. Multivariable prognostic models: issues in developing models, evaluating assumptions and adequacy, and measuring and reducing errors. *Stat Med*. 1996;15(4):361-387. doi:10.1002/(SICI)1097-0258(19960229)15:4<361::AID-SIM168>3.0.CO;2-4

S14. Grambsch PM, Therneau TM. Proportional hazards tests and diagnostics based on weighted residuals. *Biometrika*. 1994;81(3):515-526. doi:10.1093/biomet/81.3.515

S15. Royston P, Parmar MK. Restricted mean survival time: an alternative to the hazard ratio for the design and analysis of randomized trials with a time-to-event outcome. *BMC Med Res Methodol*. 2013;13:152. doi:10.1186/1471-2288-13-152

S16. Uno H, Claggett B, Tian L, et al. Moving beyond the hazard ratio in quantifying the between-group difference in survival analysis. *J Clin Oncol*. 2014;32(22):2380-2385. doi:10.1200/JCO.2014.55.2208

S17. Seaman SR, White IR. Review of inverse probability weighting for dealing with missing data. *Stat Methods Med Res*. 2013;22(3):278-295. doi:10.1177/0962280210395740

S18. VanderWeele TJ, Ding P. Sensitivity analysis in observational research: introducing the E-value. *Ann Intern Med*. 2017;167(4):268-274. doi:10.7326/M16-2607

S19. Ganzfried BF, Riester M, Haibe-Kains B, et al. curatedOvarianData: clinically annotated data for the ovarian cancer transcriptome. *Database (Oxford)*. 2013;2013:bat013. doi:10.1093/database/bat013

S20. Davis S, Meltzer PS. GEOquery: a bridge between the Gene Expression Omnibus (GEO) and BioConductor. *Bioinformatics*. 2007;23(14):1846-1847. doi:10.1093/bioinformatics/btm254

S21. Waldron L, Riester M, Ramos M, Parmigiani G, Birrer M. The doppelgänger effect: hidden duplicates in databases of transcriptome profiles. *J Natl Cancer Inst*. 2016;108(11):djw146. doi:10.1093/jnci/djw146

S22. Berchuck A, Iversen ES, Luo J, et al. Microarray analysis of early stage serous ovarian cancers shows profiles predictive of favorable outcome. *Clin Cancer Res*. 2009;15(7):2448-2455. doi:10.1158/1078-0432.CCR-08-2430

S23. Lisowska KM, Olbryt M, Dudaladava V, et al. Gene expression analysis in ovarian cancer - faults and hints from DNA microarray study. *Front Oncol*. 2014;4:6. doi:10.3389/fonc.2014.00006

S24. Lisowska KM, Olbryt M, Student S, et al. Unsupervised analysis reveals two molecular subgroups of serous ovarian cancer with distinct gene expression profiles and survival. *J Cancer Res Clin Oncol*. 2016;142(6):1239-1252. doi:10.1007/s00432-016-2147-y

S25. Marchion DC, Cottrill HM, Xiong Y, et al. BAD phosphorylation determines ovarian cancer chemosensitivity and patient survival. *Clin Cancer Res*. 2011;17(19):6356-6366. doi:10.1158/1078-0432.CCR-11-0735

S26. Ferriss JS, Kim Y, Duska L, et al. Multi-gene expression predictors of single drug responses to adjuvant chemotherapy in ovarian carcinoma: predicting platinum resistance. *PLoS One*. 2012;7(2):e30550. doi:10.1371/journal.pone.0030550

S27. Dressman HK, Berchuck A, Chan G, et al. An integrated genomic-based approach to individualized treatment of patients with advanced-stage ovarian cancer. *J Clin Oncol*. 2007;25(5):517-525. doi:10.1200/JCO.2006.06.3743. Retraction in: *J Clin Oncol*. 2012;30(6):678.

S28. Retraction. An integrated genomic-based approach to individualized treatment of patients with advanced-stage ovarian cancer. *J Clin Oncol*. 2012;30(6):678. doi:10.1200/JCO.2012.42.0331

S29. Viechtbauer W. Conducting meta-analyses in R with the metafor package. *J Stat Softw*. 2010;36(3):1-48. doi:10.18637/jss.v036.i03

S30. Higgins JP, Thompson SG. Quantifying heterogeneity in a meta-analysis. *Stat Med*. 2002;21(11):1539-1558. doi:10.1002/sim.1186

S31. IntHout J, Ioannidis JP, Borm GF. The Hartung-Knapp-Sidik-Jonkman method for random effects meta-analysis is straightforward and considerably outperforms the standard DerSimonian-Laird method. *BMC Med Res Methodol*. 2014;14:25. doi:10.1186/1471-2288-14-25

S32. Heinze G, Schemper M. A solution to the problem of monotone likelihood in Cox regression. *Biometrics*. 2001;57(1):114-119. doi:10.1111/j.0006-341X.2001.00114.x

S33. Cancer Genome Atlas Research Network. Integrated genomic analyses of ovarian carcinoma. *Nature*. 2011;474(7353):609-615. doi:10.1038/nature10166

S34. Ritchie ME, Phipson B, Wu D, et al. limma powers differential expression analyses for RNA-sequencing and microarray studies. *Nucleic Acids Res*. 2015;43(7):e47. doi:10.1093/nar/gkv007

S35. Benjamini Y, Hochberg Y. Controlling the false discovery rate: a practical and powerful approach to multiple testing. *J R Stat Soc Series B Stat Methodol*. 1995;57(1):289-300. doi:10.1111/j.2517-6161.1995.tb02031.x

S36. Korotkevich G, Sukhov V, Budin N, Shpak B, Artyomov MN, Sergushichev A. Fast gene set enrichment analysis. *bioRxiv* [Preprint]. 2016:060012. doi:10.1101/060012

S37. Wu D, Smyth GK. Camera: a competitive gene set test accounting for inter-gene correlation. *Nucleic Acids Res*. 2012;40(17):e133. doi:10.1093/nar/gks461

S38. Liberzon A, Birger C, Thorvaldsdóttir H, Ghandi M, Mesirov JP, Tamayo P. The Molecular Signatures Database (MSigDB) hallmark gene set collection. *Cell Syst*. 2015;1(6):417-425. doi:10.1016/j.cels.2015.12.004

S39. Gillespie M, Jassal B, Stephan R, et al. The Reactome pathway knowledgebase 2022. *Nucleic Acids Res*. 2022;50(D1):D687-D692. doi:10.1093/nar/gkab1028

S40. Liberzon A, Subramanian A, Pinchback R, Thorvaldsdóttir H, Tamayo P, Mesirov JP. Molecular signatures database (MSigDB) 3.0. *Bioinformatics*. 2011;27(12):1739-1740. doi:10.1093/bioinformatics/btr260

S41. Hänzelmann S, Castelo R, Guinney J. GSVA: gene set variation analysis for microarray and RNA-seq data. *BMC Bioinformatics*. 2013;14:7. doi:10.1186/1471-2105-14-7

S42. Langfelder P, Horvath S. WGCNA: an R package for weighted correlation network analysis. *BMC Bioinformatics*. 2008;9:559. doi:10.1186/1471-2105-9-559

S43. Knijnenburg TA, Wang L, Zimmermann MT, et al. Genomic and molecular landscape of DNA damage repair deficiency across The Cancer Genome Atlas. *Cell Rep*. 2018;23(1):239-254.e6. doi:10.1016/j.celrep.2018.03.076

S44. Cerami E, Gao J, Dogrusoz U, et al. The cBio cancer genomics portal: an open platform for exploring multidimensional cancer genomics data. *Cancer Discov*. 2012;2(5):401-404. doi:10.1158/2159-8290.CD-12-0095

S45. Gao J, Aksoy BA, Dogrusoz U, et al. Integrative analysis of complex cancer genomics and clinical profiles using the cBioPortal. *Sci Signal*. 2013;6(269):pl1. doi:10.1126/scisignal.2004088

S46. Ellrott K, Bailey MH, Saksena G, et al. Scalable open science approach for mutation calling of tumor exomes using multiple genomic pipelines. *Cell Syst*. 2018;6(3):271-281.e7. doi:10.1016/j.cels.2018.03.002

S47. Blanche P, Dartigues JF, Jacqmin-Gadda H. Estimating and comparing time-dependent areas under receiver operating characteristic curves for censored event times with competing risks. *Stat Med*. 2013;32(30):5381-5397. doi:10.1002/sim.5958
