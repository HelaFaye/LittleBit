# Repository instructions

## Before changing code

- Read this file and [FORK_MAINTENANCE.md](FORK_MAINTENANCE.md) before making changes.
- Check the exact upstream base, local branch, working-tree state, and relevant tests before editing.
- Keep upstream provenance explicit. Do not treat a fork commit, contributor trailer, or AI-tool attribution as a copyright or licensing determination.

## Repository boundaries

- `HelaFaye/LittleBit` is the maintained fork of `SamsungLabs/LittleBit`. The inherited `main` branch is the upstream synchronization line; implement fork-specific work on focused branches and merge it through reviewed pull requests.
- Keep fork-specific changes in this repository. Do not silently submit fork changes to SamsungLabs or represent them as upstream-approved.
- Preserve upstream commit ancestry and attribution during synchronization. Prefer fast-forward updates of the upstream mirror. Never force-push, rebase shared history, or rewrite upstream commits.
- Keep OmniCortex integration code, evaluation orchestration, and product/UI logic in `HelaFaye/OmniCortex`. LittleBit owns the quantization/training implementation and its own implementation tests.
- Do not develop an independently licensable clean-room alternative inside this inherited CC BY-NC fork. Any such future work must start in a separate repository with isolated history and provenance, after the current fork/OmniCortex migration; see `FORK_MAINTENANCE.md` and OmniCortex issue #68.

## Licensing and provenance

- Preserve the repository's existing CC BY-NC 4.0 license and all upstream copyright, attribution, and license notices.
- This is a fork of CC BY-NC-covered upstream work. Moving code here, changing its owner, adding commits, or publishing binaries does not remove the inherited NonCommercial condition or grant commercial rights.
- Never replace the root `LICENSE`, add a blanket alternative license, or describe this repository as MIT, Apache, BSL, or commercially unrestricted without a documented rights review covering every affected file and contributor.
- Keep independently authored additions identifiable through ordinary Git history and file-level notices where appropriate. Do not assume a new file or a rewritten file is automatically separable from upstream-derived material.
- Model weights, checkpoints, datasets, tokenizers, generated artifacts, and downloaded assets retain their own terms. Do not infer their license from this repository's source license.

## Security and reproducibility

- Keep `trust_remote_code` disabled by default. Any operation that executes model-repository code must require an explicit operator opt-in at its own entry point; a wrapper's acknowledgement is not a sandbox.
- Do not expose credentials, tokens, or unrelated host secrets to model loading, training, or evaluation processes.
- Record immutable source commit, base-model and tokenizer identity, dataset/cache provenance, training configuration, software versions, and hardware/runtime details for reproducible experiments.
- Treat successful imports, synthetic tests, CPU smoke tests, and build success as limited evidence. Do not claim GPU correctness, MI50/gfx906 support, or model quality without the corresponding numerical and hardware validation.

## Validation and handoff

- Run focused unit tests for changed behavior, then the relevant broader test suite.
- Keep training, checkpoint serialization/loading, evaluation, and Transformers compatibility regressions separate and visible.
- Report exact commits, tests, skipped checks, and hardware limitations. Update `FORK_MAINTENANCE.md` when durable upstream, licensing, or validation policy changes.
