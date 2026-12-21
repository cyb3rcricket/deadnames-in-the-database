# Analysis — Deadnames in the Database (v1.1)

Prepared from 71 extracted claims (EXT0001–EXT0071), all human-verified by the researcher (verification completed 2026-12-20). Sections written for v1.0 were updated in place for v1.1 where counts changed; the v1.0 draft of this file carried a stale header describing 58 rows as pending verification, corrected here.

## 1. What this analysis is built on

- 71 claim-level evidence rows (EXT0001–EXT0071) across 26 included sources
  (the 24 v1.0 sources - SRC0001, SRC0002, SRC0007, SRC0009, SRC0012,
  SRC0014, SRC0018, SRC0019, SRC0022, SRC0026, SRC0027, SRC0028, SRC0032,
  SRC0033, SRC0035, SRC0036, SRC0037, SRC0045, SRC0047, SRC0048, SRC0055,
  SRC0058, SRC0059, SRC0062 - plus SRC0075 and SRC0077, added by S002).
- All 71 rows are human-verified by the researcher (the 8 pilot rows in
  August 2026; the remaining 58 v1.0 rows and the 5 v1.1 rows on
  2026-12-20). Every count below is a count of rows in the evidence table.
- Flow: 70 records retrieved (S001, PubMed, 2026-07-28) → title/abstract
  screening 19 include / 22 uncertain / 29 exclude → full-text decisions
  reached for 28 records (24 include, 3 exclude, 1 uncertain) → 14 records
  remain unresolved (13 never reached full-text review because no free full
  text was found; 1, REC0030, was read but its full-text decision stays
  uncertain on the U.S.-relevance rule).
- v1.1 flow: S002 (Europe PMC, 2026-12-20) returned 76 records → 65
  duplicates of S001 → 11 new candidates → title/abstract 3 include /
  3 uncertain / 5 exclude → full-text decisions for 4 records (2 include,
  2 exclude) → 2 records unresolved (paywalled: REC0072, REC0076).
  Cumulative: 81 records screened, 26 included sources, 71 rows. A blind
  independent AI re-screen of all 81 records agreed with 56 of the 70
  v1.0 title/abstract decisions (80%); the researcher adjudicated all 14
  disagreements and kept every original decision.
- Counts describe the reviewed literature. They are not rates of failure in
  U.S. healthcare, and nothing in this analysis converts them into rates.

## 2. Counting method

Stage counts use the table's `failure_stage` and `safeguard_target_stage`
fields. A row with multiple semicolon-separated stages is counted once under
each stage it lists (per-stage counting), so stage totals exceed the number
of rows that carry any stage. Rows coded `not_applicable` or `unclear` are
counted separately and never folded into a stage. All counts were computed
directly from `evidence-table-full-draft.csv`.

## 3. The included evidence at a glance

Rows by evidence basis (71 rows):

| Evidence basis | Rows |
| --- | ---: |
| Participant report | 38 |
| Professional recommendation | 8 |
| Documented implementation | 7 |
| Empirical observation | 9 |
| Professional consensus | 3 |
| Review synthesis | 3 |
| Commentary reasoning | 2 |
| Regulatory requirement | 1 |

Rows by system involved: EHR 25, multiple systems 12, registration 6,
patient portal 2, not reported 26. The 26 "not reported" rows are the single
largest system category, and they limit how far any systems claim can go:
much of the patient-experience literature reports that a wrong name was used
without identifying the system, field, or workflow that produced it.

Evidence strength as rated in the table: high 3 (all EXT0001–EXT0003, the
WPATH consensus recommendations, and "high" there means only that the source
directly states the recommendation), moderate 52, low 16.

## 4. Failure taxonomy

The protocol proposed eight provisional categories: capture, storage,
display, exchange, downstream documents, access control, correction and
synchronization, and governance. The extracted rows support five of them
with documented failures, leave two with no coded failure row, and add a
large residue the taxonomy cannot honestly classify.

### 4.1 Documented failure stages (per-stage counting, 71 rows)

