# Deadnames in the Database: A Scoping Review and Sociotechnical Analysis of Chosen-Name Failures in U.S. Healthcare Information Systems

Status: Version 1.1. Two searches: S001 (PubMed, 2026-07-28) and S002 (Europe PMC, 2026-12-20); protocol Draft 0.6. All 71 extracted claims human-verified by the researcher on 2026-12-20.

## Abstract

**Background.** A patient's chosen name can be recorded correctly in one
place and still appear wrong in another system, screen, label, or message.
This review asked how and where U.S. healthcare information systems fail to
capture, preserve, display, exchange, or appropriately restrict transgender
and gender-diverse patients' chosen names, and what changes could prevent
those failures.

**Methods.** Scoping review built on two searches: S001 (PubMed,
2026-07-28), returning 70 records, and S002 (Europe PMC, 2026-12-20),
which added 11 new records, for 81 records screened cumulatively.
Screening and extraction followed a pre-written protocol (Draft 0.5 for
v1.0; Draft 0.6 for the v1.1 update, which added the second search and a
blind independent AI re-screen of all 81 records as a check on the v1.0
screening decisions). AI tools drafted screening recommendations and
extraction rows; the researcher made every screening decision and
verified every extracted claim. Claim-level human verification of all
71 rows was completed on 2026-12-20.

**Results.** Across both searches, 26 sources were included and 71
claim-level evidence rows extracted, all of them human-verified by the
researcher. Documented failures
concentrate at display (14 stage assignments) and capture (7); exchange,
storage, and downstream-document failures are documented in few rows; no
included source documents an access-control or correction-synchronization
failure as such; and 16 rows report deadnaming without identifying the
system or workflow responsible.

**Conclusions.** Within this bounded set, the best-supported statement is
narrow: chosen-name failures are documented most concretely where names are
captured and where they are displayed, guidance and implementations agree
on a small set of design responses, and the literature rarely measures
name-specific outcomes. Nothing in this review estimates how often these
failures occur.

## Introduction

A chosen name may be recorded correctly in one place while a legal or
former name continues to appear in another system, screen, message, label,
or document. When that happens, the failure is easy to describe as a
person's mistake. The working thesis of this project is narrower and
testable: some instances of deadnaming in healthcare may be
information-system and workflow failures, produced by how software, data,
people, procedures, organizations, and rules interact, rather than solely
by interpersonal conduct. That thesis is a question this review set out to
test and refine, not a conclusion it assumed.

The main research question is: how and where do U.S. healthcare information
systems fail to capture, preserve, display, exchange, or appropriately
restrict transgender and gender-diverse patients' chosen names, and what
technical or organizational changes could prevent those failures?
Supporting questions ask where in the information lifecycle failures occur,
which systems and workflows are involved, what causes are documented, what
consequences have been documented, what standards and practices exist, and
what gaps remain between standards and implementation.

A scoping review is the appropriate method for this question at this
stage. The evidence is mixed in kind (patient-experience studies,
professional guidance, implementation reports, document analyses, one
systematic review) and the first task is to map what kinds of evidence
exist, what they can and cannot support, and where the gaps are, rather
than to estimate an effect.

## Background

Healthcare identity data moves. A name given at registration can be stored
in an electronic health record, shown on a banner, printed on a wristband
or a specimen label, sent to a laboratory system, used in a reminder text,
and read aloud in a waiting room. Each of those steps is a separate place
where the name a patient uses can be preserved, replaced, truncated, or
exposed. At the same time, some workflows have legitimate reasons to use a
legal name: billing, prescriptions, laboratory labeling, and transfusion
identification all appear in the included evidence as contexts where the
legal name is required or retained (EXT0036, EXT0062). The design problem
is therefore not "use one name everywhere." It is which name each context
should use, and what happens when systems cannot hold both names and route
each to the right place.

Prior framings of this issue have often treated wrong-name use as a matter
of staff attitudes or training. The included evidence contains that framing
(staff training is recommended in EXT0004, and deadnaming by individual
staff is widely reported), but it also contains field designs, banner
rules, interface limits, and implementation accounts. This review keeps
both framings visible and records, for every claim, which one the source
actually supports. Where a source reports that a wrong name was used
without identifying any system or workflow, the extraction says so
(failure stage "unclear") instead of assigning the event to a system by
inference.

