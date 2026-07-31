# Search Log

This file is the human-readable audit trail for literature and website searches.
Record searches when they are actually run. Do not reconstruct exact queries,
dates, filters, or counts from memory, and do not replace earlier entries when a
strategy changes.

The structured companion file is `data/search-results-register.csv`.

## Instructions

For every search:

1. Assign a unique sequential ID such as `S001`.
2. Name the database, website, platform, or search tool precisely in the
   `platform` field.
3. Use the calendar date on which the search was run.
4. Copy the exact query, including punctuation, field tags, and operators.
5. Record every filter or limit separately.
6. Record the result order or sort used.
7. Record the number of results displayed at that time.
8. State the export format and filename, or explain why there was no export.
9. Note errors, unusual platform behavior, deduplication implications, and
   potentially useful terminology.
10. List follow-up searches without presenting them as completed.
11. Explain changes from the previous strategy and why they were made.

If a search is rerun, create a new entry and link it to the earlier search ID.
Website searches that do not expose a stable result count should say
`not_reported_by_platform`, not estimate a number.

## Reusable search entry

Copy this section for each completed search. Delete the instructional text in
angle brackets only after replacing it with observed information.

### Search `<ID>`

- **Platform:** `<database, website, platform, or search tool>`
- **Search date:** `<YYYY-MM-DD>`
- **Exact query:**

  ```text
  <paste the complete query exactly>
  ```

- **Filters:** `<all filters or limits, or "none">`
- **Result order:** `<platform label, or not_reported_by_platform>`
- **Result count:** `<observed count>`
- **Export format:** `<format, or no_export with reason in notes>`
- **Export filename:** `<local filename, or no_export with reason in notes>`
- **Notes:** `<coverage, errors, terminology, or other observations>`
- **Follow-up searches:** `<planned searches; clearly mark as not yet run>`
- **Strategy changes:** `<what changed, compared with which search, and why>`

## Completed searches

### Search `S001`

- **Approval status:** Approved before execution.
- **Approved by:** Tommi
- **Approval date:** 2026-07-28
- **Platform:** PubMed
- **Execution date:** 2026-07-28
- **Purpose:** Identify candidates for the five-source protocol and workflow
  pilot.
- **Exact query:**

  ```text
  (
    "Transgender Persons"[MeSH Terms]
    OR "Gender-Nonconforming Persons"[MeSH Terms]
    OR transgender*[Title/Abstract]
    OR transsexual*[Title/Abstract]
    OR "gender diverse"[Title/Abstract]
    OR "gender-diverse"[Title/Abstract]
    OR "gender minority"[Title/Abstract]
    OR "gender minorities"[Title/Abstract]
    OR nonbinary[Title/Abstract]
    OR "non-binary"[Title/Abstract]
    OR "gender nonconforming"[Title/Abstract]
    OR "gender non-conforming"[Title/Abstract]
    OR transfeminine[Title/Abstract]
    OR transmasculine[Title/Abstract]
    OR "trans feminine"[Title/Abstract]
    OR "trans masculine"[Title/Abstract]
    OR "trans person"[Title/Abstract]
    OR "trans people"[Title/Abstract]
    OR "trans patient"[Title/Abstract]
    OR "trans patients"[Title/Abstract]
    OR TGD[Title/Abstract]
  )
  AND
  (
    "chosen name"[Title/Abstract]
    OR "chosen names"[Title/Abstract]
    OR "preferred name"[Title/Abstract]
    OR "preferred names"[Title/Abstract]
    OR "affirmed name"[Title/Abstract]
    OR "affirmed names"[Title/Abstract]
    OR "used name"[Title/Abstract]
    OR "used names"[Title/Abstract]
    OR "name to use"[Title/Abstract]
    OR "names to use"[Title/Abstract]
    OR "former name"[Title/Abstract]
    OR "former names"[Title/Abstract]
    OR "historical name"[Title/Abstract]
    OR "historical names"[Title/Abstract]
    OR "legal name"[Title/Abstract]
    OR "legal names"[Title/Abstract]
    OR "birth name"[Title/Abstract]
    OR "birth names"[Title/Abstract]
    OR deadnam*[Title/Abstract]
  )
  AND
  (
    "Electronic Health Records"[MeSH Terms]
    OR "Medical Records Systems, Computerized"[MeSH Terms]
    OR "Health Information Exchange"[MeSH Terms]
    OR "Health Services for Transgender Persons"[MeSH Terms]
    OR "electronic health record"[Title/Abstract]
    OR "electronic health records"[Title/Abstract]
    OR "electronic medical record"[Title/Abstract]
    OR "electronic medical records"[Title/Abstract]
    OR EHR[Title/Abstract]
    OR EHRs[Title/Abstract]
    OR EMR[Title/Abstract]
    OR EMRs[Title/Abstract]
    OR "medical record"[Title/Abstract]
    OR "medical records"[Title/Abstract]
    OR "health record"[Title/Abstract]
    OR "health records"[Title/Abstract]
    OR "patient portal"[Title/Abstract]
    OR "patient portals"[Title/Abstract]
    OR "health information system"[Title/Abstract]
    OR "health information systems"[Title/Abstract]
    OR "clinical information system"[Title/Abstract]
    OR "clinical information systems"[Title/Abstract]
    OR "health information exchange"[Title/Abstract]
    OR "health information exchanges"[Title/Abstract]
    OR interoperab*[Title/Abstract]
    OR registration[Title/Abstract]
    OR "patient registration"[Title/Abstract]
    OR "patient matching"[Title/Abstract]
    OR "identity management"[Title/Abstract]
    OR "clinical workflow"[Title/Abstract]
    OR "clinical workflows"[Title/Abstract]
    OR "healthcare workflow"[Title/Abstract]
    OR "healthcare workflows"[Title/Abstract]
    OR "health care workflow"[Title/Abstract]
    OR "health care workflows"[Title/Abstract]
    OR "intake form"[Title/Abstract]
    OR "intake forms"[Title/Abstract]
    OR wristband*[Title/Abstract]
    OR healthcare[Title/Abstract]
    OR "health care"[Title/Abstract]
    OR clinic*[Title/Abstract]
    OR hospital*[Title/Abstract]
  )
  AND 2010/01/01:2026/07/28[dp]
  AND english[la]
  ```