| Failure stage | Stage assignments | Rows |
| --- | ---: | --- |
| Display | 14 | EXT0012, EXT0025*, EXT0026, EXT0038*, EXT0041*, EXT0044, EXT0047*, EXT0054, EXT0059, EXT0060*, EXT0063, EXT0068*, EXT0070, EXT0071 |
| Capture | 7 | EXT0007, EXT0038*, EXT0040, EXT0050, EXT0053, EXT0064, EXT0068* |
| Exchange | 3 | EXT0041*, EXT0047*, EXT0060* |
| Storage | 2 | EXT0025*, EXT0060* |
| Downstream document | 1 | EXT0048 |
| **Any specific stage** | **27 assignments across 20 rows** | |
| Unclear | 16 | stage not identifiable from the source |
| Not applicable | 35 | guidance, recommendations, methods, or positive-experience rows with no failure |

Rows marked * carry more than one stage and are counted under each.

### 4.2 What each supported stage actually contains

**Display (14 assignments) is the best-documented failure stage.** Its rows
are concrete and checkable: a chosen name shown in quotation marks beside the
legal name (EXT0012, commentary; EXT0059, a participant's room display;
EXT0063, specimen labels — three different facts from three different
sources, kept separate in §7), a former name carried on an armband and read
aloud at chemotherapy verification (EXT0026), a deadname called out in an ED
waiting room (EXT0054), wristband birth-name display and deadnaming
auto-texts (EXT0041), an insurance-record name used publicly in a dental
waiting area (EXT0044), and laboratory middleware that would not show the
preferred name to laboratory staff at all (EXT0060).