## Terminology

Definitions follow the project's terminology document and are working
definitions, not universal rules. A **chosen name** is the name a person
chooses to be called; it may differ from the name on a legal identity
document or an older record. **Name to Use** is the context-focused label
some standards and systems use for the name staff and systems should
ordinarily use. A **legal name** is a name recognized for a specific legal
or administrative purpose; which name is required depends on the
transaction, and calling a field "legal name" does not by itself establish
that every workflow must display it. A **former or historical name** is a
name used in an earlier record or period. **Deadnaming** is referring to a
transgender or gender-diverse person by a former name they no longer use;
unintended system output can still cause harm or disclosure.
**Misgendering** is related but distinct, and this review does not transfer
findings about pronouns, honorifics, or gender markers to name handling
unless a source explicitly makes that connection. Sources use "preferred
name," "affirmed name," "chosen name," and other labels with different
meanings; extractions preserve each source's own term, and bundled claims
(name combined with pronouns or other fields) are labeled bundled rather
than split.

## Methods

**Protocol.** The review followed a written protocol, piloted and revised
in the open (versions 0.1–0.5, with a dated revision history in the
repository). Version 0.5 (2026-12-20) froze the scope of this first version
at the one completed search. No eligibility criterion changed at any
revision in a way that altered a screening decision already made; changes
were applied prospectively and recorded.

**Search.** One search was run for this version: S001, PubMed, 2026-07-28,
combining terms for transgender and gender-diverse people, chosen and
former names, and healthcare information systems and workflows, limited to
2010–2026 and English. It returned 70 records, exported in full. The exact
query, filters, result order, and export details are recorded in the
project's search log. No additional database, website, or grey-literature
search was run for this version; that is a stated limitation, not an
oversight discovered later.

**Version 1.1 search.** A second search, S002, was run on Europe PMC on
2026-12-20 under protocol Draft 0.6, translating S001's strategy: the
same three concept blocks and the same 76 title/abstract terms. Europe
PMC's REST search does not support MeSH field searching, so S001's six
MeSH clauses were omitted; the platform difference and its expected
effect are recorded in the search log. S002 returned 76 records: 65
duplicated S001 records by PMID, and 11 were new candidates
(REC0071-REC0081). Five S001 records were not re-found, consistent with
the MeSH omission.

**Eligibility.** Formal inclusion required an explicit, extractable
connection among transgender or gender-diverse people, chosen-name or
former-name handling, and a healthcare information system, setting,
document, standard, or workflow, with a documented U.S. connection inside
the source itself. A passing mention did not qualify. Abstract-only records
could not receive final inclusion. Commentary and guidance could be
included as their own evidence types but are never reported as empirical
findings.

**Screening.** Title/abstract screening was completed for all 70 records
(19 include, 22 uncertain, 29 exclude). AI tools drafted screening
recommendations with criterion, reason, information needed, and confidence;
the researcher made every human decision, in batches, and the log records
which decisions were batch approvals of the AI recommendation. Full-text
availability was checked for the 37 records still open after the pilot;
free full text was found for 23 of them. Full-text decisions were reached for 28
records (24 include, 3 exclude, 1 uncertain). Fourteen records remain
unresolved: 13 for which no free full text was found, and 1 (REC0030) read
in full but held at uncertain because its U.S. connection is documented
only in its affiliation block, which the protocol's source-bounded rule
does not accept.

**Version 1.1 screening.** The 11 new S002 candidates were screened at
title/abstract (3 include, 3 uncertain, 5 exclude), and the 6 retained
records at full text (2 include, 2 exclude, 2 unresolved because their
full texts are paywalled: REC0072 and REC0076). Under Protocol 0.6, all
81 records were also re-screened in a blind independent AI screen that
saw the screening packet and criteria but no prior decisions; it agreed
with the researcher's v1.0 title/abstract decisions on 56 of 70 records
(80%). The researcher adjudicated all 14 disagreements and kept every
original decision. The blind screen is reported as an independent AI
screen, not as a second human reviewer. Fifteen records now remain
unresolved for lack of a free full text (the 13 from v1.0 plus REC0072
and REC0076) and are carried on an open-access watch list.

