# HagiTask Contrib - Agent Configuration

## Root Configuration

Inherits the monorepo rules from `/AGENTS.md`. This is the internal development and validation repository for HagiTask packages before public promotion.

## Overview and Architecture

- Development packages live under `data/<taskId>/` and use the same layout as community packages.
- `@hagicode/hagitask` is the pinned schema source and validator CLI; `test/` contains CLI smoke tests.
- Stabilized packages may be moved to `hagitask-community-packages`; generated catalogs and archives do not belong here.

## Commands and Testing

Run from `repos/hagitask-contrib/`:

```bash
pnpm install
pnpm run check:registry
pnpm run validate
pnpm test
```

Run validation and tests after changing a package contract, prompt binding, locale, or validator.

Node.js 24+ is required (`engines`; CI runs Node 24). `.github/workflows/validate-contrib-packages.yml` runs `pnpm install --frozen-lockfile`, fails if `pnpm-lock.yaml` changes, then runs `pnpm run check:registry`, `pnpm run validate`, and `pnpm test` (`test/validate.test.mjs`); keep local runs equivalent and do not commit lockfile drift. `validate` is `hagitask validate .` from the pinned `@hagicode/hagitask` devDependency.

## Conventions

- Keep package IDs, directory names, schema references, and locale resources consistent.
- Put command-specific execution guidance in `backend/prompts.json` and locale templates; keep skills for reusable capabilities.
- Do not copy or edit local schema files or generated publication output.
- A new `data/<taskId>/` package needs a scenario image: a recipe in the img-gen set `scenario-stage-backgrounds` and a registry entry for the script key `hagitask.<taskId>` in the frontend registry `repos/web/web/src/config/scenarioBackgrounds.ts` (monorepo path). A package without one shows its group's default picture (`group-hagitask`). A missing image is not a validation failure.
- Enabled task target selections may use only the scope sources `owner-project-repositories`, `vault-registry`, or `project-registry`; unknown sources fail validation.
- Command icons live in `data/<taskId>/frontend/icons/*.avif` and are referenced by the `icon` field of `frontend/commands.json` (for example `frontend/icons/publish.avif`).
- Keep internal packages compatible with the community repository layout so promotion does not require restructuring.
- Workflow form `local-hub-source` (see `hagi:repo-workflow`): commit on `main` and `git push origin main`. Never push to the `github` remote (the public host) directly, and never force-push.

## Deployment

This repository is an intermediate source, not the public publication target. Promote only validated package source to `hagitask-community-packages`; the site owns catalog and archive generation.

`.gitea/workflows/sync-main.yml` fast-forwards GitHub's `main` to this repository's `main` on push, every 30 minutes, and on manual dispatch. It never force-pushes and fails instead of overwriting a diverged GitHub `main`; it needs the `GH_SYNC_TOKEN` secret.

## Publish Preparation

The `publish` operation receives the absolute Contrib source checkout and Community Packages target checkout from its execution context. Treat those paths as authoritative; verify that both exist and are distinct repository roots. Do not infer paths or use remotes, `gh`, forks, commits, pushes, pull requests, merges, or releases.

Before copying anything, run `pnpm run validate` and `pnpm test` in this checkout, then verify the selected `data/<taskId>/` package, its directory name, `manifest.json.taskPresetId`, and the requested target semantic version. Any validation, identity, preflight, or version failure stops the operation and leaves the Contrib package unchanged.

Copy only the authored package source from `data/<taskId>/` to the target checkout's `data/<taskId>/`. Update the copied `manifest.json` to the target semantic version while preserving its public `$schema` URL. Never copy or edit catalogs, archives, generated `/index.json`, `/tasks/<taskId>.json`, `/packages/<taskId>.zip`, unrelated packages, or repository-level files. Report the task ID, old and new versions, copied and skipped files, both validation/test exit statuses, and the local target path.

## Package management

- The repository uses pnpm, pinned in `package.json` `packageManager`. Run `corepack enable` once, then `pnpm install`. `pnpm-lock.yaml` is the only lockfile; do not commit `package-lock.json`.
- Settings live in `pnpm-workspace.yaml`. Its only key today is `minimumReleaseAgeExclude` for `@hagicode/*` (first-party packages are published and consumed the same day); it declares no `allowBuilds` list.
- A local registry mirror belongs in `~/.npmrc` only. Never commit a `registry=` line or a mirror URL; `pnpm run check:registry` (also run in CI) fails on any non-`registry.npmjs.org` `tarball` in the lockfile and on mirror hosts in tracked files.
- Undeclared imports fail under pnpm's strict layout: declare the package instead of hoisting it.