**Capture (6)** splits into two kinds: the field does not exist (no place to
enter a preferred name in a participant's record, EXT0007; ED intake forms
with no chosen-name field, EXT0053; only 18.1% of surveyed mental-health
intake forms offering a chosen/preferred name option, EXT0050; 32.1% of
gender specialists' forms offering chosen-name space, EXT0064), and the
field exists but the wrong value enters it (legal name entered into the EMR
and onto bracelets as the working name, EXT0038; check-in staff unable or
unwilling to find the preferred name, EXT0040).

**Exchange (3)** is thin and mostly rides with display: the same events
(EXT0041, EXT0047, EXT0060) involve a name moving to another channel
(auto-texts, a reminder call, middleware) and arriving wrong. No row
documents a standards-level interface failure (a message that drops or
mis-maps a name field between two named systems). The taxonomy's exchange
category survives, but the evidence for it is channel-level, not
interface-level.

**Storage (2)** is the weakest supported stage. EXT0025 (the EMR carried the
driver's-license name as the operative name through an entire treatment
course) and EXT0060 (downstream pathology systems may lack any place to
store a preferred name) are real, but two rows cannot carry a general claim
about data models. The stronger storage evidence in this review sits on the
safeguard side (§5), in design recommendations, not in documented failures.

**Downstream documents (1)** has exactly one coded row: x-rays labeled under
a participant's birth name (EXT0048). Wristbands, labels, and letters appear
inside display-coded rows (EXT0026, EXT0041, EXT0063), which suggests the
boundary between "display" and "downstream document" is doing less work
than the protocol expected. A future revision could merge them or re-code
the wristband/label rows; this draft does not re-code verified or pending
rows on its own authority.

### 4.3 Categories with no documented failure row

- **Access control: 0 failure rows.** No included source documents a former
  name being visible to a role that had no legitimate need for it, coded as
  such. Privacy harm is documented (EXT0054, EXT0027, EXT0056), but as
  display/exposure events, not as access-control findings. The category is
  not disproven; it is unpopulated by this search's included set.
- **Correction and synchronization: 0 failure rows.** Corrections failing to
  propagate is a plausible mechanism and appears as a safeguard target
  (EXT0002), and individual rows describe corrections being ignored in
  person (EXT0006, EXT0027) or a notified practice still using the birth
  name (EXT0047). None documents a correction entered in one system and lost
  in another. The category stays in the taxonomy as a gap, not a finding.
- **Governance: 0 failure rows.** Governance appears only as safeguard
  targets (EXT0004 training, EXT0062 staff training on where the legal name
  is required). No row codes a failure to governance, even where a reader
  might infer one. The extraction rules did not permit that inference, and
  this analysis does not add it.

### 4.4 The unclear residue is itself a finding

16 rows (24% of the table) are coded `failure_stage = unclear`, and they are
not extraction failures. They are participant reports of deadnaming or
misnaming where the source does not connect the event to a field, system, or
workflow: EXT0005, EXT0006, EXT0015, EXT0019, EXT0022, EXT0023, EXT0027,
EXT0030, EXT0031, EXT0032, EXT0033, EXT0034, EXT0037, EXT0043, EXT0057,
EXT0058. For the working thesis (that some deadnaming is a systems failure),
this cuts both ways and the analysis must say both: the systems-documented
subset (§4.2) is real and specific, and the larger patient-experience subset
cannot be attributed to systems at all on current evidence. Any version of
the conclusion that claims the review "shows deadnaming is a systems
problem" without that split would overstate the table.

## 5. Safeguard targets

Per-stage counting over `safeguard_target_stage` (47 assignments across 26
rows; 45 rows carry no safeguard):

| Safeguard stage | Assignments | Anchor rows |
| --- | ---: | --- |
| Capture | 20 | EXT0001, EXT0008, EXT0013, EXT0017, EXT0018, EXT0021, EXT0024, EXT0028, EXT0029, EXT0035, EXT0039, EXT0042, EXT0046, EXT0049, EXT0052, EXT0055, EXT0056, EXT0061, EXT0066, EXT0068 |
| Display | 13 | EXT0003, EXT0013, EXT0018, EXT0024, EXT0035, EXT0039, EXT0042, EXT0044, EXT0046, EXT0055, EXT0056, EXT0061, EXT0068 |
| Storage | 8 | EXT0001, EXT0024, EXT0029, EXT0036, EXT0039, EXT0049, EXT0055, EXT0061 |
| Exchange | 2 | EXT0036, EXT0046 |
| Governance | 2 | EXT0004, EXT0062 |
| Correction / synchronization | 1 | EXT0002 |
| Downstream document | 1 | EXT0036 |

The asymmetry with §4 is the pattern: safeguards concentrate at capture
(20) and display (13), which are also the two best-documented failure
stages. The literature's recommendations and its documented failures point
at the same two places. Storage safeguards (8) outnumber storage failures
(2) because design guidance (WPATH EXT0001, Deutsch EXT0036, the Iowa
implementation EXT0061) specifies back-end behavior that the failure
literature rarely observes directly.

## 6. Consequences

Only documented consequences are listed, each attributed to its rows.
35 of 66 rows report no consequence. Bundled consequences (name bundled
with pronouns, honorifics, or gender fields, so no name-only consequence
can be isolated) are labeled bundled.

**Privacy and disclosure (documented):**
- Waiting-room deadname calling experienced as being outed to everyone
  present, described as a privacy violation (EXT0054).
- Fear of being outed and of hostile reactions from others in the waiting
  area after repeated birth-name calling (EXT0027).
- Public use of a dead name on insurance records triggered anxiety; the
  clinic's workaround was private confirmation (EXT0044, bundled with
  pronouns in part).
- The inverse is also documented: a quiet front-desk confidentiality check
  and text-message call-in were experienced as protecting confidentiality
  (EXT0056).

**Psychological (documented, mostly participant-reported):**
- Frustration when corrections were ignored (EXT0006, bundled with
  honorifics).
- A child's confidence declining immediately on being called by her birth
  name at check-in; distress at supplying the birth name (EXT0040, EXT0041).
- Dread of chemotherapy appointments and being overheard and laughed about
  after repeated former-name use (EXT0026).
