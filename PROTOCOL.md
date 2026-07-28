# Research Protocol

## Working title

*Deadnames in the Database: A Scoping Review and Sociotechnical Analysis of
Chosen-Name Failures in U.S. Healthcare Information Systems*

**Protocol status:** Draft 0.1, for review before evidence collection.

## Background

Healthcare organizations use connected systems for registration, clinical
documentation, patient communication, testing, medication, billing, insurance,
referrals, identity matching, and information exchange. A chosen name entered
in one component may not be preserved or used in another. The resulting use or
exposure of a legal, former, or historical name may have consequences for
transgender and gender-diverse patients.

This project begins with a working thesis: some instances of deadnaming in
healthcare may be information-system and workflow failures rather than solely
manners or training problems. The review will test and refine that thesis. It
will not assume that the failures, causes, consequences, or proposed safeguards
are already established.

## Main research question

How and where do U.S. healthcare information systems fail to capture, preserve,
display, exchange, or appropriately restrict transgender and gender-diverse
patients' chosen names, and what technical or organizational changes could
prevent those failures?

## Supporting questions

1. At what points in the healthcare information lifecycle do chosen-name
   failures occur?
2. Which systems and workflows are involved?
3. Which failures are caused by software design, data models, interoperability,
   organizational policy, staff practices, or combinations of these factors?
4. What privacy, psychological, administrative, access-related, or
   patient-safety consequences have been documented?
5. What standards, design recommendations, and organizational practices exist?
6. What gaps remain between technical standards and real-world implementation?

## Research method

This is a proposed **scoping review with a sociotechnical and
health-information-systems analysis**. A scoping review is appropriate for
mapping a broad, mixed body of evidence and identifying concepts and gaps.
Sociotechnical analysis examines how software, data, people, procedures,
organizations, and rules interact.

This starting protocol should be piloted and revised before a final search. Any
change that could affect the results will be dated and explained in the
revision history and search log.

## Population

The population of interest is transgender and gender-diverse people whose
chosen-name information is handled in U.S. healthcare settings. Sources may
also study staff, administrators, caregivers, or system designers when their
work directly concerns chosen-name handling for this population.

## Systems and workflows included

Potentially relevant systems and outputs include:

- registration and identity-management systems;
- electronic health records (EHRs) and clinical displays;
- patient portals, messaging, reminders, and waiting-room displays;
- wristbands, laboratory orders and labels, and imaging systems;
- pharmacy and e-prescribing systems;
- billing, insurance claims, and eligibility workflows;
- referrals, patient matching, interfaces, and health-information exchanges;
- reports, printed documents, data warehouses, and other downstream outputs;
- access controls, audit practices, correction workflows, and governance.

This list is intentionally broad and may be refined after pilot screening.

## Geographic scope

The initial scope is the United States. Multinational sources may be included
only when U.S.-specific evidence can be separated or when a technical standard
directly informs U.S. practice. The decision and usable portion must be noted.

## Date range

The initial publication range is **January 1, 2010, through the final search
date**. Earlier foundational sources may be included through citation tracing
when relevant and must be labeled as exceptions.

## Source types and evidence categories

Eligible source categories may include:

- empirical research;
- qualitative studies;
- quantitative studies;
- literature reviews;
- scoping or systematic reviews;
- technical standards;
- government publications;
- health-system implementation reports;
- professional guidance; and
- commentary or opinion.

Source type, study design, directness, methods, and limitations will be recorded.
Commentary, guidance, and standards can establish different things than
empirical studies and will not be treated as equally strong evidence.

## Inclusion criteria

A source may be included when it:

1. addresses transgender or gender-diverse people, or a data field or workflow
   explicitly intended to represent their chosen name;
2. concerns a U.S. healthcare system, setting, workflow, standard, or exchange;
3. describes a chosen-name requirement, implementation, failure, consequence,
   safeguard, or closely related name-data behavior;
4. falls within the date range or qualifies as a documented foundational
   exception;
5. provides enough accessible information to classify and extract responsibly;
   and
6. is available in English for this initial review.

Final criteria may be narrowed after the pilot and must then be documented.

## Exclusion criteria

A source may be excluded when it:

- concerns names or identity outside healthcare with no transferable,
  explicitly justified relevance;
- discusses only pronouns or gender markers without chosen-name information;
- provides no separable U.S. evidence or U.S.-relevant standard;
- is a duplicate or superseded version, unless version history matters;
- falls outside the date range without a foundational justification;
- cannot be assessed from an accessible full text or sufficiently detailed
  public record;
- consists of an unverified anecdote, unsupported accusation, promotional
  material without relevant implementation detail, or content whose provenance
  cannot be evaluated; or
- would require collecting or publishing private, identifiable patient data.

