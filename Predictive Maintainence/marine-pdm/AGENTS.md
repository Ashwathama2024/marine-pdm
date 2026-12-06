# Instructions for coding agents

## Required reading before touching the simulator

Before you change anything in `packages/simulator`, `packages/knowledge/src/seed.ts`, the degradation matrix (`packages/simulator/src/degradation-matrix.ts`), the RUL labels (`packages/ui/src/services/rul.ts`) or the training recorder (`packages/ui/src/services/training-recorder.ts`), read [`docs/TWIN_UPGRADE_SPEC.md`](docs/TWIN_UPGRADE_SPEC.md) in full.

That spec wins over older notes in `CLAUDE.md`, `MEMORY.md` and `packages/simulator/CLAUDE.md` for upgrade work. Flag any conflict in your pull request.

Integrity rules in brief (full list in the spec, Section 1).

- Twin output is always "physics-based simulated data", never lab, real or measured data.
- No manufacturer documents or OEM-derived numbers; every new default parameter records its source.
- The expected model (`packages/expected/`, planned) must never import or copy the plant.
- One seeded random source (`shared/src/rng.ts`, planned); no `Math.random`, `Date.now` or `setInterval` inside simulation code.
- Keep existing tests green, or retire or rewrite them deliberately and name the replacement in the pull request.
- Removal of the existing OEM-specific content is pending the repo owner's decision. Leave it in place and do not copy it into new files.

For build commands, import rules and how to add sensors, faults and pages, read `CLAUDE.md` in this folder and the package `CLAUDE.md` files.
