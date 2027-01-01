# Euclid NISP Spectral-Contamination Reliability Audit

![Cover](docs/cover.png)

> **Curation:** `BUILD_FIRST` · Priority 9.4/10 · real public Euclid Q1 NISP products

## Research evidence and downloads


- [Download the machine-readable table profiles](evidence/table-profiles.json) for 3 archived tables. Open `table-evidence.html` from the checkout for the coverage chart.
- Start with [Line recovery](figures/line_recovery.json), [Field map](figures/field_map.json), [Low high contamination spectra](figures/low_high_contamination_spectra.json).
- [View Line recovery](figures/line_recovery.png).

To rebuild the table profiles after rebuilding the evidence inventory, run `python scripts/profile_evidence_tables.py` followed by `python scripts/render_table_profiles.py`.

[Open the evidence browser file](evidence.html) for 15 selected files, including [`line_recovery.json`](figures/line_recovery.json). Each file has a download link and SHA-256 digest. Serve this checkout with `python -m http.server` to view the static browser.

Rebuild the inventory and browser with `python scripts/evidence_catalog.py` and `python scripts/render_evidence_page.py`.

## Scientific question

How do released contamination indicators relate to continuum S/N, emission-line recovery and redshift reliability in selected NISP spectra?

## What this repository contributes

An external audit; not a decontamination, extraction or redshift pipeline.

## Key result — interpretation corrected 2027-01-02

**The previous contamination interpretation is withdrawn.** The official [Euclid Q1 SPE product description](https://euclid.esac.esa.int/dr/q1/dpdd/spedpd/dpcards/spe_spepfoutputcatalog.html) defines `SPE_ERROR_FLAG` as a processing-error flag, not a direct measurement of contamination. The [DR1 SPE product description](https://euclid.esac.esa.int/dr/dr1/dpdd/spedpd/dpcards/spe_spepfoutputcatalog.html) retains this interpretation and documents its error bits. A zero flag cannot establish an uncontaminated spectrum.

The previous repository analysis reported that all 6,000 sampled objects on Q1 tile 102160061 had zero values for this flag. That is a historical report of a degenerate **processing-error** split, not a measurement of contamination prevalence or its scientific impact. The linked `results/summary.json` and `results/warnings.json` were not retrievable through the repository file interface during this review; the count was not independently reproduced. Earlier synthetic injection-recovery results, even if reproduced, cannot establish the scientific meaning of an archive field.

### DR1-Foundation follow-up

The official [DR1-Foundation release documentation](https://euclid.esac.esa.int/dr/dr1/expsup/) and [IRSA archive](https://irsa.ipac.caltech.edu/data/Euclid/docs/overview_dr1.html) identify a substantially larger public release from 12 November 2026. Before testing contamination, locate and verify the actual SIR/extraction-product contamination diagnostic and its units from the release-specific data product description. Inspect field completeness and distributions on a predeclared multi-tile sample; if no defensible diagnostic is accessible, stop rather than substitute a processing-error flag. Compare line recovery or independent redshift agreement conditional on source brightness, grism and field; keep the comparison exploratory until validated with matched spectra and independent redshifts.

No new DR1 spectra were downloaded or analysed as part of this semantic correction. Existing dashboard labels and older reports may still reflect the withdrawn flag interpretation and must not be used as contamination evidence pending a pipeline-level correction.

## Reproducing this result

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
pytest -q
python scripts/run_analysis.py --demo
python scripts/make_figures.py --demo
```

The demo path above uses clearly-labelled synthetic data for a fast smoke test. Reproducing the historical processing-error flag count requires downloading the real archive products first (`python scripts/fetch_data.py --i-have-authorization`), then `python scripts/run_analysis.py` and `python scripts/make_figures.py` without `--demo`.

For the web dashboard:

```bash
cd web-react
npm install
npm run dev
```

## Research documentation

- `CURATION_STATUS.md`
- `docs/RESEARCH_BLUEPRINT.md`
- `docs/DATASET_PLAN.md`
- `docs/LITERATURE_SEEDS.md`
- `docs/VALIDATION_CONTRACT.md`
- `docs/FIGURE_AND_UI_SPEC.md`

## Reproducibility and FAIR practice

All real inputs require product IDs, retrieval times, checksums, source terms and deterministic selection manifests. Derived results record the software commit and configuration hash.

## Limitations

- An external audit prototype; no validated contamination diagnostic has yet been established.
- The historical single-tile result (102160061, reportedly 6,000 rows) concerns a processing-error flag; contamination inference is invalid. Independent reproduction is pending.
- Final literature metadata was checked against primary sources; see `docs/LITERATURE_SEEDS.md` for any items still marked `VERIFICATION_PENDING`.

## Author

Biswajit Jana

## Licence

BSD-3-Clause for original code. Mission/archive products retain their original terms.
