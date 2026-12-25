# HelaFaye/LittleBit fork maintenance

**Repository:** [HelaFaye/LittleBit](https://github.com/HelaFaye/LittleBit)  
**Upstream:** [SamsungLabs/LittleBit](https://github.com/SamsungLabs/LittleBit)  
**Upstream mirror baseline:** `b6acb8ef8159e4a394c43edaac54134b653435d9`  
**Fork license:** CC BY-NC 4.0, inherited from upstream

## Purpose and ownership boundary

This repository is the maintained implementation fork for LittleBit and LittleBit-2. It is the home for fork-specific quantization algorithms, training and inference behavior, checkpoint serialization, model-loader compatibility, memory/performance work, and implementation-level correctness tests.

[OmniCortex](https://github.com/HelaFaye/OmniCortex) consumes a pinned immutable revision of this repository. OmniCortex remains responsible for its integration wrapper, experiment orchestration, matched model-quality measurements, reporting, and product/UI surfaces. Do not copy the LittleBit implementation into OmniCortex.

## Upstream relationship

The default `main` branch currently matches SamsungLabs/LittleBit `main` at `b6acb8ef8159e4a394c43edaac54134b653435d9`. It includes 15 upstream commits after OmniCortex's former integration pin `8d119d30b64c25f8750f82cceeb7bd0044221b78`.

Keep `main` as the upstream synchronization line. Before syncing:

1. Fetch and record the exact SamsungLabs upstream commit.
2. Compare the candidate upstream range and inspect changes to loaders, serialization, training, evaluation, dependency requirements, and security-sensitive code.
3. Preserve upstream commit ancestry and attribution; advance the mirror only by a fast-forward when possible.
4. Run relevant implementation tests and record any hardware qualification gaps.
5. Update this record and the OmniCortex dependency pin only after the new immutable commit is reviewed.

Implement local work on focused branches such as `feat/*`, `fix/*`, `perf/*`, or `ci/*`. Merge through pull requests. Never force-push or rewrite shared history. Fork-specific changes stay here unless the maintainer separately authorizes preparing an upstream contribution.

## Licensing: no license change

The root `LICENSE` remains CC BY-NC 4.0. This repository contains upstream-derived material under that license. A fork, rename, new commit, rewritten implementation, or separate GitHub owner does not erase upstream rights or remove the NonCommercial condition.

Preserve the existing license and attribution. Do not replace it or apply a blanket permissive/commercial license to the repository. A separate license for genuinely independent contributions requires a file-level provenance and rights review; it does not relicense the inherited work or automatically authorize commercial use of a combined distribution.

Model checkpoints, model weights, tokenizers, datasets, generated artifacts, and downstream GGUF files must be reviewed under their own terms. The source license is not a universal license for those assets.

## Implementation and validation expectations

- Preserve default-deny model remote-code execution. An explicit trust flag is an acknowledgement, not a security sandbox.
- Test training and checkpoint save/resume separately from inference loading and evaluation.
- Preserve numerical parity when optimizing loss computation, activation checkpointing, packing, or serialization.
- Test Transformers and Hugging Face Hub compatibility against the explicitly supported versions.
- Use CPU tests for deterministic correctness, then the actual accelerator/backend for hardware-specific correctness.
- Do not claim MI50/gfx906 support from import success, CPU tests, or a build. LittleBit's inherited BF16 training path remains a separate limitation until an explicit FP16/FP32 implementation is numerically and physically validated.
- Record source/model/tokenizer/dataset hashes, training parameters, dependency versions, runtime dtype, device, and raw results for model runs.
- Keep release assets and CI artifacts separate from upstream model assets unless redistribution rights have been checked.

## OmniCortex consumption

OmniCortex must pin an immutable commit from `HelaFaye/LittleBit`, not a floating branch. Its integration must continue to enforce explicit model-code trust opt-in, clean-checkout validation, checkpoint structure checks, and content-addressed experiment provenance.

Changing the fork pin does not by itself change the CC BY-NC 4.0 licensing boundary. OmniCortex must continue to exclude inherited LittleBit implementation code and independently licensed model assets from its proposed BSL Licensed Work. The integration's legal treatment should not be represented as settled solely because the code lives in a separate repository.

## Current baseline

At the time this policy was added, `main` is identical to SamsungLabs/LittleBit `main` at:

```text
b6acb8ef8159e4a394c43edaac54134b653435d9
```

There are no fork-only source commits or development branches yet. The next implementation work should be isolated on focused branches, with the upstream base and local delta explicit in each pull request.


## Future independent low-bit implementation (separate workstream)

A clean-room, independently licensable low-bit training/inference implementation is a possible future project after the LittleBit fork is maintained and OmniCortex consumes a reviewed immutable fork pin. It is **not** an implementation task for this repository.

Because this repository inherits SamsungLabs/LittleBit's CC BY-NC 4.0-covered code and history, the alternative must begin in a separate repository with isolated source, Git history, dependencies, design records, and contributor provenance. Do not copy, translate, port, or adapt code from SamsungLabs/LittleBit or this fork into that workstream. Start with an independently authored algorithm/design specification and public research references; assess patents and other non-copyright rights with qualified counsel before making commercial or freedom-to-operate claims. Clean-room process alone does not guarantee patent freedom or a particular copyright outcome.

The planning and acceptance gates are tracked in [OmniCortex issue #68](https://github.com/HelaFaye/OmniCortex/issues/68). The work must remain sequenced after the current fork-maintenance and OmniCortex migration milestones.
