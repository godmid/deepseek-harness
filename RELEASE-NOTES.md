# Release Notes — plugin install batch queue

**Fork:** [godmid/deepseek-harness](https://github.com/godmid/deepseek-harness)
**Branch:** `feature/plugin-install-batch-queue` (fork PR [#2](https://github.com/godmid/deepseek-harness/pull/2))
**Base:** upstream `deepseek-ai/deepseek-harness` @ `master` (merge-base `741a7ae1`), one commit on top: `6947f6de` "Merge queued plugin installs into one pnpm run".
**Status:** source-level release of a feature branch. This fork does not run the upstream release pipeline (desktop installers / CDN uploads are upstream-only); consume it as a patch or build from source (instructions below).

## What changed

Concurrent `installBundle` requests used to be serialized by rejection. This branch turns that into an explicit queue that then **merges**:

- **Queue instead of reject.** A `installBundle` request that arrives while another install is running joins that run as a queued item and is announced as `queued` with its `{ index, ahead }` position. The merge window closes just before pnpm runs, so only requests already in the window share the run.
- **One pnpm invocation.** The lead passes every queued spec to a single `pnpm add` call — N queued installs cost one package-manager run.
- **Shared outcome.** Queued items settle from the shared manifest diff; a failed or cancelled run rejects/restores for every queued item together.
- **Cancel a queued item.** `cancelInstall(requestId)` splices a queued item out of the batch before pnpm runs and answers `cancelled`; `not-running` and `too-late` (once applying) semantics are unchanged.
- **Validation stays on the lead.** Invalid-spec and already-installed checks run once, in the lead, before pnpm starts. A joinable request therefore never sees those rejections itself — it shares the lead's outcome whatever it is.
- **UI.** The install wizard shows the queued position ("ahead of you: N · queue position M") in all 8 locales and keeps the cancel button for queued items. New i18n keys: `installQueued`, `installQueuedPosition`.

### Files

| File | Change |
| --- | --- |
| `packages/boot/plugin-manager/src/index.ts` | Batch queue: `joinInstall`, merge window, single pnpm run, queued cancel, lead-only validation |
| `packages/boot/plugin-manager/src/types.ts` | `InstallBatchItem` / `InstallBatch` types (`requestId`, `done`, `settle`) |
| `packages/client/ui-plugin-manager/src/client/manager-store.ts` | `queued` phase + `{ index, ahead }` position in install state |
| `packages/client/ui-plugin-manager/src/client/PluginManagerPage.tsx` | Queued-phase screen, position line, cancel affordance |
| `packages/client/ui-plugin-manager/src/client/locales.ts` | `installQueued` / `installQueuedPosition` in 8 locale blocks |

## Risks and known sharp edges

- **Shared outcome, shared failure.** A queued item inherits the lead's result. If the lead's spec is already-installed or invalid, the whole batch fails — including specs that would have passed their own validation. This is the deliberate trade for one pnpm run.
- **Attribution from the manifest diff.** A queued item's `target` / `version` is resolved from its spec, or from the single package the run changed. A diff that changes several direct dependencies at once cannot attribute which one the queued spec installed; the outcome then falls back to the run-level result.
- **Cancel window.** Queued items are cancellable only before pnpm starts. Once the batch reaches `applying`, `cancelInstall` answers `too-late`, as before.
- **Cancel semantics.** Cancelling a queued item resolves `{ application: 'cancelled', changed: false }` — no pnpm run, no manifest touch for that item; the lead's run continues for the remaining specs.
- **Registry retry plans.** Each install still walks its own registry retry plan; merged runs combine plans at the pnpm level, so a registry that answers only some specs can still fail the shared run the way a single install would.
- **Pre-existing test limitations (not introduced here).** `plugin-reference.spec.ts`'s symlink test fails on Windows (`EPERM` creating symlinks, fails on a pristine checkout too); real-network git tests time out against github.com on machines without access — both pass in environments with the right permissions/network.

## Differences from upstream master

Beyond the five files above, this branch carries **no other divergence** — no version bumps, no config changes, no dependency changes. The public surface change is additive: `plugin-manager/install-state` now also announces `queued`, and `cancelInstall` accepts queued request ids. Nothing existing changes behavior except that concurrent installs no longer get the second request rejected.

## Build and verify

```sh
git clone https://github.com/godmid/deepseek-harness.git
cd deepseek-harness
git checkout feature/plugin-install-batch-queue
pnpm install            # Node ^24.22.3 || >=26.13.1, pnpm 11
pnpm run typecheck      # clean on this branch
pnpm exec vitest run packages/boot/plugin-manager   # 189/189 incl. queue/cancel/merge tests
```

## Apply as a patch

```sh
git am plugin-install-batch-queue.patch   # includes commit 6947f6de
```