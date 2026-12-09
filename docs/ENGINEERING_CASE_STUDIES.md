# Engineering case studies

[Back to overview](../README.md)

Four design problems illustrate how the system evolved beyond basic model integration. Details are generalized to exclude operational identifiers and organization-specific business logic.

## Case 1 — Low-memory GPU installation failure

**Problem.** A new workstation passed environment import and actual YOLO inference but failed during TensorFlow-based OCR readiness. The allocation error occurred with more than one image in the batch.

**Diagnosis.** The application already had an adaptive runtime batch policy. However, the preflight did not use the minimum viable batch, and the existing classifier missed the allocation-error wording. GPU availability and successful inference in one framework did not guarantee that another model could run with its chosen batch size.

**Decision.** Make installation preflight a minimum-batch check, recognize the TensorFlow error family, and retain adaptive runtime behavior. Retry the same input sequence with a smaller batch. At batch one, report the failure instead of pretending success.

**Trade-off.** A single-tile preflight validates less throughput than a larger batch, but more directly answers whether the model can execute at its minimum workload. No automatic CPU fallback or precision/resolution change was introduced.

**Evidence.** Targeted tests reproduced the error wording and simulated the retry, ordering and terminal failure. The corrected path was built and packaged; actual final low-memory GPU OCR remains to be verified.

## Case 2 — Removing repeated OCR work without changing inputs

**Problem.** Repeated preparation and identical OCR regions caused avoidable processing. Simply lowering image resolution or precision could change the evidence used by downstream comparison.

**Decision.** Add bounded page-image caching, one-batch-ahead CPU preparation and exact-input OCR result reuse. Cache only within the relevant engine and processing stage; use full prepared-pixel identity, not approximate similarity.

**Trade-off.** Exact hashing and memory retention have their own cost. A bounded cache avoids uncontrolled growth; a low-reuse workload may gain little. A match on image similarity would be more permissive but less defensible for evidence-sensitive text.

**Evidence.** A deterministic mock-inference regression reduced submitted inputs and preserved recorded output JSON. The observed input reductions were 42.9% and 7.9% for the two OCR paths. No actual CUDA speedup or real recognition accuracy is inferred.

## Case 3 — Recovering uncertain document pairings

**Problem.** OCR mistakes or ambiguous identifiers could prevent automatic pairing. Re-running all pages after correcting one pair could waste compute and discard completed review effort.

**Decision.** Separate pairing review from analysis. Let the operator validate selected pairs, reject conflicting assignments, and enqueue only confirmed work. Continue from retained prepared artifacts and merge new results into a successor workspace.

**Trade-off.** The workflow favors preservation and explicit validation over aggressive automatic pairing. It needs retained intermediate images and additional storage for successor jobs. If necessary images have been removed, continuation cannot assume their existence.

**Evidence.** Development tests used real CPU registration on retained page data and simulated GPU results. Prior edits, approvals and recovery history were preserved in the exercised continuation paths. Live drag-and-drop behavior and full production GPU execution were not independently validated in that test.

## Case 4 — Korean input and desktop appearance in WSLg

**Problem.** Korean text input was unavailable in both the application and a minimal Qt text widget. Early input-method launcher fixes enabled input but changed the application's window appearance by forcing a display backend.

**Diagnosis.** The independent widget reproduced the language-input issue, supporting an environment-level diagnosis rather than a drawing-review widget bug. Forcing the display environment for the input method also affected the application GUI.

**Decision.** Isolate the input-method startup in a private session, retain the required input integration, and restore the original display environment before starting the GUI. Preserve an alternative toggle shortcut and avoid altering the shared runtime directory permissions.

**Trade-off.** The alternative shortcut is less familiar than a dedicated hardware Hangul key, but avoids relying on key delivery behavior that was not confirmed through the host/guest display boundary.

**Evidence.** An operator confirmed Korean input with Shift+Space and restoration of the original UI appearance on an existing installation. The dedicated Hangul key did not work in that environment. This observation is not a guarantee for every keyboard, WSLg version or workstation.

## What these cases demonstrate

The design choices prioritize explicit failures, reproducible comparisons, preserved review state and compatibility with real desktop constraints. They also demonstrate the distinction between a fix verified through simulated tests and a fix accepted on a target machine. See [validation](VALIDATION.md) for the evidence inventory.
