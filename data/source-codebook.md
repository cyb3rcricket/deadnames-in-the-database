# Data Source Codebook

This codebook defines every column in the repository's CSV files. The CSVs
currently contain headers only. Use UTF-8 text, ISO dates (`YYYY-MM-DD`), and
stable IDs. In free-text cells, write `not reported`, `not applicable`, or `not
yet assessed` instead of guessing. CSV software must quote cells that contain a
comma, quotation mark, or line break.

Recommended values are starting controls, not findings. If a controlled value
changes, update this codebook and explain material method changes in the
protocol revision history.

## Shared conventions

### Stable identifiers

- **Source IDs:** use sequential IDs such as `SRC0001`. Do not recycle an ID.
- **Search IDs:** use sequential IDs such as `S001`. A rerun gets a new ID.

### Decision values

- `include`
- `exclude`
- `uncertain`
- `not_screened` or `not_reviewed`, when that stage has not occurred

### Missing information

- `not_reported`: the assessed source does not state it.
- `not_applicable`: the field does not apply.
- `not_yet_assessed`: the researcher has not evaluated it yet.

Do not use a blank to imply zero, no consequence, or no evidence.

## `evidence-table.csv`

One row represents one included source or, if needed later, one clearly
identified report from a linked study. Document that choice consistently.

| Column | Meaning | Allowed or recommended values |
| --- | --- | --- |
| `source_id` | Stable identifier linking all records for a source. | `SRC0001` format. |
| `citation` | Verified full citation in the project's chosen style. | Free text; verify against the original record. |
| `publication_year` | Year the version being reviewed was published. | Four digits; note online/print differences in notes. |
| `source_type` | Broad evidence category. | `empirical_research`, `qualitative_study`, `quantitative_study`, `literature_review`, `scoping_review`, `systematic_review`, `technical_standard`, `government_publication`, `health_system_implementation_report`, `professional_guidance`, `commentary_opinion`, `other`. Select the most useful primary category and clarify overlaps in notes. |
| `study_design` | Specific method used by a study or document. | Examples: `interview`, `focus_group`, `survey`, `observational`, `mixed_methods`, `case_study`, `document_analysis`, `not_applicable`, `not_reported`; do not infer a design without support. |
| `population` | People, records, organizations, or systems studied. | Concise free text, including sample scope when reported. |
| `healthcare_setting` | Context in which the evidence applies. | Examples: `primary_care`, `hospital`, `emergency`, `specialty_care`, `laboratory`, `pharmacy`, `payer`, `multi_setting`, `not_reported`. |
| `system_involved` | Product type, component, interface, or workflow examined. | Examples: `registration`, `EHR`, `patient_portal`, `laboratory`, `imaging`, `pharmacy`, `billing_claims`, `referral`, `patient_matching`, `health_information_exchange`, `multiple`, `not_reported`. Name a product only when the source does. |
| `failure_stage` | Provisional point of failure. | One or more of `capture`, `storage`, `display`, `exchange`, `downstream_document`, `access_control`, `correction_synchronization`, `governance`, `unclear`, separated with semicolons. |
| `what_happened` | Neutral summary of the event, condition, or requirement described. | Free text; avoid causal language unless supported. |
| `direct_evidence` | What the source directly reports and how it knows. | Concise free text that distinguishes data from author interpretation. |
| `reported_consequence` | Consequence directly documented by the source. | Free text; use `none_reported` rather than converting a proposed risk into a reported outcome. |
| `proposed_cause` | Cause stated or hypothesized by the source or researcher. | Free text prefixed where useful with `source:` or `researcher_inference:`. |
| `recommended_solution` | Safeguard or change proposed by the source. | Free text; do not imply tested effectiveness when not evaluated. |
| `evidence_strength` | Fit and strength of evidence for the extracted claim. | `high`, `moderate`, `low`, or `unclear`, followed by a short rationale; this is claim-specific, not a prestige ranking. |
| `page_or_section` | Location supporting the extraction. | Page, section, paragraph, table, figure, or standard clause. |
| `inclusion_status` | Current review disposition. | `include`, `uncertain`, or `exclude`; excluded records ordinarily remain in the screening log rather than the evidence table. |
| `researcher_notes` | Audit notes, applicability limits, conflicts, or follow-up. | Free text; label inference and uncertainty. |

## `screening-log.csv`

One row represents one retrieved record before deduplication. Duplicate records
may point to the retained source ID in `notes`.

| Column | Meaning | Allowed or recommended values |
| --- | --- | --- |
| `source_id` | Stable identifier for the record or retained source. | `SRC0001` format. |
| `title` | Title exactly enough to identify the record. | Verified text from the search export or source. |
| `database` | Database or website where the record was found. | Platform name; list additional origins in notes if merged. |
| `duplicate_status` | Whether the record duplicates another. | `unique`, `possible_duplicate`, `duplicate`, `not_checked`. |
| `title_abstract_decision` | First-stage screening result. | `include`, `exclude`, `uncertain`, `not_screened`. |
| `full_text_decision` | Full-text screening result. | `include`, `exclude`, `uncertain`, `not_reviewed`, `full_text_unavailable`. |
| `exclusion_reason` | Primary protocol-based reason for exclusion. | Recommended values: `wrong_population`, `wrong_setting`, `wrong_geography`, `wrong_topic`, `wrong_source_type`, `outside_date_range`, `no_chosen_name_content`, `insufficient_information`, `duplicate`, `full_text_unavailable`, `other`; explain `other` in notes. |
| `reviewer` | Person who made the recorded decision. | Consistent public reviewer name or initials. |
| `review_date` | Date of the latest recorded decision. | `YYYY-MM-DD`. Preserve earlier decisions in notes or version history. |
| `notes` | Reasoning, uncertainty, duplicate link, or need for another reviewer. | Concise free text. |

## `search-results-register.csv`

One row represents one completed search. Planned searches do not belong in this
file until run.

| Column | Meaning | Allowed or recommended values |
| --- | --- | --- |
| `search_id` | Stable identifier for one run. | `S001` format. |
| `database` | Database, website, and platform searched. | Exact recognizable name. |
| `search_date` | Calendar date the search was run. | `YYYY-MM-DD`. |
| `exact_query` | Query copied exactly from the platform. | Quoted CSV text when it contains commas or quotation marks. |
| `filters` | Limits applied during the search. | Exact filters; use `none` if none. |
| `result_count` | Results displayed by the platform at that time. | Nonnegative integer or `not_reported_by_platform`; never estimate. |
| `export_filename` | Filename of the saved export and, when useful, its format. | A safe relative filename; use `no_export` with explanation in notes. |
| `notes` | Errors, platform behavior, strategy changes, and follow-up context. | Free text; link related search IDs. |
