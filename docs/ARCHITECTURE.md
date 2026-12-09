# System architecture

[Back to overview](../README.md)

## Design goals

RevLocal is a desktop review application, not a cloud inference service. The architecture separates document analysis, review state, reporting and installation. This lets the application retain its existing review workflow while changing the execution policy or deployment mechanism independently.

- Preserve drawing content and review provenance rather than treating OCR as a final authority.
- Avoid comparing ambiguous document pairs without validation.
- Keep GPU frameworks isolated and coordinate their resource usage.
- Reuse existing analysis results when the operator corrects a pairing.
- Provide a self-contained installation path suitable for restricted-network PCs.

## Logical components

```mermaid
flowchart TB
    subgraph Windows[Windows host]
        Setup[Setup and launcher]
        User[Engineer]
        Store[Local input and output files]
    end
    subgraph Linux[Local WSL environment]
        UI[Qt review workspace]
        Orchestrator[Job orchestration]
        Prep[Document preparation and pairing]
        Detect[PyTorch detection worker]
        OCR1[TensorFlow OCR worker]
        OCR2[Paddle OCR worker]
        Compare[CPU alignment and matching]
        Resources[Resource policy and telemetry]
        State[Workspace and review history]
        Export[Evidence and spreadsheet export]
    end
    Setup --> UI
    User --> UI
    Store --> Prep
    UI --> Orchestrator
    Orchestrator --> Prep
    Prep --> Detect
    Prep --> Compare
    Detect --> Compare
    Compare --> OCR1
    Compare --> OCR2
    OCR1 --> Compare
    OCR2 --> Compare
    Resources -.-> Orchestrator
    Compare --> State
    State --> UI
    UI --> State
    State --> Export
    Export --> Store
```

This is a component-level view, not a literal call graph. Preparation and metadata recognition can precede pairing; later OCR and rereads supply comparison evidence. Individual workers run in separate environments and GPU inference is staged rather than launched concurrently across frameworks.

## Data and control boundaries

| Boundary | Responsibility | Failure handling |
| --- | --- | --- |
| Input to preparation | Convert supported PDF pages to consistent representations; retain identifiers and source context | Keep unverified pages out of automatic comparison |
| Preparation to pairing | Establish a valid before/after identity | Propose candidates for review; do not force ambiguous pairs |
| Pair to inference | Process a defined page pair and localized regions | Report worker or memory failure explicitly |
| Inference to review | Present candidates, evidence and recognition context | Allow correction, deferral and manual additions |
| Review to report | Export operator decisions and selected evidence | Preserve the source job; distinguish missing data from valid values |
| Installation to runtime | Import an existing Linux environment and apply a verified software profile | Reject unexpected versions, preserve backups, resume a known installation |

## Review state and continuation

```mermaid
flowchart LR
    A[Existing workspace] --> B[Operator validates new pair]
    B --> C[Reuse available prepared inputs]
    C --> D[Analyze newly selected pair]
    D --> E[Create successor workspace]
    A -->|Retain prior review state| E
    E --> F[Continue review]
```

Incremental continuation creates a successor job instead of overwriting the original. Previously reviewed items, edits and evidence references are retained where the required artifacts remain available. Manual pair edits invalidate stale queue selections. The workflow checks conflicting or duplicate page assignments before running analysis.

Recovery history supports review and report-layout changes; it does not recreate deleted source artifacts or undo changes to an already exported workbook. Storage retention must protect unfinished and unexported work. Generated images that have been pruned cannot be recovered by a source rollback.

## Observability

The application records stage timing, sampled CPU/GPU/RAM/VRAM usage, recognition diagnostics, and selected candidate evidence. These records support fault localization and performance comparisons. Sampled peaks are not guaranteed instantaneous maxima. Missing measurements must remain unknown rather than being reported as zero.

Local execution is a design property; it is not a claim of independently audited network isolation. Operational logs, paths, drawing text and diagnostic payloads are not part of this publication.

See [AI pipeline](AI_PIPELINE.md), [performance](PERFORMANCE.md), and [offline deployment](OFFLINE_DEPLOYMENT.md).
