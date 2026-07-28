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
filters, result count, and export details immediately. Never invent or
reconstruct a completed search.

**Output:** entries in `SEARCH_LOG.md` and the search-results register.

## 4. Duplicate removal

The same source may appear in several databases. Give each record a stable ID,
mark duplicates, and preserve enough information to see what happened. Do not
quietly delete the audit trail.

**Output:** duplicate status in the screening log.

## 5. Title and abstract screening

Compare each title and abstract with the protocol criteria. Mark it include,
exclude, or uncertain. Record a brief reason and flag hard decisions for
another review when possible.

**Output:** first-stage decisions in the screening log.

## 6. Full-text screening

Read accessible full texts for the records retained. Apply the same criteria
and give a specific reason for each exclusion. A full-text exclusion is a scope
decision, not a statement that a source is untrue or unimportant.

**Output:** final screening decisions and exclusion reasons.

## 7. Evidence extraction

Use the templates and evidence table to record comparable information. Include
page or section locations. Keep direct reporting, author conclusions, and
researcher inference separate.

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

Before a full review, test the protocol with one PubMed search and five sources.
Use the templates, look for confusing fields, and revise the process. A small
pilot is a quality check, not the final evidence base.