- **Filters:** None in the PubMed sidebar. The publication-date and English
  language limits were embedded in the exact query. No full-text, article-type,
  species, sex, age, or other filters were applied.
- **U.S. relevance:** Do not apply a geographic search filter. Assess the
  protocol's U.S.-relevance rule during screening because a PubMed record may
  not expose geographic applicability reliably in searchable metadata.
- **Result order:** Best Match.
- **Observed result count:** 70
- **Export method used:** **Send to**, then **Citation Manager**, then **All
  results**, then **Create file**.
- **Export format:** PubMed citation-manager file (`.nbib`).
- **Approved export filename:** `references/S001-pubmed-2026-07-28.nbib`
- **Export status:** PubMed downloaded all 70 records to a browser-generated
  `.nbib` file. Before the repository copy was created, a privacy-sanitization
  step removed all 477 `AD` author-affiliation fields and their continuation
  lines. It also removed three other fields containing five publisher contact
  email addresses. The sanitized derivative retains all 70 PMID records in
  their exported order and contains no remaining affiliation fields, email
  addresses, phone or fax numbers near contact labels, or detected street
  addresses.
- **Sanitized export SHA-256:**
  `d4f461832cdfeab65c1e719cefc2983e806c6402c3aac0e4d6b551df0f33e859`
- **PubMed warning:** PubMed reported that these quoted phrases were not found
  in its phrase index: `"affirmed names"`, `"name to use"`, `"names to use"`,
  `"legal names"`, and `"birth names"`. The query was not changed.
- **Automatic term mapping:** The submitted search box retained the approved
  explicit field tags. PubMed displayed no separate automatic-term-mapping
  warning.
- **Search-results register:** Completed in
  `data/search-results-register.csv`.
- **Selection after export:** Preserve search-result order. After deduplication
  and human-approved title-and-abstract screening, select the first five
  nonduplicate, potentially eligible records with accessible full text.
- **Screening status at execution:** No title, abstract, full-text, eligibility,
  or evidence screening was performed when S001 was executed and exported.
  Later screening and full-text availability checks are recorded in
  `data/screening-log.csv`.

#### Five-source pilot candidate selection — 2026-07-29

Following the five-source pilot sampling rule in `PROTOCOL.md`, candidates were
selected mechanically in original S001 PubMed Best Match order. Each was a
unique source, had Tommi's human-approved title-and-abstract decision of
`include`, appeared potentially eligible, and had complete lawful full text
available:

1. `REC0001` / `SRC0001`
2. `REC0002` / `SRC0002`
3. `REC0005` / `SRC0005`
4. `REC0007` / `SRC0007`
5. `REC0009` / `SRC0009`

These are full-text screening candidates, not finally included review sources.
Selection was mechanical and was not based on whether a source supports the
working thesis.

`REC0006` / `SRC0006` and `REC0008` / `SRC0008` were bypassed only because
their `full_text_status` was `abstract_only` and complete lawful full text was
not confirmed. Both remain retained human-approved title-and-abstract
candidates; neither was excluded.

No full-text screening or evidence extraction had occurred at the time of
selection.

#### Post-pilot methods clarification — 2026-07-31

The completed five-source full-text screening pilot informed the Draft 0.3
protocol clarifications and the related screening-log, evidence-table,
codebook, template, and workflow changes. Search S001 was not rerun, altered,
or reinterpreted, and its query, filters, result order, result count, export,
and execution history remain unchanged. The five pilot screening decisions
were not changed.

The Draft 0.3 changes are prospective controls for evidence extraction and for
screening the remaining S001 records. They clarify the minimum name-handling
threshold, require source-bounded U.S. relevance and name-specific attribution,
define secondary-source and evidence-type limits, and improve stage-specific
screening audit fields.
