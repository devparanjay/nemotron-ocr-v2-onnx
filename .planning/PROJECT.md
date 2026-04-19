# Nemotron OCR v2 ONNX Runtime Conversion

## What This Is

This project converts `nvidia/nemotron-ocr-v2` from Hugging Face into a form that runs with ONNX Runtime. It is aimed at developers who want a reproducible export and validation pipeline, plus a minimal end-to-end OCR demo, without depending on PyTorch or Hugging Face at inference time.

The immediate goal is conversion correctness. Broad OS and execution-provider validation comes later, after the model can be exported, loaded, and validated reliably in ONNX Runtime.

## Core Value

Make Nemotron OCR v2 actually usable with ONNX Runtime through a reproducible conversion pipeline that preserves practical OCR behavior.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Export a Nemotron OCR v2 model configuration to ONNX so it loads and runs in ONNX Runtime.
- [ ] Preserve the preprocessing and decoding path needed to reproduce end-to-end OCR inference outside Hugging Face.
- [ ] Provide a validation harness that compares converted-model OCR output against the source model on a representative corpus.
- [ ] Ship conversion scripts, a minimal inference demo, and documentation sufficient for other developers to reproduce the workflow.

### Out of Scope

- Cross-platform runtime validation across Linux, macOS, Windows, iOS, and Android — deferred until conversion correctness is proven.
- Mobile packaging or SDK-style integration — not needed for the first usable release.
- Quantization, aggressive performance tuning, and provider-specific optimization — defer until the baseline ONNX Runtime path is correct.
- Multi-variant model support — start with one target configuration before expanding scope.
- GPU-provider validation for CUDA, CoreML, DirectML, or NNAPI — not a v1 requirement.
- Production API or service surface — focus on scripts, validation, and reproducibility first.

## Context

The gap this project closes is simple: Nemotron OCR v2 is not currently available for ONNX Runtime use. The repo exists to make that possible for downstream developers.

The first deliverable should be practical rather than polished: conversion scripts, a minimal ORT inference demo, a representative-corpus comparison against the Hugging Face source model, and documentation that explains how to reproduce the result.

Fidelity should be demonstrated at the OCR output level using a representative corpus check. The project should optimize for a trustworthy conversion path before worrying about packaging or device-specific rollout.

## Constraints

- **Runtime**: ONNX Runtime compatibility is the first priority — the converted artifact must load and execute in ORT.
- **Scope**: One Nemotron OCR v2 target configuration first — reduce moving parts until the conversion path is proven.
- **Validation**: Fidelity must be checked against the source model on representative OCR samples — success is not just “the graph runs.”
- **Delivery**: v1 should remain script- and docs-driven — avoid spending time on a polished SDK or service wrapper.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Prioritize ONNX Runtime conversion correctness over platform rollout | The core problem is that Nemotron OCR v2 is not currently usable in ORT | — Pending |
| Optimize for other developers, not just a one-off local export | The project should leave behind a reproducible workflow others can use | — Pending |
| Validate fidelity with a representative corpus check | Output quality matters more than a bare load-and-run smoke test | — Pending |
| Keep v1 focused on scripts, demo, docs, and validation | Packaging and optimization are lower leverage until the baseline path works | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? -> Move to Out of Scope with reason
2. Requirements validated? -> Move to Validated with phase reference
3. New requirements emerged? -> Add to Active
4. Decisions to log? -> Add to Key Decisions
5. "What This Is" still accurate? -> Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check -> still the right priority?
3. Audit Out of Scope -> reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-19 after initialization*