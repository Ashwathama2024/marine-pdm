# Instructions for coding agents

This repository holds the marine-pdm monorepo under `Predictive Maintainence/marine-pdm/` (pnpm, TypeScript).

## Required reading before touching the simulator

Before you change anything in `packages/simulator`, `packages/knowledge/src/seed.ts`, the degradation matrix, the RUL labels or the training recorder, read
[`Predictive Maintainence/marine-pdm/docs/TWIN_UPGRADE_SPEC.md`](Predictive%20Maintainence/marine-pdm/docs/TWIN_UPGRADE_SPEC.md) in full.

It defines the physics twin upgrade (mean-value engine model, faults as physical parameter changes, stochastic degradation over running hours, realistic operations and sensors, an expected model independent of the plant, a seeded headless dataset generator, and validation), the phased milestones P0 to P4, and the integrity rules.

The short version of the integrity rules.

- Twin output is always called "physics-based simulated data", never lab, real or measured data.
- No manufacturer documents or OEM-derived numbers. New default parameters come from open published sources, each with a recorded source.
- The expected model must never import or copy the plant.
- One seeded random source; no `Math.random` or wall-clock time in simulation code.
- Keep existing tests green, or retire or rewrite them deliberately and say so in the pull request.
- Removal of the existing OEM-specific content is pending the repo owner's decision. Do not remove it and do not copy it into new files.

Then read `Predictive Maintainence/marine-pdm/CLAUDE.md` and the package `CLAUDE.md` files for build commands, import rules and conventions.
