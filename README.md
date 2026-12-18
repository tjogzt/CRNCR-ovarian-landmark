# Objective response and survival in ovarian cancer: TCGA-OV landmark analysis

This repository is the standardized, GitHub-ready release of the code, configuration and final scholarly outputs for:

> **Objective response obscures the prognostic difference between complete and partial response in ovarian cancer: a TCGA-OV landmark analysis**

**Release v1.1.0 — 18 December 2026.** Code and results: <https://github.com/tjogzt/CRNCR-ovarian-landmark/tree/v1.1.0>. Archived release: Zenodo DOI [10.5281/zenodo.25366608](https://doi.org/10.5281/zenodo.25366608); concept DOI [10.5281/zenodo.24055537](https://doi.org/10.5281/zenodo.24055537) resolves the latest version. Earlier public releases remain available from their version tags and DOI records.

## Scientific scope

The study compares four response representations: four-category response (M1), objective response (M2), a complete-response threshold (M3), and a post hoc progressive-disease step. Follow-up starts at a patient-specific landmark near the recorded end of first-line therapy. The analysis is prognostic, not causal; recorded response labels are chart-abstracted categories rather than centrally adjudicated RECIST assessments.

The evidence about non-complete response is deliberately bounded. The CR-versus-NCR coding had the lowest information criteria among single-parameter codings, but discrimination was similar to the four-category model, the plateau test was underpowered and was rejected in the only external four-class cohort, and equivalence among PR, SD and PD was not established.

## Repository layout

```text
.
├── R/00_project_configuration.R    Central analysis, style and path loader
├── scripts/                       Numbered stages 00-35 except retired Chinese-review tools
├── config/                        Scientific settings, figure/submission style and validation contracts
├── data/
│   ├── processed/                 Compact public-data derivatives for clinical reproduction
│   ├── supplementary/             Supplementary Data 1-5
│   └── external/                  Ignored local raw-data cache
├── results/
│   ├── figures/main/              Formal main Figures 1-3 (PNG and vector PDF)
│   ├── figures/supplementary/     Formal Supplementary Figures S1-S6
│   └── tables/                    Formal and locked analysis tables
├── manuscript/
│   ├── source/                    Editable English manuscript sections and verified references
│   ├── submission/                Final Markdown, DOCX, TeX and PDF outputs
│   └── strobe/                    STROBE checklist
├── docs/                          Workflow, code/configuration and data-source documentation
├── environment/                   Recorded package versions and session information
├── .gitignore / .gitattributes / .editorconfig
├── CITATION.cff / LICENSE / LICENSE.md / DESCRIPTION
├── .zenodo.json
├── Makefile / package.json / package-lock.json / renv.lock
└── README.md
```

Raw third-party datasets, logs, Python bytecode, LaTeX auxiliaries, dependency directories, historical review archives and the Chinese translation-only build tools are not part of this repository. The frozen manuscript submission package remains outside this repository under `../submission_package/ESMO_Open_20261217/`.

## Reproducibility status

The following checks are run from the repository root and do not require network access:

```bash
make repo-check     # portable layout, names, English headers/comments, config, syntax
make check          # repo-check plus R/Python/JavaScript/JSON and configuration loader tests
make cv-check       # internal concordance-count invariants
make clinical       # stages 17-20, 34 and 35 from included public-data derivatives
make audit          # manuscript claims (162 fields) and figure typography (18 formal files)
make release-check  # destructive cache cleanup followed by strict physical-tree validation
```

`make release-check` removes ignored build artefacts; do not run it on historical evidence directories.

The clinical scripts are generally self-contained when the required dependencies and included compact derivatives are present. The full `make pipeline` additionally needs raw Xena/GEO/cBioPortal caches that are not redistributed; the public sources and expected local layout are documented in `docs/DATA_SOURCES.md`. R package versions are recorded in `renv.lock` and `environment/`; Python packages in `environment/python_requirements.txt`; Node dependencies in `package-lock.json`.

## Code organization

