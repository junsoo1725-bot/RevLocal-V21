# Development history

[Back to overview](../README.md)

This is a thematic chronology of the existing internal-use application, not a public release history or a record of Git commits. Internal build identifiers, dates of operational incidents and organization-specific requirements are omitted.

| Phase | Engineering focus | Outcome |
| --- | --- | --- |
| Analysis foundation | PDF preparation, revision-marker detection, complementary OCR and comparison | Local candidate-generation workflow |
| Document recognition | Structure-aware identification, scan recovery and uncertain-pair handling | Improved reviewability of unresolved pages |
| Review workspace | Before/after inspection, editable results, evidence and persistent history | Human-in-the-loop workflow integrated with analysis |
| Reporting and preferences | Configurable workbook layouts and local user preferences | Report design separated from recognition logic |
| Incremental analysis | Manual pair validation and continuation | Reuse of completed work and preserved decisions |
| Runtime performance | Adaptive scheduling, exact-input reuse and bounded CPU preparation | Reduced duplicate requests in a mock-inference regression |
| Localization | Offline input-method setup and display-environment restoration | Korean input and original window appearance confirmed on one installation |
| Offline deployment | Windows installer and launcher, embedded WSL prerequisite, local import from shared archive | Initial clean-workstation import and CUDA/YOLO checks observed |
| Compatibility hardening | Minimum-batch OCR preflight and allocation-error recovery | Low-memory failure path improved and development tests passed; full target acceptance pending |

## Design evolution

The initial challenge was producing plausible comparison candidates. Later changes shifted attention to how those candidates are verified, how work survives interruptions, and how an application can be installed without rebuilding its machine-learning environment for every user.

The deployment pilot exposed a new class of hardware-dependent failure despite earlier model tests. Instead of replacing the models or lowering the input resolution, the compatibility update refined readiness and retry logic. This is an example of field feedback changing system behavior without redefining the recognition task.

The current portfolio documents this engineering lifecycle. It does not announce a public software release, a finished enterprise rollout or a production accuracy benchmark.
