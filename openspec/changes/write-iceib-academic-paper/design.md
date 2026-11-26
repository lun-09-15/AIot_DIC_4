# Design

## Context

See proposal.md for motivation. The inspected main.txt uses IEEEtran conference and contains Introduction, Related Work, Deep Domain Analysis and Design Considerations, Proposed System: Energy Detective, Evaluation Design and Experimental Protocol, Expected Outcomes/Limitations/Development Plan, and Conclusion. Abstract and a 16-entry bibliography are embedded. It is a design-stage paper with four algorithms, not evidence of completed experiments. Existing online edits omit email and protect the city placeholder from being parsed as a line-spacing argument.

## Goals / Non-Goals

**Goals:** A consistent manuscript structure with traceable migration, compilation-safe metadata and an explicit experimental evidence boundary.

**Non-Goals:** Reimplementation of the agent, new data collection, experimental execution, conference submission or claiming publication eligibility from a PDF compile.

## Decisions

1. Use a single academic-manuscript capability instead of one spec per section: section order, evidence and formatting are reviewed together.
2. Keep spec-driven and the installed skills rather than introducing a custom schema: proposal/specs/design/tasks are adequate for academic writing when context and acceptance criteria are explicit.
3. Use main.txt as retained input and ICEIB paper/main.tex as canonical revised source. Reconcile the online energy-detective.tex before replacing it. This avoids silently overwriting the original or losing online fixes.
4. Use IEEEtran conference rather than manual layout. Treat the requested IEEE route as the working format, not proof that all ICEIB publication routes use it. Official author instructions currently state English and 4-8 pages (https://www.iceib.asia/, accessed 2026-11-25); final edition, route and paper size remain submission checks.
5. Reorganize existing content instead of adding an empty template:

| Target | Existing content and treatment |
| --- | --- |
| Abstract | Summarize problem, gap, approach and actual design-stage contribution; avoid unmeasured results. |
| I. Introduction | Retain motivation, problem, contributions and research questions; tighten repetition. |
| II. Related Work | Retain comparison and gap tables with source audit. |
| III. Proposed Design | Merge domain constraints/trade-offs with the eight-module architecture and four algorithms; condense long domain question lists into design rationale. |
| IV. Experiment | Move evaluation protocol here; organize dataset/setup, baselines, metrics, agent comparisons and results status/limitations. Keep unexecuted tests explicitly planned. |
| V. Conclusion | Summarize supported contributions and limitations; compress development roadmap into future work rather than a separate top-level section. |
| References | Preserve relevant entries and citation keys, then verify each retained source and update numbering through LaTeX. |

6. No artificial numbers or empty plots disguised as results. If no measured evidence is supplied, deliver a clearly labeled design-stage draft. A submission-ready empirical paper remains a separate milestone.
7. Maintain an evidence/verification checklist alongside the revised manuscript when applying: source identifiers, claim support, result provenance, compile status, page count and unresolved fields. Keep prose in English and user-facing progress in Traditional Chinese.

## Risks / Trade-offs

- [Results missing] -> Label the protocol as planned and report the submission-readiness gap.
- [Dense tables or algorithms exceed columns] -> Condense wording and adjust legal float placement; inspect all pages, without shrinking required fonts or margins.
- [References were described as checked in prior work] -> Revalidate their metadata and supporting claims instead of treating prior statements as proof.
- [Local and online divergence] -> Compare versions and retain backups before synchronization.
- [Unknown affiliation] -> Keep safe placeholders; omit email as requested.
- [Venue template differs by route] -> Recheck official final author instructions before submission; do not claim the current working format is universally mandated.

## Migration Plan

On apply, preserve the starting source, reconcile online edits, create main.tex, restructure and audit the manuscript, compile and inspect the PDF, then synchronize the requested Overleaf project if authorized. Keep the prior source for rollback. Archive this change only after actual writing/review tasks are completed; completed planning files alone do not establish manuscript completion.

## Open Questions

- Confirm official English author spellings, affiliations and city before final submission.
- Confirm selected ICEIB edition/publication route and its final template before submission.
- Experimental results can be integrated later when reproducible evidence is available; their absence does not block a design-stage draft.
