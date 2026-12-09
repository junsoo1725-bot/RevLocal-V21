# Resource-aware inference and performance engineering

[Back to overview](../README.md)

## Design principle: change execution, not the evidence

The performance update keeps model weights, input geometry, OCR thresholds and FP32 precision unchanged. It focuses on duplicate work, host-side preparation, memory pressure and batch management. This is distinct from quantization, downsampling or changing the recognition model.

## 1. Bounded host-side preparation

CPU preparation of the next batch can overlap the current GPU batch. Only one future batch is prepared at a time; output order is reconstructed, and overlap can be disabled under memory pressure. The CPU work queue is bounded and worker exceptions are propagated. GPU engines remain separate and staged.

```mermaid
flowchart LR
    A[Ordered tasks] --> B[Prepare current batch on CPU]
    B --> C[GPU inference]
    B -.-> D[Prepare at most one next batch]
    D --> E[Next GPU batch]
    C --> E
    E --> F[Ordered results]
```

Page images use a byte-bounded in-process LRU cache. Its budget depends on available host memory and leaves headroom for the OS and inference frameworks. Memory pressure can reduce retained data. The cache avoids repeated decoding without promising that total process memory remains below the cache budget.

## 2. Exact-input OCR reuse

The cache identifies identical prepared raster inputs using image shape, data type and a digest of the full pixel content. Reuse is scoped to the same OCR engine and stage. It is not a similarity search, a cache keyed by OCR text, or a persistent cross-job cache. Distinct images are still processed independently, and no GPU tensors are retained by the result cache.

A deterministic mock-inference regression on stored inputs produced the following aggregate counts:

| Engine | Requested inputs | Reused | Inference inputs | Input-count reduction |
| --- | ---: | ---: | ---: | ---: |
| PaddleOCR | 210 | 90 | 120 | 42.9% |
| eDOCr2 | 38 | 3 | 35 | 7.9% |

Reduction = reused inputs / requested inputs. Recorded output JSON remained equal in this experiment. These are counts from a limited regression workload with deterministic inference substitutes. They are **not real GPU timings, accuracy results or guaranteed production speedups**.

## 3. Adaptive batch policy

The runtime uses available memory and the selected resource mode to cap work. Tile batches and smaller recognition crops can have separate limits. A normal high GPU utilization or framework memory reservation is not itself proof of a fault. Actual allocation failures and host memory pressure trigger protection.

```mermaid
flowchart TD
    A[Start next batch within live cap] --> B[Attempt inference]
    B --> C{Result}
    C -->|Success| D[Preserve output order and advance]
    C -->|Allocation error| E{Batch greater than one?}
    E -->|Yes| F[Reduce batch and retry same inputs]
    F --> B
    E -->|No| G[Stop and report insufficient memory]
    C -->|Other failure| H[Propagate error]
```

A low-memory installation incident exposed a TensorFlow allocation-error variant that the original error classifier missed. The revised classifier recognizes this failure family, allowing the existing retry mechanism to act. The minimum batch is one. The update does not silently reduce resolution, switch to FP16 or fall back to CPU; failure at the minimum still stops the operation.

For scale, a hypothetical FP32 activation tensor of shape `2 × 64 × 1024 × 1024` occupies 512 MiB. Reducing the first dimension to one gives 256 MiB for that tensor alone. Model weights, other activations, allocator overhead and device context require additional memory. The calculation therefore does not specify a minimum GPU capacity for the model.

## 4. Readiness versus throughput

Installation readiness now uses single-tile inference for each OCR engine, including a cap on nested recognition batches. This verifies minimum-batch execution instead of testing a throughput configuration. Actual jobs retain the adaptive runtime policy. Each framework is checked separately; a successful YOLO run does not imply sufficient memory for TensorFlow or PaddleOCR.

## 5. How to evaluate performance responsibly

A future hardware benchmark should fix inputs, model versions, resolution, precision and output policy; record hardware, available memory, resource mode and warm/cold state; then compare stage time, wall time, peak sampled memory, retry counts, cache hits and output equivalence. Repeated runs are needed to distinguish initialization cost from steady-state throughput.

The available records contain no controlled CUDA wall-time comparison for this performance update. No acceleration multiplier is claimed. See [validation](VALIDATION.md) and [case studies](ENGINEERING_CASE_STUDIES.md).