- Emotional distress from deadnaming (EXT0057, bundled with pronoun use;
  EXT0059, a quotation-mark display described as potentially more upsetting
  than the name's absence).
- Being pressed to disclose a dead name the participant had said she was
  not comfortable disclosing (EXT0058).
- Positive direction: routine name confirmation described as a positive
  experience (EXT0008, verified row); affirmed-name use linked by
  participants to whether they would keep seeing a provider (EXT0028);
  lowered baseline anxiety and willingness to schedule previously avoided
  visits in one affirming-care case at eight-month follow-up (EXT0045,
  single case, low strength).

**Administrative and access-related (documented):**
- Appointment pushback and cancellation after misnaming at an ENT referral,
  loss of contact from the office, and a new referral needed (EXT0031,
  single account, low strength).
- Combined deadnaming/misgendering experiences reported as barriers to care
  (EXT0022, combined measure only; EXT0030, no separable name-only
  quantification).
- Refusal of a preferred name during a hospitalization (EXT0023, low
  strength; longer-term consequences not reported).
- A near-miss in which an affirmed name was almost not used contributed to
  a transgender adolescent being misgendered in the ED (EXT0019; the source
  does not describe a name-specific consequence beyond that).

**Patient safety (documented narrowly; mostly proposed, not measured):**
- The transfusion-medicine row is a constraint, not a harm event: legal name
  is required as a patient identifier in transfusion, and the LIS lacked
  preferred-name storage (EXT0062). No included row documents a
  misidentification injury.
- Laboratory staff relying on a middleware display would not see the
  preferred name even when clinicians used it by phone (EXT0060) — a
  documented identification-context gap, with no documented downstream
  error.
- Specimen labels truncating a preferred name with an asterisk when space
  ran out (EXT0063) is a documented display limit; no labeling error is
  documented as resulting.

What is **not** in the table: any measured clinical outcome attributable to
name handling alone, any prevalence figure for any consequence, and any
name-only consequence separable from the bundled measures in EXT0006,
EXT0007, EXT0016, EXT0020, EXT0038, EXT0043, and EXT0057.

## 7. Contradictions and reliability findings inside the evidence

These are findings about the literature itself, and they are among the most
defensible results in the review:

1. **SRC0009's U.S. count does not reconcile.** The systematic review's text
   reports the United States as n = 23 of its 41 included studies; its own
   Appendix A country cells contain "USA" 26 times (EXT0010). Neither number
   is used anywhere in this analysis as an established count.
2. **SRC0009's chosen-name outcome statistics are miscited.** The review
   attributes Russell et al.'s chosen-name statistics (29% lower suicidal
   ideation, 56% lower suicidal behaviour) to a reference that is, in its
   own reference list, a different paper (EXT0011 and the SRC0009 source
   review). The statistics are not evidence in this review and appear
   nowhere in §6.
3. **SRC0012's Iowa figures are secondhand.** The commentary's
   implementation-effort figures report the same University of Iowa
   implementation described primarily in SRC0058 (EXT0014, rated low).
   SRC0058 is the primary account (EXT0060–EXT0063) and the only one this
   analysis relies on for that implementation.
4. **SRC0032's role figures were narrower than first reported.** The
   confirmed figures are clinical instructors 11.0% and providers/other
   professionals 21.9% for observed deadnaming (EXT0032); a nurse-specific
   figure that appeared at screening stage is not in the article text and is
   not asserted.
5. **Quotation marks are three different facts, not one.** A commentary
   argues quotation marks signal an unreal name (EXT0012); a participant
   reports a quoted room display as distressing (EXT0059); the primary
   implementation account documents quotation marks on specimen labels as a
   formatting solution, alongside asterisk truncation (EXT0063). Any
   synthesis that merges these into "quotation marks are stigmatizing" or
   "quotation marks are a formatting fix" would misstate at least two of
   the three sources.

## 8. Standards and guidance vs. implementation

**Guidance side.** WPATH's EMR Working Group recommendations (EXT0001–
EXT0003, verified, professional consensus): separate amendable preferred-name
field, record-preserving name change, workflow-timed notification when names
differ. Deutsch & Buchholz (EXT0035–EXT0036) turn that into front-end/back-end
design: preferred name to the banner, legal name and legal sex retained
back-end for billing, prescriptions, and lab labeling, with a mismatch alert.
Grutman's commentary (EXT0012–EXT0013) argues for the same field separation
and prominent display. Klein et al. (EXT0004, verified) contribute a
governance-level recommendation: staff training that explicitly includes
chosen-name use. The Gender Harmony "Name to Use" material enters this
review only as context through the excluded REC0005's screening note; it is
not included evidence and no claim below rests on it. Meaningful Use Stage 3
appears in-source in SRC0033's U.S. context; no included row extracts a
certification requirement as evidence.