**Extraction and verification.** Each included source was extracted into
claim-level rows (one row per source-claim pair) using the project's
codebook, separating what a source directly reports, what its authors
conclude, what the researcher infers, what remains unknown, and what the
source cannot support. AI tools drafted the extraction rows, source
reviews, and evidence notes for the 21 sources included after the pilot.
Final verification is claim-level and human: all 71 rows are
human-verified by the researcher. The 8 pilot rows were verified in
August 2026; the remaining 58 v1.0 rows and the 5 v1.1 rows were
verified on 2026-12-20. Each v1.1 extraction row carries a verbatim
supporting quotation that passed an automated check against the
retrieved full text before human verification.

**Analysis.** Rows were classified by failure stage and safeguard target
stage using the protocol's lifecycle categories. Stage counts count a
multi-stage row once under each stage it lists. Counts describe the
reviewed literature only.

## Results

**Flow.** 70 records were retrieved. After title/abstract screening, 19
were retained, 22 were uncertain, and 29 were excluded. Full-text screening
produced 24 included sources, 3 exclusions, and 1 uncertain decision;
14 records (13 paywalled, 1 uncertain after reading) remain unresolved.
Four of the paywalled records (REC0006, REC0008, REC0034, REC0040) had
passed title/abstract screening, so the included set is incomplete in a
specific and named way. Version 1.1 screened 11 further records from
S002: 2 more sources were included (26 in total), 2 records were
excluded at full text, and 2 (REC0072, REC0076) joined the unresolved
paywalled set.

**The included set.** The 26 included sources were published from 2013 to
2026 and produced 71 claim rows. By evidence basis, the rows are:
participant report 38, professional recommendation 8, documented
implementation 7, empirical observation 9, professional consensus 3,
review synthesis 3, commentary reasoning 2, and regulatory requirement 1.
By system involved, rows name the EHR in 21 cases, multiple systems in 12,
registration in 6, and a patient portal in 2; in 25 rows the source does
not report which system was involved. That last figure bounds every
systems claim in this paper: a large share of the patient-experience
literature documents that a wrong name was used without identifying the
system that produced it.

**What the sources directly provide.** The strongest direct material is of
three kinds. First, design and consensus guidance: a separate amendable
preferred-name field, a record-preserving name change, and workflow-timed
notification when names differ (EXT0001, EXT0002, EXT0003); front-end
display of the preferred name with legal name and legal sex retained
back-end for billing, prescriptions, and laboratory labeling (EXT0035,
EXT0036); the same field separation argued in commentary (EXT0013).
Second, implementation accounts: a university implementation that required
a custom EMR build and found that downstream pathology and transfusion
systems lacked preferred-name storage or display (EXT0060, EXT0061,
EXT0062, EXT0063); a pediatric ED rooming-form and banner implementation
whose only measured outcome was pronoun documentation (EXT0018); and a
pediatric SOGI rollout that made the goes-by name more prominent while its
bundled affirmed-name/pronoun outcome barely moved (EXT0042, EXT0043).
Third, documented events and measurements: chosen-name options on 18.1% of
surveyed mental-health intake forms and 32.1% of gender specialists'
intake forms (EXT0050, EXT0064); 76.8% of perioperative respondents always
called by their preferred name, with the remaining 23.2% reporting at least
one instance of not being (EXT0037); and a set of specific, located events,
including a former name read from an armband at chemotherapy verification
(EXT0026), a deadname called out in an ED waiting room (EXT0054), and
x-rays labeled under a birth name (EXT0048).

**What the sources do not provide.** No included source estimates how often
chosen-name failures occur across U.S. healthcare. No included
implementation report measures a name-specific outcome before and after a
change. Sixteen rows report deadnaming or misnaming without identifying a
system or workflow (including EXT0005, EXT0015, EXT0022, EXT0030, EXT0032,
EXT0057), and several widely reported figures are combined name-and-pronoun
measures that cannot be separated (EXT0022, EXT0038, EXT0043).

## Failure taxonomy

The protocol proposed eight categories. The evidence supports five with
documented failures, leaves two empty, and produces a large honestly
unclassifiable residue. Counts below count a multi-stage row under each of
its stages.

