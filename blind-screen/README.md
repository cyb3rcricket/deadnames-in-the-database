# Blind independent AI re-screen (v1.1, Protocol 0.6)

On 2026-12-20, all 81 records in the cumulative screening set (S001's 70
plus S002's 11) were re-screened by an independent AI screen (Hermes /
GPT-6.1 Terra) that received only the screening packet and the protocol
criteria - no prior decisions, no screening log, no web access.

This is an independent **AI** screen. It is not a human second reviewer,
and it is not reported as one anywhere in this project.

## Contents

- `packet.md` - the exact packet screened (81 records, randomized order,
  criteria at the top, no decisions). SHA-256 in `packet.sha256`.
- `results.csv` - the screen's recommendation for every record, with
  reason, criterion, information needed, and confidence.
- `summary.md` - the screen's own run summary (18 include / 39 uncertain /
  24 exclude).
- `comparison.md` - script-generated comparison against the researcher's
  v1.0 title/abstract decisions: agreement 56/70 (80%).
- `disagreements-adjudicated.csv` - the 14 disagreements with the
  researcher's adjudication (all 14: original decision kept, 2026-12-20).
- `new-records-decisions.csv` - the screen's recommendations for the 11
  S002 records alongside the researcher's first decisions on them.