**Implementation side.** The University of Iowa implementation (SRC0058,
EXT0060–EXT0063) is the one full implementation account: a custom EMR build,
substantial IT and training effort (EXT0061), and the discovery that
downstream pathology and transfusion systems lacked preferred-name storage
or display (EXT0060, EXT0062). Two quality-improvement implementations are
documented at smaller scale: the pediatric ED rooming-form and banner change
(EXT0018), which measured only pronoun documentation as an outcome, and the
pediatric health system SOGI rollout (EXT0042), which made the goes-by name
more prominent in the EMR and on wristbands and added portal pre-visit
documentation, while its headline affirmed-name/pronoun frequency outcome
barely moved (EXT0043, bundled).

**Gaps the evidence supports (and only those):**
- *Design guidance assumes a single system; implementations are
  multi-system.* Guidance describes field and banner behavior inside one
  EHR. The one full implementation account found the failure waiting
  downstream, in laboratory and transfusion systems the guidance does not
  address (EXT0060, EXT0062 vs. EXT0001–EXT0003, EXT0035).
- *Implementations rarely measure name-specific outcomes.* Of the three
  documented implementations, one measured a bundled outcome that did not
  move (EXT0043), one measured pronouns only (SRC0018, per its screening
  bound), and one reported effort and system limits rather than outcomes
  (EXT0061). There is no included implementation report with a name-specific
  before/after outcome.
- *Capture is recommended everywhere and present unevenly.* Intake-form
  studies find chosen-name fields on a minority of forms (18.1%, EXT0050;
  32.1%, EXT0064), while guidance treats the field as the basic requirement
  (EXT0001, EXT0035, EXT0052). Both form studies are document analyses of
  stated forms, not observations of completed care.

## 9. Recommendations, mapped to evidence

Each recommendation names its extraction IDs, its evidence basis, its
uncertainty, and who it is for. None is medical or legal advice.

1. **Provide a distinct, amendable chosen-name field, separate from the
   legal-name field, and route it to the banner/display by default.**
   Evidence: EXT0001 (consensus recommendation), EXT0013, EXT0035 (design
   recommendations), EXT0018 and EXT0042 (documented implementations),
   EXT0007 and EXT0053 (documented absence). For: EHR implementers, health
   system informatics teams. Uncertainty: no included source measures
   whether this changes outcomes; it is the most consistently recommended
   and twice-implemented design in the set, not a proven intervention.
2. **Retain legal name and legal sex in back-end fields for billing,
   prescriptions, and laboratory labeling, and do not let back-end values
   drive front-end display.** Evidence: EXT0036, EXT0062 (transfusion
   identifier constraint). For: informatics teams, laboratory leadership.
   Uncertainty: rests on one design source and one implementation account;
   local regulatory requirements vary and were not reviewed.
3. **Test downstream systems (laboratory, transfusion, labeling,
   messaging) for chosen-name storage and display before declaring an
   implementation complete.** Evidence: EXT0060, EXT0062, EXT0063,
   EXT0041 (auto-texts), EXT0048 (imaging labels). For: implementation
   teams, interface analysts. Uncertainty: one implementation account
   carries most of this; other systems may behave differently.
4. **Adopt a waiting-room and public-area practice that does not announce a
   legal or former name: call the chosen name, confirm privately when
   identity must be checked, and offer non-announced call-in options.**
   Evidence: EXT0054, EXT0027, EXT0047 (documented harm events), EXT0044
   (documented workaround), EXT0056 (documented protective practice),
   EXT0008 (routine confirmation as positive experience). For: clinic
   operations, registration and front-desk leadership. Uncertainty:
   participant-reported experiences, several single accounts; no comparative
   evaluation exists in the set.