**Display failures (14 stage assignments)** are the best documented. Version 1.1 added three: a patient-identified need for reliable chosen-name display in the EMR and on patient labels (EXT0068), and chosen names omitted from, or inconsistently used across, encounter-note sections (EXT0070, EXT0071):
quotation-mark display of a chosen name in three distinct forms (EXT0012,
EXT0059, EXT0063; see Discussion for why these are not one fact), a former
name on an armband read aloud at verification (EXT0026), waiting-room
calling of a deadname (EXT0054) and of a birth name after notification of a
change (EXT0047), wristband and auto-text deadnaming (EXT0041), an
insurance-record name used publicly (EXT0044), and a laboratory display
that hid the preferred name from laboratory staff (EXT0060).

**Capture failures (6)** divide into missing fields (EXT0007, EXT0053, and
the intake-form measurements EXT0050 and EXT0064) and wrong values entering
(EXT0038, EXT0040).

**Exchange failures (3)** are documented only at channel level: the same
events in which a name moved to a text message, a reminder call, or a
middleware display and arrived wrong (EXT0041, EXT0047, EXT0060). No
included source documents a named interface dropping or mis-mapping a name
field.

**Storage failures (2)** rest on one treatment-course case in which the EMR
carried the driver's-license name as the operative name (EXT0025) and on
downstream systems lacking preferred-name storage (EXT0060). The category
is supported but thin.

**Downstream-document failures (1)** have a single coded row, imaging
labeled under a birth name (EXT0048). Wristbands and specimen labels appear
inside display-coded rows, which suggests this category's boundary with
display may not earn its keep; the taxonomy was not revised mid-analysis,
and any merge is a decision for the next protocol version.

**Access-control failures (0) and correction/synchronization failures (0)**
have no coded failure rows. Privacy harm is documented, but as exposure
events (EXT0054, EXT0027), not as findings about role-based visibility.
Corrections being ignored in person are documented (EXT0006, EXT0027); a
correction entered in one system and lost in another is not. Both
categories remain in the taxonomy as identified gaps.

**Unclear (16 rows).** These are not extraction gaps. They are the
participant-report rows in which the source does not connect the event to a
field, system, or workflow. The taxonomy section of this paper therefore
ends with the split the evidence supports: a specific, checkable set of
systems-documented failures at capture and display, and a larger set of
reported experiences whose mechanism the sources do not establish.

**Safeguard targets** concentrate where the failures are: capture (19
assignments), display (12), storage (8), exchange (2), governance (2),
correction/synchronization (1), downstream document (1). Storage
safeguards outnumber storage failures because design guidance specifies
back-end behavior (EXT0001, EXT0036) that the failure literature rarely
observes directly.

## Consequences

Documented consequences only, attributed to their rows. Thirty-five of 66
rows report no consequence.

**Privacy and disclosure.** Waiting-room deadname calling was experienced
as being outed to everyone present and described as a privacy violation
(EXT0054). Repeated birth-name calling produced fear of being outed and of
hostile reactions (EXT0027). Public use of a dead name from insurance
records triggered anxiety in one dental patient (EXT0044, partly bundled).
A quiet front-desk confidentiality check and text-message call-in were, in
contrast, experienced as protecting confidentiality (EXT0056).

**Psychological.** Frustration when corrections were ignored (EXT0006,
bundled with honorifics). A child's confidence declining immediately on
being called by her birth name, and distress at supplying the birth name
at check-in (EXT0040, EXT0041). Dread of chemotherapy appointments after
repeated former-name use (EXT0026). Emotional distress reported with
deadnaming in bundled form (EXT0057) and a quotation-mark room display
described as potentially more upsetting than the name's absence (EXT0059).
Being pressed to disclose a dead name (EXT0058). In the positive
direction: routine confirmation of the current name described as a
positive experience (EXT0008); affirmed-name use linked by participants to
whether they would keep seeing a provider (EXT0028); and, in a single
case, lowered anxiety and willingness to schedule previously avoided
visits (EXT0045).

