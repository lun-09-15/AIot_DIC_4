# Spec Delta

## Purpose

Define a reproducible authoring and review contract for an evidence-grounded Energy Detective academic manuscript prepared for ICEIB in IEEE conference style.

## ADDED Requirements

### Requirement: Ordered academic sections
The manuscript SHALL present Abstract, Introduction, Related Work, Proposed Design, Experiment, Conclusion and References in that order, with unnumbered Abstract and References and five numbered body sections.

#### Scenario: Structure review
- **WHEN** the manuscript is reviewed or compiled
- **THEN** the seven named parts appear in the required order and IEEE keywords follow the abstract
- **AND** domain considerations and development planning do not create additional top-level sections

### Requirement: Section content supports the research argument
Each section SHALL serve its academic purpose: summary; motivation, gap and contributions; critical literature comparison; reproducible proposed method; experimental protocol and supported findings; bounded conclusions; and cited references.

#### Scenario: Content review
- **WHEN** a reviewer follows a contribution from Introduction through Conclusion
- **THEN** Proposed Design explains its method and Experiment identifies how it is or will be evaluated
- **AND** Related Work identifies the gap rather than only listing papers

### Requirement: Honest experiment status
The manuscript MUST distinguish planned evaluation from executed experiments, author-reported literature findings and interpretation. Numerical performance or savings claims MUST have identifiable supporting evidence.

#### Scenario: Results are unavailable
- **WHEN** experimental execution evidence is absent
- **THEN** Experiment explicitly states that results are pending and describes the protocol in future tense
- **AND** Abstract and Conclusion do not claim measured improvements

#### Scenario: Results become available
- **WHEN** measured findings are added
- **THEN** each result is linked to its dataset, split, method configuration and recorded output
- **AND** limitations and baseline comparisons accompany the findings

### Requirement: Reproducible evaluation description
Experiment SHALL document dataset scope, missing-data handling, chronological splits, baselines, metrics and comparison conditions; available runtime configuration and repetitions SHALL be recorded when results are reported.

#### Scenario: Review proposed protocol
- **WHEN** the current evaluation plan is reviewed
- **THEN** it distinguishes forecasting evaluation from agent correctness and evidence-consistency evaluation
- **AND** it explains leakage prevention and boundary-case handling

### Requirement: IEEE and venue presentation
The English manuscript SHALL use IEEE conference two-column presentation, numbered citations, readable figures, tables and algorithms, and a 4-8 page full-paper target. Venue-specific final rules MUST be checked for the selected edition and publication route before submission.

#### Scenario: PDF acceptance review
- **WHEN** a PDF is prepared for delivery
- **THEN** compilation has no errors or unresolved citations/references, page count is recorded and every page is visually checked for overflow or clipping
- **AND** remaining layout defects are resolved or explicitly reported without claiming submission readiness

### Requirement: Verifiable references
Bibliographic entries and source-dependent claims MUST be verified against identifiable primary sources. Unverified details MUST be flagged rather than invented.

#### Scenario: Citation audit
- **WHEN** a citation is retained or introduced
- **THEN** its authors, title, year and available publication identifier match the source and the source supports the attached claim

### Requirement: Explicit author metadata
The draft SHALL retain supplied author names pending confirmation, identify unresolved department, university and city fields, and omit email until the user supplies or requests it.

#### Scenario: Incomplete affiliation
- **WHEN** affiliation details are unavailable
- **THEN** compilation-safe placeholders remain and the delivery report lists the unresolved fields
- **AND** institutional details are not inferred from unrelated context

### Requirement: Traceable deliverables
The writing workflow SHALL retain the starting manuscript, identify one canonical revised LaTeX source, and associate the delivered PDF with the revision compiled. Remote synchronization MUST reconcile existing edits without exposing credentials.

#### Scenario: Local and Overleaf differ
- **WHEN** the revised source is synchronized to Overleaf
- **THEN** existing remote changes are compared and preserved or deliberately reconciled before replacement
- **AND** the main document and successful compilation are verified