5. **Include chosen-name handling explicitly in staff training, including
   what to do when systems disagree.** Evidence: EXT0004 (recommendation),
   EXT0032–EXT0034 (observed deadnaming by role-modeled staff), EXT0062
   (training on where legal name is required). For: education and
   compliance teams. Uncertainty: no included source evaluates a training
   intervention's effect on name use.
6. **When evaluating any chosen-name initiative, measure name-specific
   outcomes separately from pronouns.** Evidence: the negative examples are
   the evidence — EXT0043 (bundled outcome, uninformative about names),
   SRC0018 (pronoun-only outcome), EXT0022 and EXT0038 (combined measures).
   For: quality-improvement teams, researchers. Uncertainty: this is a
   methods recommendation drawn from this review's own extraction
   difficulties; it is directly supported by the pattern above.
7. **Verify secondary-source statistics against primary sources before
   citing them.** Evidence: EXT0010, EXT0011 (SRC0009's unreconciled count
   and miscited statistics), EXT0014 (secondhand implementation figures).
   For: researchers, guideline writers, anyone citing this literature.
   Uncertainty: low; these are documented internal inconsistencies, though
   they characterize one review, not the whole field.

## 10. Limitations (actual, replacing the anticipated list where they differ)

1. **Single-database search.** v1.0 is bounded to one PubMed search (S001,
   2026-07-28, 70 records). Sources indexed elsewhere, grey literature, and
   standards-body publications not surfaced by that search are absent by
   design, and the case-study framing must keep that boundary visible.
2. **14 records unresolved.** REC0003, REC0004, REC0006, REC0008, REC0010,
   REC0013, REC0024, REC0034, REC0040, REC0052, REC0063, REC0067, REC0068
   never reached full-text review because no free full text was found;
   REC0030 was read but remains uncertain at full text. Four of the
   paywalled records (REC0006, REC0008, REC0034, REC0040) had already passed
   title/abstract screening as includes, so the included set is known to be
   incomplete in a specific, named way.
3. **Single-researcher process with AI assistance.** Screening
   recommendations, full-text recommendations, and extraction drafts were
   AI-prepared; every screening decision and (for EXT0001–EXT0008) every
   verification is the researcher's. There was no independent second
   screener or extractor, so inter-rater checks do not exist.
4. **58 of 66 rows pending verification at draft time.** The taxonomy counts
   and patterns in §§4–5 are computed over the full draft table. If
   verification revises or removes pending rows, the counts move. The
   verified-only subset (8 rows, 3 sources) is too small to support the
   taxonomy on its own, which is precisely why this document is a draft.
5. **English-only sources**, per the protocol's scope; the anticipated
   limitation from planning held in practice.
6. **Secondary-source reliability.** SRC0009's internal inconsistencies
   (§7) limit what any review-of-reviews claim can rest on, and they were
   found only because extraction checked the review against its own
   appendix and reference list. Other secondary material may carry
   unchecked errors of the same kind.
7. **Anticipated limitations that held:** proprietary-system opacity (25
   rows cannot name the system involved), publication and reporting bias
   (unusual failures and well-resourced implementers are over-represented),
   changing standards and versions (sources span 2013–2026), inconsistent
   terminology across sources, and the standing rule that nothing here
   estimates prevalence.
8. **Bundling is pervasive.** A large share of participant-report rows
   bundle names with pronouns or honorifics. The extraction rules kept
   those claims bundled rather than splitting them, which is honest but
   means several sections of this analysis rest on fewer name-specific rows
   than the row count suggests.

## 11. Where the evidence was too thin to write more

- **Exchange as an interface problem:** no row documents a named interface
  dropping or mis-mapping a name field. The section is written at channel
  level only.
- **Access control and correction/synchronization as failure categories:**
  zero coded failure rows. They are reported as gaps, not findings.
- **Patient-safety consequences:** no documented misidentification injury;
  the safety content is constraints and identification-context gaps
  (EXT0060, EXT0062, EXT0063), and the analysis does not promote them into
  harms.
- **Effectiveness of any safeguard:** no included source evaluates a
  safeguard's effect on name-specific outcomes. All recommendations in §9
  are therefore framed as evidence-informed design and practice steps, not
  proven interventions.
