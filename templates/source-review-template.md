# Source Review

Use this form only after Tommi has approved a human full-text decision of
`include`. Contextual retention or citation tracing does not authorize formal
evidence extraction. Create one source-level review per formally extracted
source and save it as `extraction/source-reviews/SRC####.md`. A source with
multiple extracted claims still receives only one source-review file. Complete
the form from the source itself. Distinguish direct reporting, author
conclusions, researcher interpretation, unknowns, and unsupported claims.
Brief quotations must be copied accurately and accompanied by a page number,
section heading, paragraph number, table, figure, or other usable location. Do
not paste long copyrighted passages. `SRC####`, `EXT####`, and `CLM####` are
neutral format placeholders, not assigned identifiers.

## Identification

- **Source ID:** <!-- SRC#### format; must match the filename. -->
- **Source-review topic:**
- **Full citation:**
- **DOI or stable link:**
- **Source type:** <!-- Use a codebook category. -->
- **Evidence bases represented:** <!-- Summarize the claim-level categories; exact values belong in the evidence table and linked evidence notes. -->
- **Claim-level evidence-strength overview:** <!-- Do not assign one source-wide rating. -->
- **Claim-level human-verification overview:** <!-- Do not treat source approval as verification of every extraction. -->

## Claim crosswalk

Add one row for every formal evidence-table row from this source. Pair each
extraction ID positionally with exactly one claim ID, list rows in ascending
numeric order, and make every ID and path agree exactly with the evidence table
and evidence-note filename. Do not substitute combined or semicolon-separated
ID lists for individual rows.

| Extraction ID | Claim ID | Short claim label | Evidence-note path |
| --- | --- | --- | --- |
| EXT#### | CLM#### |  | `extraction/evidence-notes/EXT####-CLM####.md` |

## Study or source details

- **Research question or stated purpose:**
- **Population:**
- **Geographic applicability (`geographic_applicability`):** <!-- `us_specific`, `multinational_separable_us`, `international_guidance_us_relevant`, or `unclear`. Classify this claim from the screened source itself. -->
- **Healthcare setting:**
- **System involved:**
- **Study design or document method:**

## Evidence

- **Main findings directly reported:**
- **Author conclusion:**
- **Researcher inference:**
- **Chosen-name issue:**
- **Failure stage:** <!-- capture, storage, display, exchange, downstream_document, access_control, correction_synchronization, governance, unclear, or not_applicable. -->
- **Reported consequence:**
- **Cause proposed by the source:**
- **Cause proposed by the researcher:**
- **Recommended solution:**
- **Safeguard target stage (`safeguard_target_stage`):** <!-- `capture`, `storage`, `display`, `exchange`, `downstream_document`, `access_control`, `correction_synchronization`, `governance`, `unclear`, or `not_applicable`. For multiple material targets, separate with semicolons, remove duplicates, and preserve lifecycle order. A target does not establish a documented failure, adoption, implementation, effectiveness, or outcomes. -->
- **Relevant page or section:**

## Unknowns and limits

- **Unknown or missing information:**
- **Question that would resolve it:**
- **Claims the source cannot support:**
- **Why those claims are not supported:**
- **Non-extracted contextual examples or limitations:** <!-- May be retained without an EXT ID, CLM ID, evidence-table row, or evidence-note file; contextual retention does not authorize formal extraction. -->

## Important quotations

> Add only a brief, exact quotation when necessary.

- **Location and context:**
- **Why the quotation is needed:**

## Assessment

- **Limitations stated by the source:**
- **Additional limitations or applicability concerns:**
- **How the source may be used:**
- **Researcher notes:**