- **Stage boundaries are intentional.** Files follow `NN_short_english_function.R|py|js`, with shared R helpers in `R/00_project_configuration.R` and shared Python helpers in `scripts/28_submission_utilities.py`. Stages with different estimands, inputs or failure conditions are not merged merely to reduce file count.
- **Headers and comments.** Every source file has an English header with file name, purpose, author attribution, creation date, inputs, outputs and runtime parameters. Function headers and inline comments describe estimands, design invariants, missing-value rules, counterfactual assumptions and failure conditions.
- **No hand-written study data.** Patient/sample observations are read from public-source derivatives or locked result tables. No mock patient cohort is generated.
- **Configuration-driven analysis.** Response levels, landmark windows, resampling counts, covariate terms, thresholds, assay panels, platform/API identifiers and figure/document settings are read from `config/*.yml` or `config/*.json`. In this revision, the exploratory calibration sensitivity, common-horizon E-value inputs, outcome quantiles and tipping-time assumption were moved out of code into `config/analysis.yml`; the adjusted context estimate is now read from the locked four-category result table instead of retyped.
- **Permitted literals.** Universal mathematical identities, zero/one coding, array indices, file-format magic numbers, status codes and statistical definitions such as a likelihood-ratio degrees-of-freedom calculation remain explicit in algorithms. They are not study data or tunable business settings. Regression assertions under `stopifnot()` remain independent guards on the published cohort rather than fitting inputs.

See `docs/CODE_AND_CONFIGURATION.md` for the full value-classification policy and `docs/WORKFLOW.md` for stage dependencies.

### WP0 method registry

`config/reproduction_contract.json` schema 2.0 is the single machine-readable authority for frozen scientific protocols and mathematical constants that intentionally remain in versioned code. Its `governance_view_sha256` binds the generated read-only view in `docs/METHOD_REGISTRY.md`. Each of the 30 registered entries records its value/expression, source file, symbol, exact anchor text, source SHA-256, scientific meaning, estimand, validation level and affected outputs. `make check` verifies schema, digest, anchors and affected paths. The registry is an audit snapshot, not runtime configuration; editing a registered source requires an explicit contract review.

## Data and privacy

All identifiers originate from public TCGA, GDC, GEO, cBioPortal and curatedOvarianData resources. No institutional cohort or private patient data is included. Public identifiers are retained to support auditability. Raw large matrices are downloaded separately from the documented public sources and are excluded by `.gitignore`.

## Manuscript and journal outputs

The final English manuscript was audited against ESMO Open requirements. At the 17-18 December 2026 release point: main text 3,994/4,000 words; structured abstract 297/300 words; Key Message 392/400 characters; five highlights of 107/93/123/106/84 characters; 47 main references; 2 tables and 3 main figures. The cover letter is one page. The disclosed figure/table legend word count is 1,007 and is not included in the main-text count; the journal's treatment of legends remains an editorial-office question.

The main Funding statement includes the author-confirmed sentence: "The funders had no role in study design, data collection and analysis, decision to publish, or preparation of the manuscript."

## Limitations

- Follow-up is anchored at recorded treatment end because response-assessment dates were unavailable; residual guarantee-time bias cannot be excluded.
- TCGA response categories are chart-abstracted legacy fields; misclassification is possible.
- External cohorts are small and heterogeneous, with cohort-specific NCR definitions.
- The PD step is underpowered and remains unresolved.
- Results are prognostic associations and should not guide maintenance selection or be interpreted as causal effects.

## License and citation

Project code and documentation are released under the MIT License (`LICENSE` and `LICENSE.md`). Public source data remain subject to their providers' terms. Citation metadata and the archived software DOI are in `CITATION.cff`.

## Release curation

This directory contains only effective source, configuration, required runtime assets and formal outputs. Logs, caches, local path configuration, dependency directories, LaTeX auxiliary files, retired Chinese-review builders and duplicated historical snapshots live outside the repository and are excluded by `.gitignore`. The local refactor and validation report is maintained outside the repository under `../submission_review/round_20261218/`.
