# AI-assisted drawing comparison pipeline

[Back to overview](../README.md)

## 1. Document preparation and identity

The pipeline handles PDF pages as documents with identity and geometry, not merely as images. It uses native text where available, renders page images, and checks document structure. When the normal path is insufficient, scan-oriented recovery can attempt small rotation corrections, contrast adjustment and structural re-detection. Severe crop loss, perspective distortion or unknown layouts can remain unresolved.

A page identity is not accepted merely because OCR returned a plausible string. Document identification and pairing must satisfy structural and consistency checks. An uncertain pair is offered for explicit operator review, not silently treated as a valid change comparison.

## 2. Marker localization and text recognition

YOLO is used to localize revision markers. Marker detection alone does not establish the exact revision value or changed annotation. Separate recognition and contextual evidence are needed.

PaddleOCR and eDOCr2 provide complementary text-recognition paths. Native PDF text is also useful where present. Image-processing operations locate and prepare regions for OCR, and localized rereads can help when initial recognition is ambiguous. The engines run in isolated environments to reduce framework dependency conflicts and avoid simultaneous GPU allocation pressure.

```mermaid
flowchart LR
    A[Prepared page pair] --> B[Marker localization]
    A --> C[Registration and local regions]
    B --> D[Contextual regions]
    C --> D
    D --> E[OCR observations]
    E --> F{Evidence sufficient?}
    F -->|Uncertain| G[Localized reread]
    G --> H[Compare candidates]
    F -->|Yes| H
    H --> I[Human review]
```

This diagram is a conceptual evidence flow, not a disclosure of proprietary decision rules. The production implementation also includes document metadata recognition before pairing.

## 3. Registration and comparison

Registration makes before/after positions comparable. Spatial association, glyph appearance and OCR observations contribute to candidate ranking. The system can retain uncertainty rather than converting all detected markers into confirmed changes. Internal scoring formulas, weights, confidence thresholds and format-specific recognition rules are deliberately not published.

A revision marker is evidence of a relevant location, not proof that any nearby text changed. OCR confidence is not a calibrated probability of a correct engineering change. The output remains a candidate until reviewed.

## 4. Human review and evidence

The interface supports before/after views, zoom and pan, editable candidate text, confirmation, deferral and manual evidence capture. Evidence can include an overview locator and a detailed local crop. Report layouts are configurable, while the selected evidence and decision state remain associated with the review item.

An empty candidate list is not a proof that drawings are identical. The operator can inspect the page and record completion or add a missed change. Existing review state is preserved during incremental pairing where the needed images remain available.

## 5. Illustrative review example

The following is a fictional example, not a real drawing or model output.

| Step | Illustration |
| --- | --- |
| Before | A synthetic drawing contains the annotation `25.0`. |
| After | The matching synthetic page contains `26.0` near a revision marker. |
| Candidate | The system would present the two local observations and their context. |
| Decision | A reviewer checks the original context, edits or confirms the text, and selects evidence. |
| Report | The confirmed before/after values and evidence are included in the review report. |

This example describes the user workflow only. It does not demonstrate measured detection or recognition accuracy.

## 6. Scope of claims

The available development records validate selected document-handling, comparison, review and regression paths. They do not establish a system-wide accuracy metric or universal support for drawing formats. Detector evaluation, OCR recognition quality, document pairing accuracy, end-to-end change recall and human review outcomes are separate measurements and must not be substituted for one another.

See [validation](VALIDATION.md) for the distinction between mock-inference tests and hardware observations.
