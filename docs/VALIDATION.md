# Validation and limitations

[Back to overview](../README.md)

## Evidence classes

The numbers below are summarized from existing internal development verification records, a pilot installation log and operator feedback. The underlying source, test inputs and raw logs are not distributed. These observations are therefore reported evidence, not results that can be independently reproduced from this documentation repository.

| Class | Meaning |
| --- | --- |
| Actual execution | Observed execution of a component or workflow on the stated environment |
| Deterministic mock inference | Real processing or orchestration exercised with a controlled substitute for GPU inference |
| Unit / regression test | Automated development test of a bounded contract or behavior |
| Operator observation | User-reported behavior on a specific workstation |
| Not established | No sufficient evidence for the claimed outcome in the available records |

## Development verification

| Check | Evidence | Limitation |
| --- | --- | --- |
| Performance update tests | 63 unit tests passed, including retention tests | CPU-side or simulated checks; two stale legacy expectations were updated to match existing behavior |
| PDF rendering comparison | Four tested pages, portrait/landscape; matching pixel arrays and geometry between compared versions | Limited sample; not universal rendering equivalence |
| OCR reuse | Mock inference on retained inputs from three drawing pairs; recorded output JSON equal | Not actual OCR accuracy or CUDA throughput |
| Report integration | Three Excel integration checks passed | Not a full spreadsheet application or printing compatibility test |
| Incremental continuation | Real CPU registration, simulated GPU outputs; review state retained in exercised paths | Not live GPU or full interactive UI acceptance |
| Low-memory update | 16 new Python tests passed; 49 existing regression tests passed | Includes mocked inference, error recognition, order, backup and rollback; no real GPU in this test run |
| Installer test packages | Four Go test packages passed; Windows x64 executables cross-compiled | Build and test success is not actual Windows execution acceptance |

The test totals describe different development runs and must not be added to claim a count of unique tests or complete system coverage.

## Observed pilot behavior

| Check | Status |
| --- | --- |
| Offline WSL installer bundling on Windows | Packaging tool reported successful integrity verification and final assembly |
| New-workstation WSL and archive import | Observed successful import and source-profile application |
| CUDA and YOLO readiness | Actual execution passed in that pilot |
| TensorFlow OCR readiness before the compatibility fix | Failed with a GPU allocation error |
| Final corrected single-batch OCR on the low-memory workstation | Not established |
| Korean IME and original UI appearance | Operator confirmed on an existing installation; Shift+Space worked |
| Dedicated Hangul key on that workstation | Did not work in the reported test |
| Final clean-PC installation, drawing analysis and report export | Not established for the corrected installer |

## Open validation work

A complete acceptance matrix would include varied supported GPUs and drivers, clean Windows installations, offline and shared-archive setup, minimum-batch execution across all three inference frameworks, representative document workflows, export/reopen tests, and repeated performance runs. It should distinguish installation success from model quality and user acceptance.

No numerical system-wide accuracy, production OCR recall, review time saving, real GPU speedup or fleet rollout success rate is claimed. No independent security audit, exhaustive dependency/license clearance or full rollback of Windows system changes is claimed.

See [performance](PERFORMANCE.md) for the measured request counts and [rights and scope](RIGHTS_AND_SCOPE.md) for publication boundaries.