**Administrative and access-related.** One account documents appointment
pushback and cancellation after misnaming at a referral, loss of contact
from the office, and a new referral obtained through primary care
(EXT0031). Combined deadnaming/misgendering experiences are reported as
barriers to care in combined measures only (EXT0022, EXT0030). A preferred
name was refused during one hospitalization (EXT0023); longer-term
consequences were not reported. A near-miss in which an affirmed name was
almost not used contributed to an adolescent being misgendered in the ED
(EXT0019), with no name-specific consequence described beyond that.

**Patient safety.** No included row documents a misidentification injury.
What is documented is narrower: transfusion medicine requires the legal
name as an identifier and its laboratory system lacked preferred-name
storage (EXT0062); laboratory staff relying on a middleware display would
not see the preferred name (EXT0060); and specimen labels could truncate a
preferred name with an asterisk (EXT0063). These are identification-context
constraints and gaps. This paper does not promote them into harms.

**Not documented:** any measured clinical outcome attributable to name
handling alone, and any name-only consequence separable from the bundled
measures in EXT0006, EXT0007, EXT0016, EXT0020, EXT0038, EXT0043, and
EXT0057.

## Standards and implementation gaps

**Guidance.** The WPATH EMR Working Group recommendations (EXT0001–
EXT0003) specify a separate amendable preferred-name field, a
record-preserving name change, and workflow-timed notification. Deutsch and
Buchholz (EXT0035, EXT0036) specify the front-end/back-end split. Klein et
al. (EXT0004) add chosen-name-inclusive staff training. The Gender Harmony
"Name to Use" standard is context for this literature; in this review it
appears only through the screening record of an excluded source (REC0005)
and is not included evidence, so no gap claim below rests on it.

**Implementation.** One full implementation account exists (SRC0058,
EXT0060–EXT0063): a custom build, substantial effort, and downstream
laboratory and transfusion systems that could not store or display the
preferred name. Two quality-improvement implementations are smaller: a
rooming-form/banner change that measured pronouns only (EXT0018), and a
SOGI rollout whose bundled outcome barely moved (EXT0042, EXT0043).

**Gaps the evidence supports.** (1) Guidance describes behavior inside one
EHR; the one full implementation found the failure waiting downstream, in
systems the guidance does not address (EXT0060, EXT0062). (2) No documented
implementation measures a name-specific outcome: one measured a bundled
outcome (EXT0043), one measured pronouns only (SRC0018), and one reported
effort and limits instead (EXT0061). (3) Guidance treats a chosen-name
field as basic, while intake-form studies find it on a minority of forms
(EXT0050, EXT0064); both are document analyses, not observations of care.

## Recommendations

Each recommendation states its evidence basis and uncertainty. None of this
is medical or legal advice.

1. **Provide a distinct, amendable chosen-name field, separate from the
   legal-name field, routed to the banner and display by default.** For
   EHR implementers and informatics teams. Basis: EXT0001, EXT0013,
   EXT0035 (guidance), EXT0018 and EXT0042 (implementations), EXT0007 and
   EXT0053 (documented absence). Uncertainty: no included source measures
   its effect on outcomes.
2. **Retain legal name and legal sex in back-end fields for billing,
   prescriptions, and laboratory labeling; do not let back-end values
   drive front-end display.** For informatics teams and laboratory
   leadership. Basis: EXT0036, EXT0062. Uncertainty: one design source and
   one implementation account; local requirements vary and were not
   reviewed.
3. **Test downstream systems (laboratory, transfusion, labeling,
   messaging) for chosen-name storage and display before calling an
   implementation complete.** For implementation teams and interface
   analysts. Basis: EXT0060, EXT0062, EXT0063, EXT0041, EXT0048.
   Uncertainty: carried mainly by one implementation account.
4. **Do not announce legal or former names in public areas. Call the
   chosen name, confirm identity privately when a check is required, and
   offer non-announced call-in options.** For clinic operations and
   front-desk leadership. Basis: EXT0054, EXT0027, EXT0047 (events),
   EXT0044 (workaround), EXT0056 (protective practice), EXT0008 (routine
   confirmation). Uncertainty: participant-reported, several single
   accounts, no comparative evaluation in the set.
5. **Include chosen-name handling explicitly in staff training, including
   what to do when systems disagree, and where the legal name is genuinely
   required.** For education and compliance teams. Basis: EXT0004,
   EXT0032–EXT0034, EXT0062. Uncertainty: no included source evaluates a
   training effect on name use.
