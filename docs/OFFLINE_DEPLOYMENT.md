# Offline deployment engineering

[Back to overview](../README.md)

## Objective

A new workstation should not need to download Python, CUDA libraries, AI frameworks or model assets from the internet during installation. The design reuses a prebuilt Linux distribution archive and a Windows installation program containing approved supplementary assets. The archive can be read from a shared distribution location while the runtime and jobs remain local to each workstation.

```mermaid
flowchart TD
    A[Setup launched by intended user] --> B[Check Windows, virtualization and storage]
    B --> C{WSL ready?}
    C -->|No| D[Approved offline WSL installation]
    D --> E{Restart required?}
    E -->|Yes| F[Restart and relaunch setup]
    F --> B
    E -->|No| G[Verify runtime readiness]
    C -->|Yes| G
    G --> H{Known installation?}
    H -->|No| I[Verify archive and import locally]
    H -->|Yes| J[Validate existing source profile]
    I --> J
    J --> K[Apply verified software update]
    K --> L[Run staged model readiness checks]
    L -->|Pass| M[Configure input and launcher]
    L -->|Fail| N[Preserve environment and diagnose]
    N -->|Approved correction| J
```

The diagram shows the intended install lifecycle, not a guarantee that all hardware or Windows policy configurations are compatible.

## Host and guest dependencies

| Layer | Responsibility |
| --- | --- |
| Windows host | Virtualization support, WSL/WSLg, compatible NVIDIA Windows driver, disk and account permissions |
| Linux environment | Python environments, AI framework libraries, CUDA user-space dependencies, models and document tooling |
| Installer | Offline prerequisite handling, integrity checks, source updates, diagnostics and launcher configuration |
| Application | Local analysis, review state and reports |

A prebuilt Linux archive does not replace a compatible Windows GPU driver or the required host virtualization components. Host-level changes may require administrator approval and a restart; user-scoped runtime installation must remain associated with the intended user account. Restricted virtualization policies, insufficient storage or incompatible drivers must be handled as explicit prerequisites.

## Integrity and update behavior

The installer uses SHA-256 checks for expected payloads, the offline WSL bundle, the distribution archive and the selected source profile. A known installation is validated before a source update, and original files are backed up. Unknown source states or damaged archives are rejected rather than silently overwritten. SHA-256 detects mismatch against trusted reference values; it is not a substitute for trusted provenance, code signing or distribution authorization.

A recoverable source update does not imply a full operating-system rollback. Linux system package updates, Windows features, MSI changes and files removed by retention require separate recovery procedures. The setup does not automatically erase the imported environment after a readiness failure. A dedicated continuation path can reuse a recognized installation, avoiding a second large archive import.

## Pilot outcome and limitations

The earlier pilot established that an offline shared archive could be read, verified and imported into WSL on a new workstation. The actual CUDA/YOLO preflight passed. A subsequent TensorFlow OCR allocation failure prevented completion of the installation. The later update changed minimum-batch readiness and runtime retry handling, and was verified through development tests. Its full fresh-PC acceptance was not established by the available evidence.

WSL installer packaging was verified by the build tool on Windows. The overall fleet rollout, production signing, host policy compatibility and complete low-memory GPU readiness remain separate acceptance tasks.

Operational commands, archive hashes, server addresses, file names containing internal information, installer payloads and company configurations are intentionally omitted.

See [engineering case studies](ENGINEERING_CASE_STUDIES.md) and [validation](VALIDATION.md).
