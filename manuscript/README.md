# Manuscript directory

- `source/`: editable ESMO Open section files, verified reference metadata, and shared LaTeX formatting.
- `submission/`: generated Markdown, DOCX, TeX, and PDF files plus the cover letter and highlights.
- `strobe/`: STROBE reporting checklist.
- Stage 23 can create a temporary illustrated review copy with figures appended; it is not an upload file and is intentionally excluded from this repository. ESMO Open requires figures as separate files (`results/figures/main/`).

Run `python3 scripts/21_build_esmo_submission.py` before `python3 scripts/23_build_submission_latex.py`, then run `make audit`. Author, affiliation, corresponding-author, ORCID, funding and funder-role, ethics, author-contribution, conflict-of-interest, and AI-use statements are included. No preprint or submission is performed by these build commands.