6. **Measure name-specific outcomes separately from pronouns in any
   evaluation.** For quality-improvement teams and researchers. Basis: the
   bundled and pronoun-only measures that limited this review (EXT0043,
   EXT0022, EXT0038, SRC0018). Uncertainty: a methods recommendation drawn
   from this review's own extraction experience.
7. **Verify secondary-source statistics against primary sources before
   citing them.** For researchers and guideline writers. Basis: EXT0010
   and EXT0011 (an included systematic review whose U.S. source count does
   not reconcile with its own appendix, and whose chosen-name outcome
   statistics are attributed to the wrong reference), EXT0014 (secondhand
   implementation figures). Uncertainty: low for the documented instances;
   they characterize one review, not the whole field.

## Discussion

The working thesis survives in a reduced form. A specific subset of
deadnaming in the included evidence is demonstrably a systems and workflow
phenomenon: fields that do not exist (EXT0007, EXT0053), displays that
select or decorate the wrong name (EXT0026, EXT0059, EXT0063), a record
that carried a license name through an entire treatment course (EXT0025),
and downstream systems that could not hold the name at all (EXT0060). For
that subset, the causes are concrete and the safeguards are specifiable.
But the larger subset of the patient-experience evidence (16 unclear rows,
25 rows that name no system) cannot be assigned to systems on the evidence
the sources provide. Interpersonal conduct, local configuration, staff
practice, and software design are all live explanations for those events,
and the sources usually do not distinguish among them. A conclusion that
claimed the systems framing for the whole literature would be claiming
more than this table holds.

Three patterns deserve emphasis. First, guidance, documented failures, and
documented safeguards converge on the same two lifecycle points, capture
and display, which makes those the most defensible places to act first.
Second, the implementation record is thinner than the guidance record, and
what implementations measured was usually not name-specific; the field's
evaluation habits are part of the gap. Third, the review literature itself
needs the same verification discipline as the clinical literature: the one
included systematic review contains an unreconciled count and a miscited
statistic (EXT0010, EXT0011), found only because extraction checked it
against its own appendix and reference list.

Alternative explanations were considered throughout. Publication bias
likely over-represents unusual failures and well-resourced implementers.
Terminology differences across sources (preferred, affirmed, chosen) may
have caused the search or classification to miss relevant material.
Settings differ widely, and a failure documented in one organization's
configuration does not establish the same failure elsewhere. None of these
alternatives dissolves the located, checkable events (an armband read
aloud, a label format, a form field count), but they limit how far those
events generalize.

Transferability is correspondingly modest. The design recommendations
(Recommendations 1–3) travel as design questions any implementer can ask
of their own systems. The event evidence does not travel as frequency, and
this paper offers no basis for estimating how common any failure is in any
setting, including the settings studied.

## Limitations

- **Single-database search.** This version rests on one PubMed search.
  Relevant work indexed elsewhere, in grey literature, or in standards
  publications the search did not surface is absent by design.
- **Sixteen unresolved records.** Fifteen records never reached
  full-text review because no free full text was found (the thirteen
  from v1.0 - REC0003, REC0004, REC0006, REC0008, REC0010, REC0013,
  REC0024, REC0034, REC0040, REC0052, REC0063, REC0067, REC0068 - plus
  REC0072 and REC0076 from S002); one further record (REC0030) remains
  uncertain after reading. The included set is therefore known to be
  incomplete. The fifteen paywalled records are carried on an
  open-access watch list.
- **Single-researcher process with AI assistance.** AI tools drafted
  screening recommendations and extraction rows; the researcher made all
  decisions and all completed verifications. There was no independent
  human second screener or extractor and no inter-rater check; the v1.1
  blind AI re-screen is a check on the screening decisions, not a
  substitute for a second human screener.
- **Verification by a single researcher.** All 71 rows completed
  claim-level human verification (completed 2026-12-20), but the
  researcher who made the screening decisions also performed the
  verification. There was no independent second verifier and no
  inter-rater check on the verified rows.
- **English-only sources**, which may omit relevant evidence and
  viewpoints, including work on multilingual name fields.
