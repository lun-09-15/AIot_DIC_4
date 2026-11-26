# Proposal

## Why

The existing Energy Detective draft uses additional top-level sections and needs a consistent academic writing workflow. Establish the requested ICEIB/IEEE structure and evidence standards so later revisions remain traceable and do not present planned evaluation as measured results.

## What Changes

- Configure OpenSpec for academic paper work in this project.
- Specify Abstract, Introduction, Related Work, Proposed Design, Experiment, Conclusion and References in this order.
- Plan migration from the existing main.txt into a canonical main.tex while retaining its research substance, four algorithms and cited sources.
- Define verification for English IEEE conference formatting, citations, evidence, authorship placeholders and PDF output.
- Keep email omitted; retain clearly identified unresolved affiliations until supplied.
- Exclude running new experiments, inventing findings, changing application code and submitting to the conference from this planning change.

## Capabilities

### New Capabilities

- `academic-manuscript`: A repeatable manuscript authoring and review contract covering section structure, academic evidence and IEEE/ICEIB deliverables.

### Modified Capabilities

None; the current project has no published OpenSpec specifications.

## Impact

Planning files: openspec/config.yaml and this change. Future application targets ICEIB paper/main.tex and a compiled PDF; main.txt remains the input backup. The existing Overleaf manuscript requires reconciliation before upload. No new software dependencies or OpenSpec reinstallation are needed.
