# How AI Influences Critical Success Factors in Software Projects

A scoped systematic literature review, written for the seminar *Project Management for IT
Projects* at Universität Passau (September 2026). The paper is [`main.pdf`](main.pdf).

**Question:** how does the adoption of AI influence critical success factors and project success
in software development projects?

**Finding:** AI is not an independent success factor. It changes how well established factors
work: planning, schedule and cost management, risk and quality management, communication and
knowledge management. Whether that helps depends on data quality, governance, team skills,
explainability and human oversight. AI is most useful in structured, data-heavy work such as
forecasting, anomaly detection, resource allocation, coding support, documentation and testing.
It also brings risks: bias, opacity, security and IP exposure, overreliance, and weak stakeholder
trust. Evidence that links a specific AI tool to a measured project outcome is still thin.

## Method

- Six search strings run against the OpenAlex API on 6 September 2026, covering 2019–2026.
- 233 records found, 194 left after removing duplicates, 157 kept after title screening.
- 34 AI-focused studies synthesised, drawn from the retained records and from following their
  references (snowballing).
- Each AI application is mapped onto the 50 software-project success factors of
  Monserrat et al. (2025).

The paper states its limits: full-text eligibility was not checked for every retained record, and
the protocol strings alone retrieve only 2 of the 34 synthesised studies (Table 2 shows why).

## Reproduce the numbers

The committed CSVs are the search snapshot behind every figure in the paper. The scripts in
[`scripts/`](scripts/) re-run the search and recompute the PRISMA flow (PowerShell 5.1 or 7+,
no API key needed):

```powershell
.\scripts\02_compute_prisma.ps1     # recomputes Figure 1 from the CSVs, offline
.\scripts\01_run_search.ps1         # re-runs the search (overwrites the CSVs)
```

[`scripts/README.md`](scripts/README.md) explains each script, the screening codes, and the
limits of reproducing a search on a live index.

## Files

| File | Contents |
|---|---|
| `main.pdf` | The paper |
| `searchlog_raw.csv`, `searchlog_dedup.csv` | Search results before and after removing duplicate IDs |
| `screening_batch1-3.csv` | Title-screening decision and reason for every record |
| `scripts/` | Search, PRISMA and sensitivity-analysis scripts |

MIT licence.