- **Secondary-source reliability.** One included systematic review contains
  internal inconsistencies (EXT0010, EXT0011) that limit its use and warn
  against resting synthesis claims on secondary sources generally.
- **Proprietary-system opacity.** Published descriptions rarely expose the
  configurations that would locate a failure precisely; 25 rows cannot
  name the system involved.
- **Publication and reporting bias; changing standards and versions
  (sources span 2013–2026); inconsistent terminology across sources.**
  Each was anticipated at planning and each held in practice.
- **Prevalence.** Nothing in this review estimates how often any failure
  or consequence occurs. Counts of publications and rows are not
  prevalence.

## Conclusion

Within the bounds of two searches (PubMed and Europe PMC), 26 included
sources, and an evidence table of 71 claims, all human-verified by the
researcher, the
review can answer its main question in part. Chosen-name
failures are documented most concretely at capture, where fields are
missing or wrong values enter, and at display, where systems and workflows
present, announce, print, or decorate the wrong name. Exchange and storage
failures are documented thinly; downstream-document failures in one coded
row; access-control and correction-synchronization failures not at all in
this set. A larger body of patient-reported deadnaming cannot be attributed
to any system or workflow on the evidence its sources provide, and that
limit is part of the answer. Guidance and the few documented
implementations agree on a small set of responses (separate fields,
back-end retention of legal identifiers, downstream testing, public-area
practice, name-specific measurement), none of which has been evaluated for
name-specific outcomes in the included evidence. The justified next steps
are the ones a future version can actually take: resolve or formally
close the 14 open records, and extend the search beyond a single database
before drawing any wider conclusion.

## References

