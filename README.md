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
See [PROTOCOL.md](PROTOCOL.md) for the complete Draft 0.4 methods.

The first pilot used one documented PubMed search and five nonduplicate,
full-text candidate sources selected in search-result order after
human-approved title-and-abstract screening. The candidates do not all have to
receive final inclusion after full-text review. The pilot is complete; its
methods lessons have been incorporated prospectively without changing its
screening decisions.

## Current status

The repository is in the **Draft 0.4 extraction stage**. Search S001 and the
five-source full-text screening pilot are complete. The protocol, screening
schema, templates, and workflow incorporate the pilot clarifications. Formal
evidence extraction has begun: four claim-level evidence rows from REC0001 /
SRC0001 and REC0002 / SRC0002 have been extracted. The three SRC0001 claims are
human-verified; EXT0004 / CLM0004 from SRC0002 remains pending human
verification. Screening and extraction of additional included records remain in
progress. All findings remain preliminary
until a numbered project release is published.

## Repository map

- `docs/` contains plain-language guidance, workflow, ethics, terminology, and
  limitations.
- `templates/` contains reusable forms for searching, screening, reviewing
  evidence, and drafting.
- `data/` contains structured CSV tables and their codebook. The search,
  screening, and evidence tables contain records; the evidence table currently
  includes three human-verified claim-level extractions from SRC0001 and one
  pending extraction from SRC0002.
- `figures/` will contain original or properly licensed figures.
- `references/` records citation-management rules and may contain public
  reference materials.
- `PROTOCOL.md` defines the proposed review plan.
- `SEARCH_LOG.md` and `data/search-results-register.csv` document each search's
  platform, date, exact query, filters, result order, result count, and export
  details when the search is conducted.
- `MANUSCRIPT.md` is a structured outline, not a completed paper.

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
