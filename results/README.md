# Results directory

- `figures/main/`: three formal manuscript figures in PNG and PDF.
- `figures/supplementary/`: six formal supplementary figures (S1-S6).
- `tables/main/`: formal Tables 1-2, including machine-readable and formatted Table 2.
- `tables/supplementary/`: formal sources behind Supplementary Tables S1-S7, including the external cohorts, operational HGSOC flow and topology, post hoc robustness analyses, pan-cancer label audit, treatment-date/risk-set audits, external score summaries, response-partition scan and E-values.
- Files in `tables/main/` and `tables/supplementary/` are byte-identical copies written by stage 20 from the analysis directories; stage 21 assembles the formatted supplementary tables from the same sources.
- Named analysis directories under `tables/`: compact locked outputs required by the manuscript build and audit trail.
- `tables/compact/`: selected molecular, pathway, and WGCNA summaries; large reproducible gene-level intermediates are excluded. Analysis-native figure copies are retained where a downstream rendering script reads them; the formal deliverables are under `figures/main/` and `figures/supplementary/`.
