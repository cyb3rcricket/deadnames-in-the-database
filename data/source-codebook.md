# Data Source Codebook

This codebook defines every column in the repository's CSV files. Use UTF-8
text, ISO dates (`YYYY-MM-DD`), and stable IDs. Use the controlled missing-value
tokens below instead of guessing. CSV software must quote cells that contain a
comma, quotation mark, or line break. Some tables contain records while a table
that has not reached its workflow stage may remain header-only.

Recommended values are starting controls, not findings. If a controlled value
changes, update this codebook and explain material method changes in the
protocol revision history.

## Shared conventions

### Stable identifiers

- **Record IDs:** use sequential IDs such as `REC0001` for individual retrieved
  records. Do not recycle an ID.
- **Source IDs:** use sequential IDs such as `SRC0001` for unique sources after
  duplicate review. Do not recycle an ID.
- **Extraction IDs:** use sequential IDs such as `EXT0001` for evidence-table
  rows. Do not recycle an ID.
- **Claim IDs:** use sequential IDs such as `CLM0001` for distinct claims. Do
  not recycle an ID.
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
- `unknown`: the information cannot currently be determined from the available
  material.

Do not use a blank to imply zero, no consequence, or no evidence.

## `evidence-table.csv`

One row represents one source-claim pair from a human-approved included source.
Use another row when the same source supports a distinct claim that requires a
different evidence location, interpretation, or strength assessment.

| Column | Meaning | Allowed or recommended values |
| --- | --- | --- |
| `extraction_id` | Stable identifier for this source-claim extraction row. | `EXT0001` format. |
| `source_id` | Stable identifier linking all records for a source. | `SRC0001` format. |
| `claim_id` | Stable identifier for the distinct claim being assessed. | `CLM0001` format. |
| `claim_topic` | Short neutral label for the claim being assessed. | Free text; describe the claim rather than its presumed truth. |
| `citation` | Verified full citation in the project's chosen style. | Free text; verify against the original record. |
| `publication_year` | Year the version being reviewed was published. | Four digits; note online/print differences in notes. |
| `source_type` | Broad document category, separate from research method. | `journal_article`, `review_article`, `technical_standard`, `government_document`, `implementation_report`, `professional_guidance`, `commentary_editorial`, `other`. |
| `evidence_basis` | The basis on which this source supports this specific claim. | `participant_report`, `empirical_observation`, `professional_recommendation`, `professional_consensus`, `technical_requirement`, `regulatory_requirement`, `documented_implementation`, `review_synthesis`, or `commentary_reasoning`. Use separate extraction rows when materially different claims rely on different evidence bases. |
| `study_design` | Research method used by the source, when applicable. | `qualitative_interview`, `focus_group`, `survey`, `observational`, `mixed_methods`, `case_study`, `document_analysis`, `systematic_review`, `scoping_review`, `narrative_review`, `not_applicable`, `not_reported`; do not infer a design without support. Standards, government documents, guidance, and commentary may use `not_applicable`. |
| `population` | People, records, organizations, or systems studied. | Concise free text, including sample scope when reported. |
| `geographic_applicability` | Claim-level geographic basis and limits, distinct from the empirical location of a study or event. | `us_specific`: the claim is directly situated in, derived from, or explicitly applicable to the United States; `multinational_separable_us`: a multinational source supports the claim with clearly separable U.S.-specific material; `international_guidance_us_relevant`: international guidance or consensus is relevant to U.S. healthcare and that relevance is documented within the screened source, but the claim does not establish U.S. adoption, implementation, compliance, effectiveness, or outcomes; `unclear`: the screened source does not permit reliable classification. Applicability is not automatically empirical location, this field does not convert international guidance into U.S. empirical evidence, and a separate external source cannot confer applicability. |
| `healthcare_setting` | Context in which the evidence applies. | Examples: `primary_care`, `hospital`, `emergency`, `specialty_care`, `laboratory`, `pharmacy`, `payer`, `multi_setting`, `not_reported`. |
| `system_involved` | Product type, component, interface, or workflow examined. | Examples: `registration`, `EHR`, `patient_portal`, `laboratory`, `imaging`, `pharmacy`, `billing_claims`, `referral`, `patient_matching`, `health_information_exchange`, `multiple`, `not_reported`. Name a product only when the source does. |
| `failure_stage` | Most immediate documented point of failure. | One or more of `capture`, `storage`, `display`, `exchange`, `downstream_document`, `access_control`, `correction_synchronization`, `governance`, `unclear`, `not_applicable`, separated with semicolons. Use multiple stages only for genuinely distinct documented failures. A requirement without a documented failure may use `not_applicable`. |
| `safeguard_target_stage` | Lifecycle stage or stages that a recommendation, requirement, safeguard, or proposed solution is intended to protect or improve. | One or more of `capture`, `storage`, `display`, `exchange`, `downstream_document`, `access_control`, `correction_synchronization`, `governance`, `unclear`, `not_applicable`. Use multiple values only when one recommendation materially targets multiple stages; separate them with semicolons, remove duplicates, and list them in the lifecycle order shown. Use `unclear` rather than inferring a target. A substantive value may accompany `failure_stage=not_applicable`; do not infer that the targeted stage experienced a documented failure or that the safeguard was adopted, implemented, effective, or associated with outcomes. |
| `direct_evidence` | What the source directly reports and how it knows. | Concise free text that distinguishes data from author interpretation. |
| `author_conclusion` | What the source's authors conclude the evidence means. | Free text; do not present it as a directly measured result. |
| `researcher_inference` | Tommi's or an AI assistant's interpretation not stated by the source. | Free text; keep provisional and explain reasoning in notes when needed. |
| `unknowns` | Information the source does not provide or that could not be verified. | Free text or a controlled missing-value token. |
| `claims_not_supported` | Conclusions that would go beyond the source's design, sample, setting, methods, or scope. | Free text. |
| `reported_consequence` | Consequence directly documented by the source. | Free text; use `not_reported` rather than converting a proposed risk into a reported outcome. |
| `source_proposed_cause` | Cause stated or hypothesized by the source. | Free text; do not strengthen the source's wording. |
| `researcher_proposed_cause` | Cause proposed by the researcher or AI rather than the source. | Free text; label as inference and keep provisional. |
| `recommended_solution` | Safeguard or change proposed by the source. | Free text; do not imply tested effectiveness when not evaluated. |
| `evidence_strength` | Fit and strength of evidence for this extracted claim. | `high`, `moderate`, `low`, or `unclear`; this is claim-specific, not a prestige ranking. |
| `evidence_strength_rationale` | Short explanation for the evidence-strength rating. | Required free text for every rating. |
| `page_or_section` | Location supporting the extraction. | Page, section, paragraph, table, figure, or standard clause. |
| `human_verification_status` | Whether Tommi has checked this extraction against the original source. | `not_yet_assessed`, `pending`, or `verified`. AI-prepared extractions remain `not_yet_assessed` or `pending` until Tommi verifies them. |
| `human_verified_by` | Person who personally completed final claim-level verification. | Person name or consistent public initials. Required and nonempty when `human_verification_status` is `verified`; otherwise empty. |
| `human_verification_date` | Date final claim-level verification was completed. | ISO date in `YYYY-MM-DD` format. Required and nonempty when `human_verification_status` is `verified`; otherwise empty. |
| `researcher_notes` | Audit notes, applicability limits, conflicts, or follow-up. | Free text; label inference and uncertainty. |

