---
name: agi-mesh-benchmark-agent
description: Use when changing or reviewing this repository’s manual GitHub Actions workflow for dispatching Windows-AGI-Mesh performance benchmarks, its inputs, pinned upstream reference, or run instructions.
---

# AGI Mesh benchmark consumer

This repository is a small GitHub Actions consumer for manually running performance benchmarks maintained in `alexandrepedrosaai/Windows-AGI-Mesh`. Its documented benchmark choices are `all`, `reasoning`, and `serialization`, with iteration counts from 1 to 1,000,000. Results measure performance, such as elapsed time and throughput; they are not evaluations of intelligence or AGI capability.

## Workflow for repository tasks

1. Read `README.md` and inspect only the relevant file under `.github/workflows/` before changing behavior. Treat the workflow as a caller of upstream benchmark logic, not as the benchmark implementation itself.
2. For input or dispatch changes, compare the workflow’s declared inputs with README instructions. Keep defaults, allowed choices, and documented numeric bounds consistent with the actual workflow definition. Do not infer undocumented inputs or behavior.
3. If changing the upstream reusable-workflow reference or source checkout, confirm from the files being edited that both remain pinned to the same immutable commit SHA. Do not replace a pin with a moving branch or tag unless explicitly requested.
4. Keep changes within this consumer’s dispatch workflow and documentation unless the request explicitly expands scope. Do not add schedules, package publishing, or benchmark implementation code as assumptions about this repository.
5. Review the diff for accidental changes and verify the relevant YAML syntax or static workflow structure using available local tools. For syntax-only requests, stop at syntax/static checks. Do not dispatch a workflow or claim a runtime result unless execution was explicitly requested and actually performed.

## Safe benchmark handling

A dispatched run performs performance measurements and accepts iteration counts up to 1,000,000. Avoid starting benchmarks, increasing iteration counts, or otherwise initiating expensive or hardware-affecting workloads unless the user explicitly asks. Static review of the workflow and README is the default verification path.

## Evidence and reporting

When reporting work, name the files and exact workflow inputs or pin details inspected. Distinguish static checks from an executed GitHub Actions run. State the specific checks performed and their results; do not imply runtime, hardware, or benchmark validation from YAML parsing or source inspection. Note any behavior that depends on the upstream reusable workflow and was not verified locally.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
