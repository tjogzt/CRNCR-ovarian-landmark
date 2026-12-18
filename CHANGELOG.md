# Changelog

## Release v1.1.1 — 2026-12-18

- Corrects archival self-citation to use the persistent Zenodo concept DOI `10.5281/zenodo.24055537`, which resolves the latest release and its version-specific DOI.
- Supersedes v1.1.0 for citation and submission use; scientific analyses and results are identical. v1.1.1 is the release intended for the ESMO Open submission.

## Release v1.1.0 — 2026-12-18

- Final archival release integrating the standardized repository with the prior public GitHub history, without rewriting earlier release tags.
- Includes the validated WP0 frozen-method registry and the LR-002 source-cohort settings and recruitment-period documentation in the supplementary appendix and STROBE checklist.
- Updated manuscript data-availability and cover-letter statements to cite release v1.1.0 and Zenodo DOI `10.5281/zenodo.25366608` (concept DOI `10.5281/zenodo.24055537`).
- Added release metadata (`.zenodo.json`, `CITATION.cff`, package versions) and a checksum-bound public archive. Scientific analysis results were not changed.

## WP0 method-registry governance — 2026-12-18

- Extended `config/reproduction_contract.json` to schema 2.0 with the three-tier configuration partition and a 30-entry frozen-method registry: 29 frozen protocol entries and one display approximation; 12 dynamically exercised baseline entries and 18 static-inventory entries.
- Added generated `docs/METHOD_REGISTRY.md`, bound to the JSON authority by SHA-256.
- Extended `scripts/27_validate_repository_structure.py` to fail on schema drift, missing fields, duplicate IDs, invalid categories/levels, missing affected outputs, changed source hashes, missing anchors or stale human-view digest.
- No executable analysis logic, model setting or numeric output changed. The validated baseline remains tagged `submission-baseline-20261218`.

## Standardized GitHub release — 2026-12-18

### Added

- Clean, self-contained GitHub release tree with final code, configuration, compact public-data derivatives, formal figures/tables and English manuscript outputs.
- New `clinical_model`, `response_sensitivity` and `selection_tipping` configuration groups in `config/analysis.yml`, with explicit loader validation and entries in `config/reproduction_contract.json`.
- Concise repository documentation for code/configuration policy, workflow, public data sources and verified reproducibility scope.
- Canonical MIT `LICENSE` text replacing the unresolved template in the source workspace.

### Changed

- Refactored `scripts/34_response_partition_calibration_sensitivity.R` to read covariate terms, factor levels, bootstrap count, prediction horizons, decile count, bootstrap guards, summary quantiles and Wald multiplier from configuration. Adjusted PR-versus-CR context estimates are now read from the locked four-category result table instead of being retyped.
- Refactored `scripts/35_landmark_selection_tipping.R` to read the synthetic tipping time from configuration and to derive scenario descriptions from observed excluded-group counts.
- Fixed stage 20 publication dispatch to stage regenerated Figure 2 and Figure S2 PDF/PNG pairs before protected-artwork hashing, so a successful `make clinical` leaves formal copies consistent with their analysis-native sources.
- Expanded English algorithm comments for clinical-label mapping and model fitting, molecular validation grid logic, WGCNA power selection/association layers and the counterfactual tipping construction.
- Removed the unused `ensure_output_directory()` helper.
- Corrected documentation counts and removed references to the Chinese-review workflow and private packaging maps from public build targets.

### Removed from the GitHub release

- Translation-only builder tools `scripts/36_build_chinese_review.py` and `scripts/37_check_chinese_sync.py`, together with the Chinese review sources/outputs.
- Internal revision archives, reconciliation logs, review-stage snapshots, dependency directories, LaTeX auxiliaries, local path files and editor debris.

### Unchanged

- Study cohort membership, response definitions, endpoints, model formulas, seeds, resampling settings and all reported estimates.
- Stage 34-35 analysis tables: byte-identical to the pre-refactor outputs. Figure S6 PNG is byte-identical; its PDF was regenerated with new metadata only.
- Manuscript content and its ESMO Open revision status, including the approved funder-role statement.
