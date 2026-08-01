# Research Workflow

The project will move through a chain of connected steps:

```text
research question
→ protocol
→ search
→ duplicate removal
→ title and abstract screening
→ full-text screening
→ evidence extraction
→ pattern analysis
→ manuscript drafting
→ review and corrections
→ numbered release
```

Each step leaves a record that makes the next step easier to check.

## 1. Research question

Start with a question that is specific enough to guide the work but open enough
for the evidence to change the answer. Keep the working thesis provisional.

**Output:** the main and supporting questions in `PROTOCOL.md`.

## 2. Protocol

Decide the scope, source types, inclusion and exclusion rules, search plan,
screening method, extraction fields, and analysis before collecting the full
evidence set. Pilot testing may reveal needed changes; record them openly.

**Output:** a reviewed protocol and dated revision history.

## 3. Search

Test a small search first. When a search is run, copy its exact query, date,
filters, result order, result count, and export details immediately. Never
invent or reconstruct a completed search.

**Output:** entries in `SEARCH_LOG.md` and the search-results register.

## 4. Duplicate removal

The same source may appear in several databases. Give each retrieved record a
stable record ID such as `REC0001`. After duplicate review, give each unique
source a stable source ID such as `SRC0001`. Link duplicate records to the
retained record and preserve enough information to see what happened. Do not
quietly delete the audit trail.

**Output:** duplicate status in the screening log.

## 5. Title and abstract screening

Compare each title and abstract with the protocol criteria. Keep an AI
recommendation separate from Tommi's human decision. An AI recommendation must
identify the applicable criterion, reason, information still needed, and
confidence. Tommi must approve a decision before it is official. Flag hard
decisions for another review when possible. A passing courtesy mention does not
qualify without a distinct, attributable name-handling proposition. Do not
transfer findings about pronouns, gender markers, honorifics, general
misgendering, or broader discrimination to name handling unless the source
explicitly makes that connection.

**Output:** first-stage decisions in the screening log.

## 6. Full-text screening

Record full-text access status separately from the screening decision. Read
accessible full texts for the records retained, apply the same criteria, and
give a specific reason for each exclusion. An abstract-only record remains
`uncertain` during the pilot and cannot receive final inclusion. A full-text
exclusion is a scope decision, not a statement that a source is untrue or
unimportant. Keep provisional AI full-text recommendations separate from
Tommi's human decisions and record the applicable criterion, reason,
information needed, and confidence. The qualifying U.S. connection must be
documented within the source being screened; another document may identify a
new candidate but cannot confer eligibility. Every stage-specific additional-
review `yes` must have its own approved reason. Use `not_yet_assessed` when no
such reason has been approved.

**Output:** final screening decisions and exclusion reasons.

## 7. Evidence extraction

Use the templates and evidence table to record comparable information. Each
evidence-table row represents one source-claim pair with its own extraction and
claim IDs. Include page or section locations. Keep direct reporting, author
conclusions, researcher inference, unknowns, and unsupported claims separate.
Every evidence-strength rating requires a short rationale. Do not begin a
source review or evidence extraction until Tommi has approved a human full-text
decision of `include`.

Create one source-level review for each formally extracted source. Store it at
`extraction/source-reviews/SRC####.md`, using the source ID as the filename. A
source with multiple extracted claims still receives only one source-review
file. Its claim crosswalk must contain one row for every formal evidence-table
row from that source, pairing one extraction ID with one claim ID in ascending
numeric order. Each pair and evidence-note path must agree exactly with the
evidence table and the corresponding filename. Do not use combined or
semicolon-separated ID lists instead of crosswalk rows.

Create one claim-specific evidence note for every evidence-table row and
source-claim extraction pair. Store it at
`extraction/evidence-notes/EXT####-CLM####.md`; the filename, single extraction
ID, and single claim ID must match one another and the evidence table exactly.
Materially distinct propositions or evidence bases require separate evidence
notes. `SRC####`, `EXT####`, and `CLM####` are neutral format placeholders and
are not assigned identifiers.