1. Deutsch MB, Green J, Keatley J, Mayer G, Hastings J, Hall AM. Electronic medical records and the transgender patient: recommendations from the World Professional Association for Transgender Health EMR Working Group. J Am Med Inform Assoc. 2013;20(4):700–703. doi:10.1136/amiajnl-2012-001472.
2. Klein DA, Paradise SL, Goodwin ET. Caring for Transgender and Gender-Diverse Persons: What Clinicians Should Know. Am Fam Physician. 2018;98(11):645–653. PMID: 30485050.
3. Bindman J, Ngo A, Zamudio-Haas S, Sevelius J. Health care experiences of patients with nonbinary gender identities. Transgend Health. 2022;7(5):423–429. doi:10.1089/trgh.2021.0029.
4. García-Acosta JM, Castro-Molina FJ, Fernández-Martínez AD, Delgado-Reyes A, Castellano-Fuenmayor MA. Best Nursing Practice: Safe and Inclusive Healthcare Environments for Transgender People: A Systematic Review. Nurs Rep. 2024;14(1):287–302. doi:10.3390/nursrep14010022.
5. Grutman AJ. A path to the adoption of electronic health records' chosen name functionality. J Am Med Inform Assoc. 2023;30(6):1219–1221. doi:10.1093/jamia/ocad047.
6. Kaplan B, Deardorff K, Zhu C, Smith R, et al. Experiences of Transgender and Nonbinary Patients in an Academic Family Medicine Clinic. J Am Board Fam Med. 2024;37(6):1072–1087. doi:10.3122/jabfm.2023.230445R2.
7. Sequeira GM, Kidd KM, Thornburgh C, Ley A, Sciulli D, Clapp M, et al. Improving Gender-Affirming Care in the Pediatric Emergency Department: A Quality Improvement Initiative. Hosp Pediatr. 2022;12(11):995–1001. doi:10.1542/hpeds.2022-006818.
8. Inwards-Breland DJ, DiVall S, Salehi P, Crouch JM, Negaard M, Lu A, et al. Youth and Parent Experiences in a Multidisciplinary Gender Clinic. Transgend Health. 2019;4(1):100–106. doi:10.1089/trgh.2018.0046.
9. Berrian K, Exsted MD, Lampe NM, Pease SL, Akré EL. Barriers to quality healthcare among transgender and gender nonconforming adults. Health Serv Res. 2025;60(1):726–748. doi:10.1111/1475-6773.14362.
10. Fehl A, Ferrari S, Wecht Z, Rosenzweig M. Breast Cancer in the Transgender Population. J Adv Pract Oncol. 2019;10(4):387–394. doi:10.6004/jadpro.2019.10.4.6.
11. Guss CE, Woolverton GA, Borus J, Austin SB, Reisner SL, Katz-Wise SL. Transgender Adolescents' Experiences in Primary Care: A Qualitative Study. J Adolesc Health. 2019;65(3):344–349. doi:10.1016/j.jadohealth.2019.03.009.
12. Olivares A, Flores J, Ly K, Christensen C, Brown B, Polonijo AN. Health care experiences of transgender and gender-nonconforming people in the Inland Empire, California. Transgend Health. 2022;7(5):440–448. doi:10.1089/trgh.2020.0187.
13. Roy EE, Clark KD. Nursing students and role modeled behavior while caring for LGBTQ+ people: a cross-sectional, descriptive study. BMC Nurs. 2024;23:943. doi:10.1186/s12912-024-02618-0.
14. Deutsch MB, Buchholz D. Electronic Health Records and Transgender Patients—Practical Recommendations from the Center of Excellence for Transgender Health. J Gen Intern Med. 2015;30(6):843–847. doi:10.1007/s11606-014-3148-7.
15. Chang BL, Sayyed AA, Haffner ZK, Deldar R, Mondshine J, Hill A, et al. Perioperative misgendering experiences in patients undergoing gender-affirming surgery: a call for a gender-inclusive healthcare environment. Eur J Plast Surg. 2023. doi:10.1007/s00238-022-02040-2.
16. Staggs S, Sewell R, Buchanan C, Claussen L, Franklin R, Levett L, et al. Sexual Orientation and Gender Identity Data Collection in a Pediatric Health System: A Mixed-Methods Quality Improvement Initiative. Transgend Health. 2022;7(5):461–467. doi:10.1089/trgh.2021.0016.
17. Yu C, Gluch J. Affirming Identity in Dental Care: Case-Based Insights on LGBTQ+ Oral Health. BMC Oral Health. 2026;26. doi:10.1186/s12903-026-08950-y.
18. Meyer HM, Mocarski R, Holt NR, Hope DA, King RE, Woodruff N. Unmet Expectations in Health Care Settings: Experiences of Transgender and Gender Diverse Adults in the Central Great Plains. Qual Health Res. 2020;30(3):409–422. doi:10.1177/1049732319860265.
19. Holt NR, Hope DA, Mocarski R, Woodruff N. Affirmative and responsible health care for people with gender minority identities: the role of state healthcare policies and the providers who provide care for them. Int J Transgenderism. 2019;20(1):49–62. doi:10.1080/15532739.2018.1428842.
20. Allison MK, Marshall SA, Stewart G, Joiner M, Nash C, Stewart MK. Experiences of Transgender and Gender Nonbinary Patients in the Emergency Department and Recommendations for Healthcare Policy, Education, and Practice. J Emerg Med. 2021;61(4):396–405. doi:10.1016/j.jemermed.2021.04.013.
21. Pampati S, Andrzejewski J, Steiner RJ, Rasberry CN, Adkins SH, Lesesne CA, et al. 'We deserve care and we deserve competent care': Qualitative perspectives on health care from transgender youth in the Southeast United States. J Pediatr Nurs. 2021;56:54–59. doi:10.1016/j.pedn.2020.09.021.
22. Imborek KL, Nisly NL, Hesseltine MJ, Grienke J, Zikmund TA, Dreyer NR, et al. Preferred Names, Preferred Pronouns, and Gender Identity in the Electronic Medical Record and Laboratory Information System: Is Pathology Ready? J Pathol Inform. 2017;8:42. doi:10.4103/jpi.jpi_52_17.
23. Holt NR, King RE, Mocarski R, Woodruff N, Hope DA. Specialists in Name or Practice? The Inclusion of Transgender and Gender Diverse Identities in Online Materials of Gender Specialists. J Gay Lesbian Soc Serv. 2021;33(1):1–15. doi:10.1080/10538720.2020.1763225.
24. Becker A, Shuster SM, Koenig LR, Ko J, Upadhyay UD. Transgender, nonbinary, and gender expansive experiences with telehealth medication abortion and implications for health equity in the United States. Contraception. 2026;153:111212. doi:10.1016/j.contraception.2025.111212.
