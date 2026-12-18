# Reproducibility and verification

## What is included

The repository includes compact public-data derivatives under `data/processed/`, Supplementary Data 1-5, locked analysis tables, formal figures, and the final English manuscript sources and outputs. It does not include large raw expression, methylation, copy-number, protein-array or WGCNA intermediate objects. Those are obtained from the public sources in `DATA_SOURCES.md`; the corresponding scripts fail with an explicit missing-input message rather than generating substitute data.

## Execution layers

1. **Static governance:** `python3 scripts/27_validate_repository_structure.py` validates numbered names, complete English headers, English comments/explicit messages, absence of local paths and forbidden files, configuration types/ranges and Python syntax. `make check` adds R parsing, JSON parsing, JavaScript syntax, loader/style validation and concordance-count invariants.
2. **Clinical reproduction from included derivatives:** `make clinical` runs stages 17-20, 34 and 35. It reconstructs the therapy-end landmark models, selection/regimen/power summaries, operational HGSOC sensitivity, response-partition/calibration/E-values, tipping sensitivity and publication figures/tables from included observed clinical derivatives and locked upstream summaries.
3. **Result-dependent audits:** `python3 scripts/24_validate_manuscript_claims.py` checks 162 manuscript numeric/source fields; `python3 scripts/26_audit_figure_typography.py` checks 18 formal figure assets. These are deterministic consistency checks, not new estimates.
4. **Full pipeline:** stages 01-16 need the separately downloaded raw public data described in `DATA_SOURCES.md`. `make pipeline` is therefore not expected to run in a bare GitHub checkout without those inputs and the full R/Bioconductor environment.

## Refactor verification performed on 17-18 December 2026

- R, Python and JavaScript syntax checks were run on the final release tree.
- The configuration loader was exercised after adding the `clinical_model`, `response_sensitivity` and `selection_tipping` groups.
- Refactored `scripts/34_response_partition_calibration_sensitivity.R` was run end-to-end from the included derivatives. All CSV/TXT outputs in `results/tables/ov_response_sensitivity/` and the copied Supplementary Table S7 CSVs were byte-identical to the pre-refactor outputs. The Figure S6 PNG was byte-identical; its PDF was regenerated with a new creation timestamp and identical extracted text.
- Refactored `scripts/35_landmark_selection_tipping.R` was run end-to-end. Both CSVs in `results/tables/ov_selection_tipping/` were byte-identical to the pre-refactor outputs.
- `make clinical` completed successfully from the clean directory (stages 17-20, 34 and 35). All regression result tables were unchanged. PNG pixels for regenerated figures were identical to the baseline; changed PNG bytes were metadata only. The dispatcher now stages the freshly regenerated Figure 2 and Figure S2 PDF/PNG pairs before the protected-artwork check, fixing stale-copy hashes after a clinical rebuild. `make audit` then passed all 162 claim fields, 18 provenance checks and 18 typography checks.
- `scripts/17_fit_therapy_end_landmark.R` was rerun earlier during the same release cycle after changing only a figure label; all analysis tables were byte-identical, with only Figure 2D output changed from “ORR selected” to “M2 selected”.
- Manuscript audit: 162 claim fields passed; 18 figure-provenance records and 18 formal figure typography checks passed. The primary manuscript PDF contains the approved funder-role statement on page 11.

## Determinism and platform caveats

- Seeds are configured per analysis stage and reset immediately before stochastic steps where the script controls them. The historical seed and rounding conventions were preserved; they were not replaced with a new project-wide seed because that would alter published results.
- Bootstrap, multiple imputation, Monte Carlo tests, cross-validation, split-half resampling and power curves use observed data or explicitly labelled statistical designs. They are not mock cohorts.
- Scripts 34-35 are deterministic for the recorded R libraries and included data. WGCNA and other large parallel routines may have negligible platform-dependent numeric differences; those upstream stages were not rerun end-to-end for this directory-only refactor.
- No raw patient data, private institutional cohort, credentials, local absolute paths or local `config/paths.yml` are included.

## Artifact identity

Formal tables from scripts 34-35 are unchanged. The regenerated Figure S6 PDF differs in binary metadata only; use the tracked vector/PNG pair as the release artifact. Any later scientific modification should be followed by `make audit`, checksum regeneration and an explicit change note rather than silent replacement.

## WP0 governance verification

The frozen-method registry was added after the validated baseline `e7a5523e4a4b46c6b1c0c28e7169fd6929512ee0` (annotated tag `submission-baseline-20261218`) without editing any analysis script or numeric result. `make check` now also verifies the registry schema, per-entry source SHA-256 and anchor occurrence, the presence of every affected-output path and the digest of the generated human view. `make audit` and the existing clinical outputs are unchanged by this documentation-only governance layer.

## Release v1.1.1 artifact identity

Release v1.1.1 is the public archival version dated 2026-12-18. Its GitHub tag is `v1.1.1`. The Zenodo concept DOI `10.5281/zenodo.24055537` resolves the latest archived release and its version-specific DOI; citing the concept DOI in manuscript and software metadata avoids a version archive citing a not-yet-registered DOI. The public archive contains only the tracked, non-cache release tree; the pre-release provenance tags and internal review directories remain local and are not required to reproduce the analysis. The scientific result tables are unchanged relative to the preceding public release.
