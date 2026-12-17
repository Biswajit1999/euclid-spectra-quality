# Literature Seeds — Verify Before Public Release

The following are starting points, not a substitute for final citation verification.

- Euclid Q1 overview, arXiv:2503.15302
- Euclid SIR spectroscopic processing, arXiv:2503.15307
- Euclid NIR processing, arXiv:2503.15304
- Euclid Q1 spectroscopy science papers
- Astropy/specutils official packages

## Verification requirement

Before finalising `references.bib`, verify each title, author list, year, journal, DOI/arXiv identifier and archive URL against a primary source. If a citation cannot be verified, mark it `VERIFICATION_PENDING` rather than inventing metadata.

## Spectroscopic extraction reference — 2026-12-17

Euclid Collaboration: Copin et al. (2025), *Euclid Quick Data Release (Q1): From spectrograms to spectra: the SIR spectroscopic Processing Function*, [arXiv:2503.15307](https://arxiv.org/abs/2503.15307). The instrument's slitless extraction problem involves overlapping spectral traces; a released error flag is not automatically a continuous contamination estimate. Before interpreting the constant spe_error_flag in the retained tile, verify the field's official semantics and bit encoding; keep missing values separate from zero and inspect whether continuous contamination or dispersion-specific products exist. Future validation should use multiple tiles/orientations, independent redshifts, line S/N and extraction-quality strata. A degenerate flag yields no clean/flagged inference; it is not proof that all spectra are uncontaminated. No new measurements here.

Primary-source records screened 2026-12-17; AI-assisted literature annotation. Not an exhaustive review.
