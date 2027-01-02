# Candidate Evidence Audit

Audit date: 2027-01-02

> These counts describe the current automated candidate inbox, not the complete literature and not clinically validated systems.

## Reconciled counts

- Raw candidate records: 108
- Unique candidate works: 106
- Identifier-verified works: 103
- Core candidates: 5
- Adjacent/borderline: 18
- Excluded after scope screening: 80
- Unverified identifiers: 3
- Future-year metadata flags: 0

## Rules

- DOI records are checked against Crossref; arXiv-only records are checked against the primary arXiv page.
- Core candidate status requires explicit title-level evidence of diagnostic embodiment.
- General robotic surgery, static diagnostic AI, reviews without an acquisition agent, and keyword collisions are excluded.
- Core candidate is a screening decision, not final inclusion; full-text loop verification remains required.

See `data/audited_candidates.csv` for every decision and reason.