Final human verification occurs at the claim level and is distinct from
screening approval and source-level review. A human must review the completed
evidence-table row and its matching evidence note against the source. Upon
approval, change `human_verification_status` from `pending` to `verified` and
record `human_verified_by` and `human_verification_date` simultaneously. The
CSV row and evidence note must agree exactly. If a verified record is later
revised in a way that materially affects the claim or evidence assessment,
return `human_verification_status` to `pending` and clear both provenance fields
until the revised record is verified again. Screening approval, full-text
inclusion, candidate approval, AI review, and extraction completion do not
substitute for this final claim-level verification.

A source review may retain a non-extracted contextual example or limitation
without giving it an extraction ID, claim ID, evidence-table row, or evidence
note. This convention does not authorize Candidate D from REC0001 for formal
extraction.

Record the evidence basis for each claim. A recommendation does not establish
adoption, implementation, effectiveness, or outcomes; a technical or regulatory
requirement does not establish compliance; a documented implementation does
not establish effectiveness unless evaluated; qualitative reports do not
establish prevalence; and review synthesis is secondary evidence.

For every claim, record `geographic_applicability` as `us_specific`,
`multinational_separable_us`, `international_guidance_us_relevant`, or
`unclear`, and justify it from the screened source itself. This is a claim-level
classification: it must preserve the boundary between U.S.-specific evidence,
separable U.S. material in a multinational source, and international guidance
whose U.S. relevance is documented but that does not establish U.S. adoption,
implementation, compliance, effectiveness, or outcomes. Use `unclear` instead
of relying on an external source or researcher inference to supply the claim's
geographic basis.

Record `failure_stage` where a documented failure occurred and
`safeguard_target_stage` where a recommendation, requirement, safeguard, or
proposed solution is explicitly intended to operate. Use `capture`, `storage`,
`display`, `exchange`, `downstream_document`, `access_control`,
`correction_synchronization`, `governance`, `unclear`, or `not_applicable`. A
recommendation can have `failure_stage=not_applicable` and a substantive
safeguard target. Use multiple target stages only when one recommendation
materially addresses each stage; separate them with semicolons, remove
duplicates, and preserve lifecycle order. A target-stage classification does
not show that a documented failure occurred at that stage or that the safeguard
was adopted, implemented, effective, or associated with outcomes.

Neither field authorizes claims about adoption, implementation, compliance,
effectiveness, prevalence, or outcomes.

Use a review for its methods, scope, source mapping, authors' synthesis,
recommendations, and stated evidence gaps. Verify the underlying source before
using a specific quantitative, causal, implementation, outcome, or U.S.-
specific claim. Screen an underlying source separately when it will materially
support a formal claim or requires direct appraisal. Do not use untraceable or
miscited results as established evidence, and do not characterize a
multinational synthesis as U.S. evidence merely because some included sources
are American.

**Output:** source reviews, evidence notes, and populated evidence-table rows.

## 8. Pattern analysis

Group failures, systems, causes, consequences, and safeguards. Compare patterns
across settings and evidence types. Test the provisional categories and retain
contrary or limiting evidence. Do not treat numbers of articles as real-world
prevalence.

**Output:** documented analytical notes and revised categories.

## 9. Manuscript drafting

Build claims from the evidence table and checked source notes. For each section,
state the main claim, supporting and limiting evidence, citations, confidence,
and unanswered questions.

**Output:** a traceable draft in `MANUSCRIPT.md`.

## 10. Review and corrections

Check citations, quotations, tables, terminology, privacy, licensing, logic, and
the match between claims and evidence. Seek community, informatics, research,
clinical, legal, or statistical review where relevant and available. Record
important corrections.

**Output:** a corrected draft and documented limitations.

## 11. Numbered release

Only after review, create a clearly numbered version. Describe what the release
contains and what remains preliminary. Later corrections should produce a new
version rather than erasing history.

**Output:** a public release such as `v0.1.0` when the repository is ready.

## A manageable first pilot

Before a full review, test the protocol with one PubMed search and five
full-text candidate sources. Select them in search-result order from records
that receive a human-approved `include` title-and-abstract decision, appear
potentially eligible, have accessible full text, and are not duplicates. They
do not all have to receive final inclusion after full-text screening. Use the
templates, look for confusing fields, and revise the process. A small pilot is
a quality check, not the final evidence base, and sources must not be selected
because they support the working thesis.