Exclusion does not mean a source is false or unimportant; it means the source
does not meet this review's stated scope.

## Search strategy

The search will begin with a pilot PubMed strategy and may expand to additional
bibliographic databases, government and standards websites, professional
organizations, citation indexes, and backward and forward citation tracing.
Search concepts may combine terms for:

1. transgender and gender-diverse populations;
2. chosen, preferred, used, affirmed, former, or legal names;
3. healthcare information systems, EHRs, portals, registration, records,
   interoperability, identity, or patient matching; and
4. implementation, error, disclosure, correction, workflow, or consequence.

Each search will be recorded verbatim in [SEARCH_LOG.md](SEARCH_LOG.md) and
`data/search-results-register.csv`, including platform, date, query, filters,
result count, and export details. Searches will not be reported from memory.
Pilot searches may change terminology and database selection. Such changes will
be logged rather than silently applied.

## Screening process

1. Import search results and assign stable source IDs.
2. identify and record duplicates without erasing the audit trail.
3. Screen titles and abstracts against the criteria.
4. Mark each record include, exclude, or uncertain, with a reason.
5. Retrieve and screen accessible full texts for retained records.
6. Record a full-text decision and exclusion reason when applicable.
7. Flag uncertain or difficult cases for another review when possible.

As a single-researcher project, initial screening may be performed by one
reviewer. A pilot sample should be checked with an advisor or qualified second
reviewer if one becomes available. Changes to decisions must remain visible in
the log.

## Evidence-extraction process

For each included source:

1. identify its source type, design, population, setting, and system;
2. record what the source directly reports, with page or section locations;
3. separate author conclusions from the researcher's inferences;
4. classify the failure stage, documented consequence, proposed cause, and
   recommended solution;
5. assess evidence strength in relation to the claim being made;
6. note limitations, uncertainty, and claims the source cannot support; and
7. enter comparable fields in `data/evidence-table.csv`.

Extraction should use the source-review and evidence-note templates. Brief
quotations must be exact, necessary, and located by page or section.

## Provisional failure categories

These categories are starting hypotheses, not final findings. A source may fit
more than one category, and the categories may be merged, split, renamed, or
rejected after pilot extraction.

1. **Capture failures:** a chosen name cannot be entered, is entered in the
   wrong field, or is not collected when appropriate.
2. **Storage failures:** data models, field limits, overwriting, or record
   structure fail to preserve the chosen name accurately.
3. **Display failures:** a user interface selects, labels, prioritizes, or
   exposes the wrong name for its context.
4. **Exchange failures:** interfaces, standards, messages, or receiving systems
   lose, transform, mis-map, or ignore chosen-name data.
5. **Downstream-document failures:** labels, orders, wristbands, reminders,
   prescriptions, bills, reports, or other outputs use the wrong name.
6. **Access-control failures:** legal or former names are visible to people or
   roles that do not need them for a legitimate purpose.
7. **Correction and synchronization failures:** corrections do not propagate,
   conflicts recur, or records cannot be reconciled reliably.
8. **Governance failures:** policy, ownership, training, procurement,
   configuration, auditing, accountability, or change management is missing or
   inconsistent.

## Planned analysis

The analysis will:

- map failures across the healthcare information lifecycle;
- compare systems, settings, workflows, and evidence types;
- distinguish directly documented events and consequences from proposed risks;
- examine interacting technical, organizational, and human causes;
- compare standards and recommendations with reported implementations;
- identify safeguards and the evidence supporting them; and
- describe evidence gaps without estimating prevalence when the data do not
  permit it.

Counts may describe the reviewed literature but will not be presented as rates
of real-world failure unless the underlying evidence supports that use.

## Ethics and privacy rules

The project will not collect or publish identifiable patient information,
solicit private medical stories, upload copyrighted journal PDFs, or claim
access to nonpublic systems. It will use respectful, community-informed
language while accurately describing historical source terminology. It will
mark uncertainty, avoid sensationalism and unsupported accusations, and will
not provide medical or legal advice. See
[docs/RESEARCH_ETHICS_AND_PRIVACY.md](docs/RESEARCH_ETHICS_AND_PRIVACY.md).

## Known limitations

Likely limitations include restricted access to proprietary configurations,
English-language screening, publication bias, changing standards, inconsistent
terminology, uneven reporting, differences among health systems, and the limits
of an independent review conducted primarily by one researcher. Isolated
reports cannot establish prevalence. Strong clinical, legal, or statistical
claims require appropriate expert review. See [docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## Protocol revision history

| Version | Date | Change | Reason |
| --- | --- | --- | --- |
| 0.1 | 2026-07-28 | Created the starting protocol. | Establish a reviewable plan before evidence collection. |

Future entries should state whether a change occurred before or after searches
or screening and what effect it may have on the review.