When `human_verification_status` is `pending` or `not_yet_assessed`, both
`human_verified_by` and `human_verification_date` must remain empty. When the
status is `verified`, both provenance fields are required and must be recorded
simultaneously. Screening approval, full-text inclusion, candidate approval,
AI review, and extraction completion do not constitute final human
verification. Do not populate verifier metadata prospectively or infer it from
Git authorship.

## `screening-log.csv`

One row represents one retrieved record before deduplication. Every record gets
its own record ID. After duplicate review, records referring to the same unique
source share the retained source ID, and duplicate records point to the
retained record ID.

| Column | Meaning | Allowed or recommended values |
| --- | --- | --- |
| `record_id` | Stable identifier for the individual retrieved record. | `REC0001` format. |
| `source_id` | Stable identifier for the unique source after duplicate review. | `SRC0001` format; use `not_yet_assessed` until duplicate review is complete. |
| `title` | Title exactly enough to identify the record. | Verified text from the search export or source. |
| `database` | Database or website where the record was found. | Platform name; list additional origins in notes if merged. |
| `duplicate_status` | Whether the record duplicates another. | `unique`, `possible_duplicate`, `duplicate`, `not_checked`. |
| `duplicate_of_record_id` | Record ID retained when this row is a duplicate. | `REC0001`, or `not_applicable` when the row is not a duplicate. |
| `full_text_status` | Access or retrieval condition, separate from eligibility. | `not_checked`, `available`, `abstract_only`, `unavailable`, `retrieval_pending`. |
| `ai_title_abstract_recommendation` | Provisional AI screening recommendation. | `include`, `exclude`, `uncertain`, or `not_screened`. |
| `ai_recommendation_reason` | Brief explanation for the AI recommendation. | Free text; preserve contrary and uncertain evidence. |
| `ai_recommendation_criterion` | Protocol criterion applied to the AI recommendation. | Criterion number or concise criterion label. |
| `ai_information_needed` | Information still needed to resolve an AI recommendation. | Free text or `not_applicable`. |
| `ai_recommendation_confidence` | Confidence in the AI recommendation, with uncertainty kept visible. | `high`, `moderate`, `low`, `unclear`, or `not_yet_assessed`. |
| `human_title_abstract_decision` | Tommi's title-and-abstract screening decision. | `include`, `exclude`, `uncertain`, or `not_screened`. |
| `human_title_abstract_reason` | Tommi's reason for the first-stage decision. | Free text or `not_yet_assessed`. |
| `human_title_abstract_approved_by` | Person who made or approved the human title-and-abstract decision. | Consistent public name or initials; `not_yet_assessed` until approval. |
| `human_title_abstract_approval_date` | Date the human title-and-abstract decision was approved. | `YYYY-MM-DD` or `not_yet_assessed`. |
| `title_abstract_additional_review_needed` | Whether another reviewer should check the title-and-abstract decision. | `yes`, `no`, or `not_yet_assessed`. |
| `title_abstract_additional_review_reason` | Approved stage-specific reason an additional title-and-abstract review is needed. | Concise free text; `not_applicable` when the value above is `no`; `not_yet_assessed` when no exact reason has been approved. Do not infer it from general notes. |
| `ai_full_text_recommendation` | Provisional AI full-text screening recommendation. | `include`, `exclude`, `uncertain`, or `not_yet_assessed`. |
| `ai_full_text_reason` | Brief explanation for the provisional AI full-text recommendation. | Free text or `not_yet_assessed`; preserve contrary and uncertain evidence. |
| `ai_full_text_criterion` | Protocol criterion applied to the provisional AI full-text recommendation. | Criterion number, concise criterion label, or `not_yet_assessed`. |
| `ai_full_text_information_needed` | Information still needed to resolve a provisional AI full-text recommendation. | Free text, `not_applicable`, or `not_yet_assessed`. |
| `ai_full_text_confidence` | Confidence in the provisional AI full-text recommendation. | `high`, `moderate`, `low`, `unclear`, or `not_yet_assessed`. |
| `human_full_text_decision` | Tommi's full-text screening decision. | `include`, `exclude`, `uncertain`, or `not_reviewed`. Abstract-only records remain `uncertain` during the pilot. |
| `human_full_text_reason` | Tommi's reason for the full-text decision. | Free text or `not_yet_assessed`. |
| `human_full_text_approved_by` | Person who made or approved the human full-text decision. | Consistent public name or initials; `not_yet_assessed` until approval. |
| `human_full_text_approval_date` | Date the human full-text decision was approved. | `YYYY-MM-DD` or `not_yet_assessed`. |
| `full_text_additional_review_needed` | Whether another reviewer should check the human full-text decision. | `yes`, `no`, or `not_yet_assessed`. |
| `full_text_additional_review_reason` | Approved stage-specific reason an additional full-text review is needed. | Concise free text; `not_applicable` when the value above is `no`; `not_yet_assessed` when no exact reason has been approved. Do not infer it from general notes. |
| `contextual_retention_status` | Whether a source outside the formal evidence set is retained for a defined non-evidentiary role. | `not_yet_assessed`, `not_applicable`, `contextual_only`, `citation_tracing_only`, or `contextual_and_citation_tracing`. This status does not override the human full-text decision or authorize evidence extraction. |
| `notes` | Audit notes, uncertainty, changes, and follow-up. | Concise free text. |

## `search-results-register.csv`

One row represents one completed search. Planned searches do not belong in this
file until run.

| Column | Meaning | Allowed or recommended values |
| --- | --- | --- |
| `search_id` | Stable identifier for one run. | `S001` format. |
| `platform` | Database, website, platform, or search tool used. | Exact recognizable name. |
| `search_date` | Calendar date the search was run. | `YYYY-MM-DD`. |
| `exact_query` | Query copied exactly from the platform. | Quoted CSV text when it contains commas or quotation marks. |
| `filters` | Limits applied during the search. | Exact filters; use `none` if none. |
| `result_order` | Sort or result order used when the search was recorded and exported. | Exact recognizable platform label, or `not_reported_by_platform`. |
| `result_count` | Results displayed by the platform at that time. | Nonnegative integer or `not_reported_by_platform`; never estimate. |
| `export_format` | Format of the saved search export. | Exact recognizable format, or `no_export` with explanation in notes. |
| `export_filename` | Filename of the saved export. | A safe relative filename; use `no_export` with explanation in notes. |
| `notes` | Supplemental context not given its own column. | Free text; may record searcher, purpose, platform coverage, errors, unusual behavior, useful terms, duplicate overlap, strategy changes, and follow-up; link related search IDs. |
