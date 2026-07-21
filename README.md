# UnrealAssetLab

**UnrealAssetLab is a Codex-orchestrated Unreal Engine factory that turns isolated SKU specifications into validated plugin source, reproducible delivery workflows, and clean-room evidence.**

## Problem

Unreal plugin delivery is easy to demonstrate once, but difficult to repeat safely: generated assets can look correct while opening incorrectly, builds can pass while a clean install fails, and product-specific automation can accidentally become a false generic gate.

## Solution

This repository projects the frozen factory baseline as reviewable source: generic schema, scaffold, delivery, clean-room, execution-control, and regression tooling sit beside two independently isolated SKU implementations. The public tree intentionally contains source and concise evidence, not Unreal caches, compiled payloads, or raw build logs.

## Why Codex is essential

Codex is the primary engineering and orchestration agent. It created and iterated the automation, invoked official Unreal command-line and Python tooling, inspected evidence, and preserved bounded validation records. A Lovable dashboard is a future presentation layer only; it did not build the factory.

## Architecture

- [Factory core](factory/) - schema, scaffold, delivery, clean-room, execution control, and tests.
- [Products](products/) - two isolated plugin sources and curated documentation.
- [WorkerSmoke fixture](examples/worker-smoke/) - a dedicated regression fixture, not product logic.
- [Evidence](evidence/) - sanitized, machine-readable PASS summaries.
- [Dashboard data](dashboard-data/) - the small public contract for a future Lovable presentation.

See [architecture](docs/architecture.md) and [factory reuse](docs/factory-reuse.md).

## Workflow

1. Define a SKU using the generic schema.
2. Generate isolated product, plugin, delivery, demo, and clean-room locations.
3. Implement the product in its own plugin.
4. Build and validate product behavior.
5. Produce delivery artifacts locally.
6. Run the generic clean-room gate using the candidate package only.
7. Run WorkerSmoke and applicable factory regressions.
8. Publish only curated source and sanitized evidence.

## Two-SKU proof

| SKU | Role | Public source |
|---|---|---|
| UniversalInteractionSystem | Commercial-style pilot | [plugin](products/universal-interaction-system/plugin/) and [docs](products/universal-interaction-system/product-docs/) |
| SimpleToggleInteraction | Independent second-SKU proof | [plugin](products/simple-toggle-interaction/plugin/) and [docs](products/simple-toggle-interaction/product-docs/) |

The second-SKU proof records runtime, clean-room runtime, Development, Shipping, and delivery-contract PASS. The factory baseline records WorkerSmoke and parameterized delivery-compatibility PASS. See [evidence map](evidence/evidence_index.json).

## Reproducibility limitations

This is a source-and-evidence projection, not a full runnable Unreal workspace. Raw Unreal build evidence, binary payloads, generated delivery artifacts, and caches remain local to protect privacy, repository size, and engine redistribution boundaries. Use the factory policies and product documentation with a local UE 5.8 installation; do not infer a fresh build from this projection alone.

## Build Week demo flow

1. Start with the frozen factory PASS card.
2. Open the two SKU cards to show independent source isolation.
3. Show the five generic factory capabilities.
4. Show the regression strip: WorkerSmoke and delivery compatibility PASS.
5. Open the evidence/provenance card and explain that raw evidence is retained locally while public summaries are sanitized.

## Navigation

- [Clean-room policy](docs/clean-room-policy.md)
- [Build Week submission guide](docs/build-week-submission.md)
- [Factory status](dashboard-data/factory_status.json)
- [SKU status](dashboard-data/sku_status.json)
- [Provenance](evidence/provenance.json)# UnrealAssetLab
