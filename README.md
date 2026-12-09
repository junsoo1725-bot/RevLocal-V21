# RevLocal V21

### AI-assisted engineering drawing revision review

A local-first desktop application designed to help engineers compare drawing revisions, identify candidate changes, review visual evidence, and prepare structured reports in restricted-network environments.

**Technical portfolio · Internal-use application · Documentation only**

[한국어 소개](README.ko.md) · [Architecture](docs/ARCHITECTURE.md) · [Engineering case studies](docs/ENGINEERING_CASE_STUDIES.md) · [Validation](docs/VALIDATION.md)

> This repository describes the engineering of an existing internal-use application. It is not a downloadable software release. Implementation source, operational data, trained weights, binaries, internal configurations, and organization-specific rules are not published.

## The problem

Engineering drawing revision review is more than image differencing. A change in page orientation, a scanned document, or a drawing identifier read incorrectly can produce a misleading comparison. Even a correctly detected revision marker is not proof that a nearby dimension or annotation changed. A useful review tool needs document identity, spatial context, text recognition, evidence, and an explicit human decision.

RevLocal addresses this as an end-to-end workflow: prepare documents, establish valid revision pairs, generate review candidates, preserve evidence, and produce editable reports. Deployment and hardware compatibility are treated as part of the system rather than as an afterthought.

## What the application does

| Capability | Engineering approach |
| --- | --- |
| Document preparation | PDF rendering, native text extraction where available, image normalization and scan recovery |
| Revision pairing | Metadata and structural validation, with an explicit queue for uncertain pairs |
| Candidate recognition | YOLO-based marker localization, complementary OCR engines and OpenCV image processing |
| Change comparison | Registered before/after images, local evidence and ranked text candidates |
| Human-in-the-loop review | Side-by-side inspection, editing, confirmation, deferral, evidence capture and recovery history |
| Reporting | Configurable spreadsheet layouts, visual evidence and optional diagnostic summaries |
| GPU-aware execution | Separate inference environments, adaptive batching, bounded CPU prefetch and exact-input reuse |
| Offline delivery | Windows installer, prebuilt WSL environment, integrity checks and recoverable source updates |

## System at a glance

```mermaid
flowchart LR
    A[Before and after PDFs] --> B[Prepare and identify]
    B --> C{Valid revision pair?}
    C -->|Yes| D[Align and recognize]
    C -->|Uncertain| E[Manual pairing review]
    E -->|Validated selection| D
    D --> F[Change candidates and evidence]
    F --> G[Engineer review]
    G --> H[Spreadsheet report]
    R[Local resource policy] -.-> D
```

The diagram is intentionally conceptual. It omits organization-specific document conventions, matching rules, thresholds and trained model details. See [system architecture](docs/ARCHITECTURE.md) and [AI pipeline](docs/AI_PIPELINE.md).

## Engineering highlights

| Area | Evidence from development |
| --- | --- |
| Exact-input OCR reuse | In a deterministic mock-inference regression, PaddleOCR inputs fell from 210 to 120 (42.9% fewer); eDOCr2 inputs fell from 38 to 35 (7.9% fewer). Recorded outputs were equal. |
| Memory failure recovery | A reproduced TensorFlow allocation error was recognized by the revised retry logic; a simulated batch of two was split to one while preserving output order. |
| Regression coverage | 16 targeted and 49 existing Python tests passed for the GPU-compatibility update; four Go test packages also passed. |
| Offline installation | A Windows pilot successfully imported the prebuilt Linux environment and ran actual CUDA/YOLO checks. A subsequent OCR memory error stopped installation and motivated the compatibility update. |
| Desktop integration | Korean IME input via Shift+Space and restoration of the original window appearance were confirmed by the operator on an existing installation. |

These are limited development and pilot observations, not independently reproduced benchmarks or fleet-wide results. The OCR reuse experiment used deterministic mock inference, not actual CUDA timings. Full low-memory GPU OCR compatibility and final clean-machine acceptance remain unverified in the available records. See [validation and limitations](docs/VALIDATION.md).

## Technology stack

| Layer | Technologies |
| --- | --- |
| Desktop and deployment | Python, PySide6 / Qt, Go, PowerShell, Windows, WSL2 / WSLg, Ubuntu |
| Document and vision | PyMuPDF, OpenCV, NumPy |
| AI inference | Ultralytics YOLO, PyTorch, PaddleOCR / PaddlePaddle, eDOCr2 / TensorFlow |
| Acceleration | NVIDIA CUDA-compatible GPU runtime |
| Reporting | openpyxl, structured JSON/CSV diagnostics |
| Localization | IBus / Hangul input integration |

## Explore the engineering

| Document | Focus |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Components, execution boundaries, data flow and recovery |
| [AI pipeline](docs/AI_PIPELINE.md) | Document pairing, marker detection, OCR, comparison and review |
| [Performance](docs/PERFORMANCE.md) | Batching, memory pressure, caching and measurement |
| [Offline deployment](docs/OFFLINE_DEPLOYMENT.md) | Installer lifecycle, local installation and integrity checks |
| [Engineering case studies](docs/ENGINEERING_CASE_STUDIES.md) | Failure diagnosis, design alternatives and trade-offs |
| [Development history](docs/DEVELOPMENT_HISTORY.md) | Evolution from analysis pipeline to deployment pilot |
| [Validation](docs/VALIDATION.md) | What was tested, what was simulated, and what remains open |
| [Rights and publication scope](docs/RIGHTS_AND_SCOPE.md) | Boundaries of this documentation-only publication |

## Availability and rights

The application is intended for internal use. No source code, software download, model weights, dataset or installation instructions for the operational system are provided here. No open-source license is granted for the underlying application. Third-party names identify technologies used and do not imply endorsement. See [rights and publication scope](docs/RIGHTS_AND_SCOPE.md).
