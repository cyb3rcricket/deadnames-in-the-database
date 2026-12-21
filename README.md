# Deadnames in the Database

**Formal working title:** *Deadnames in the Database: A Scoping Review and
Sociotechnical Analysis of Chosen-Name Failures in U.S. Healthcare Information
Systems*

## About the project

This independent research project will examine how U.S. healthcare information
systems capture, store, display, exchange, and restrict access to transgender
and gender-diverse patients' chosen names. Its working thesis is that deadnaming
in healthcare can result not only from interpersonal conduct, but also from the
ways software, data, people, procedures, organizations, and rules interact.
That thesis is a question to be tested and refined, not a proven conclusion.

A chosen name may be recorded correctly in one place while a legal or former
name continues to appear in another system, screen, message, label, or document.
Such inconsistencies may affect dignity, privacy, trust, administration, access
to care, or patient safety. This project will distinguish documented
consequences from proposed or inferred ones.

## Main research question

> How and where do U.S. healthcare information systems fail to capture,
> preserve, display, exchange, or appropriately restrict transgender and
> gender-diverse patients' chosen names, and what technical or organizational
> changes could prevent those failures?

## Proposed method

The proposed method is a **scoping review with a sociotechnical and
health-information-systems analysis**. A scoping review maps the kinds of
evidence available, the concepts used, and the gaps that remain. Here,
*sociotechnical* means examining how software, data, people, procedures,
organizations, and rules work together.

The initial scope is the United States and material published from January 1,
2010, through the final search date. The five-source pilot applied that date
range without exceptions; possible pre-2010 foundational sources are deferred
until later citation tracing and protocol review.

Formal inclusion requires an explicit, extractable connection among
transgender or gender-diverse people, chosen-name or former-name handling, and
a healthcare information system, setting, document, standard, or workflow.
Formal evidence must also have a documented U.S. connection. Non-healthcare
material may be retained as background but will not be represented as included
review evidence.

Journal and review articles, standards, government documents, implementation
reports, professional guidance, and commentary or editorials will be identified
by broad document type. Research methods will be recorded separately.
Commentary may provide context but will not be presented as empirical findings.
See [PROTOCOL.md](PROTOCOL.md) for the complete Draft 0.5 methods.

The first pilot used one documented PubMed search and five nonduplicate,
full-text candidate sources selected in search-result order after
human-approved title-and-abstract screening. The candidates do not all have to
receive final inclusion after full-text review. The pilot is complete; its
methods lessons have been incorporated prospectively without changing its
screening decisions.

## Current status

**Version 1.1 is complete.** The protocol is at Draft 0.6. Two searches
have been run: S001 (PubMed, 2026-07-28) and S002 (Europe PMC,
2026-12-20).

Screening covers 81 records cumulatively. S002 returned 76 records, of
which 65 duplicated S001 records and 11 were new candidates. The new
candidates produced 3 include, 3 uncertain, and 5 exclude decisions at
title/abstract; full-text screening of the retained records added 2
included sources and 2 exclusions, and 2 records (REC0072, REC0076)
remain unresolved because their full texts are not freely available.
Under Protocol 0.6, all 81 records were also re-screened in a blind
independent AI screen that saw no prior decisions; it agreed with 56 of
the 70 v1.0 title/abstract decisions (80%), and the researcher
adjudicated all 14 disagreements, keeping every original decision. The
blind screen is an independent AI screen, not a second human reviewer.
Sixteen records remain unresolved in total: 15 paywalled (carried on an
open-access watch list) and REC0030, whose U.S. connection is documented
only in its affiliation block, which the protocol's source-bounded rule
does not accept.

Extraction is complete: 71 claim-level evidence rows across the 26 included
sources, and every row has been human-verified by the researcher
(verification completed 2026-12-20). The manuscript is complete for v1.1,
and the working analysis is in `docs/ANALYSIS.md`.

Known limitations, stated briefly: the 16 unresolved records mean the
included set is known to be incomplete; screening and verification were
done by a single researcher, with AI tools drafting recommendations and
extraction rows but making no decisions; and nothing in this review
estimates how often any failure occurs. The full limitations are in
[MANUSCRIPT.md](MANUSCRIPT.md).

## Version 1.0

Version 1.0 is a bounded single-database scoping snapshot: one PubMed search
(S001, 2026-07-28), screened and extracted in full under protocol Draft 0.5,
with every extracted claim verified by the researcher. It answers the main
research question only within those bounds, and its conclusions are stated
that way on purpose.

A future version would add searches of additional databases and other
sources, and would take up the 14 unresolved records if their full texts
are obtained. Until then, those records stay open in the screening log
rather than being decided from abstracts.

## Version 1.1

Version 1.1 (2026-12-20) adds a second search (S002, Europe PMC) under
protocol Draft 0.6, a blind independent AI re-screen of all 81 records as
a check on the v1.0 screening decisions, and 5 new evidence rows from 2
new included sources (26 sources, 71 rows in total). The v1.0
conclusions stand; the failure-stage pattern (display and capture best
documented) is strengthened. The S002 search files are in `references/`,
and the blind-screen packet, results, comparison, and adjudication
record are in `blind-screen/`. All 14 records open at v1.0 remain
open; the paywalled set now numbers 15 (the 13 from v1.0 plus REC0072
and REC0076), carried on an open-access watch list.

## Repository map

- `docs/` contains plain-language guidance, workflow, ethics, terminology, and
  limitations.
- `docs/ANALYSIS.md` contains the working analysis behind the manuscript:
  the failure taxonomy with its counts and counting method, consequences,
  standards-versus-implementation gaps, and the recommendation evidence map.
- `templates/` contains reusable forms for searching, screening, reviewing
  evidence, and drafting.
- `data/` contains structured CSV tables and their codebook. The search,
  screening, and evidence tables contain records; the evidence table contains
  71 human-verified claim-level extractions across the 26 included sources.
- `figures/` will contain original or properly licensed figures.
- `references/` records citation-management rules and may contain public
  reference materials.
- `PROTOCOL.md` defines the review plan (currently Draft 0.6).
- `SEARCH_LOG.md` and `data/search-results-register.csv` document each search's
  platform, date, exact query, filters, result order, result count, and export
  details when the search is conducted.
- `MANUSCRIPT.md` is the completed manuscript (v1.1).

The local `.codex/` directory contains private working context. It is ignored by
Git and is not part of the public project.

## Research and privacy boundaries

No private or identifiable patient information will be collected or published.
The repository will not solicit private medical stories. It must not contain
copyrighted journal PDFs, unsupported accusations, or claims of access to
nonpublic healthcare systems.

This project is independent research. It is not medical or legal advice, and it
does not substitute for clinical, legal, statistical, community, or
health-informatics expertise.

## License

Original written material, research tables, templates, and original figures in
this repository are licensed under the
[Creative Commons Attribution 4.0 International License](LICENSE).
The license applies only to original project material. It does not grant rights
to third-party articles, quotations, standards, trademarks, screenshots, or
source documents. Copyrighted journal PDFs must not be added. Executable
software added later may require a separate software license.

## Contributing

Suggestions and corrections are welcome under the safeguards in
[CONTRIBUTING.md](CONTRIBUTING.md). Material protocol changes should be reviewed
and recorded before the affected screening or evidence work begins.
