# Plain-Language Project Guide

## What this project is doing

This project asks whether healthcare computer systems and work processes can
cause a transgender or gender-diverse patient's chosen name to be lost, ignored,
shown in the wrong place, or shared more widely than necessary. It also asks
what changes might prevent those problems.

The idea has not been proven in advance. The research will look for relevant
evidence, compare what different sources can support, and revise the idea when
the evidence points in a different direction.

The planned method is a **scoping review**. That means collecting and organizing
the available kinds of evidence to understand what has been studied, what
patterns appear, and what remains unknown. The project also uses a
**sociotechnical** view: it looks at software, data, people, procedures,
organizations, and rules together instead of assuming that one of them always
causes a problem by itself.

## The filing-cabinet analogy

Think of the repository as the **research filing cabinet**:

- The folders are the **drawers** that keep different kinds of work separate.
- The templates are the **blank forms** used to record information consistently.
- The evidence table is where sources are **compared side by side**.
- The manuscript is the **finished report being built from the evidence**.

The protocol is the plan taped to the inside of the cabinet door. The search log
records where and when the researcher looked for evidence. The screening log
shows why sources moved into or out of the review. This makes the final report
easier to check.

## What each part is for

- `PROTOCOL.md`: the proposed rules for the review.
- `SEARCH_LOG.md`: an exact record of searches after they happen.
- `data/screening-log.csv`: source-by-source screening decisions.
- `data/evidence-table.csv`: comparable facts extracted from included sources.
- `data/source-codebook.md`: definitions for every CSV column.
- `templates/`: forms that help keep decisions and notes consistent.
- `MANUSCRIPT.md`: an outline that will be filled only after evidence supports it.
- `docs/`: guidance on workflow, ethics, terms, and limitations.

## Why use Git and GitHub?

Git preserves the history of how files change. A later GitHub repository can
make that history visible and allow others to review or suggest corrections.
Together, they can show when a protocol changed, how a table developed, and
what wording was corrected. Git history supports transparency, but it does not
make a claim true; the evidence still has to support it.

The project is currently local and has not been published. Private working
context belongs in the ignored `.codex/` folder, not in public files or Git
history.

## A careful standard for claims

Different sources answer different questions. A firsthand qualitative study, a
survey, a technical standard, a system implementation report, and an opinion
piece are not interchangeable. Notes should always separate:

1. what a source directly reports;
2. what its authors conclude;
3. what the researcher infers;
4. what remains unknown; and
5. what the source cannot support.

No final conclusion should be drafted until searches, screening, extraction,
and analysis have been completed. The project does not collect private patient
information and does not provide medical or legal advice.
