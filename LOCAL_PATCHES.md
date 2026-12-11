# Local patches

This fork carries changes that are not in `P3DROVFX/ii-p3drovfx`.

## What is patched

**`dots/.config/quickshell/ii/services/Ai.qml`**

- `freeLlmKey` / `freeLlmFallbackAvailable`: read `FREELLMAPI_API_KEY` from the
  session environment.
- `canSubmit()` no longer refuses a model whose key is missing from the keyring
  when the fallback is available.
- `setModel()` no longer shows the "needs an API key" advice when the fallback
  is available.
- `currentModelId`: a provider whose models are all gone (a deleted custom
  model) now falls back to the first provider's own default instead of an
  empty id.

**`dots/.config/quickshell/ii/services/ai/AiRequest.qml`**

- `useFreeLlmFallback()`: points a request at the local FreeLLM gateway
  (`http://127.0.0.1:3001`). Only the endpoint, the key and the model name
  change; the strategy stays, so the body keeps the provider's dialect.
- `effectiveApiKeyEnvVarName`: the auth header reads the fallback key without
  the caller's `apiKeyEnvVarName` binding being changed.

Priority: keyring key -> `FREELLMAPI_API_KEY` -> refusal. The fallback is
invisible: there is no provider entry, no model entry and no sidebar item for
it. It only speaks up when a model is selected whose key is not in the keyring.

## Not in this repo

Two settings live outside the repo and are deliberately kept out of it, so an
update cannot undo them:

- `~/.config/hypr/custom/keybinds.lua` — the `CTRL + Space` bind that opens
  the search panel (where the `ai` prefix selects the AI panel). The updater
  skips `custom/` entirely.
- `~/.config/hypr/custom/env.lua` — loads `FREELLMAPI_API_KEY` from
  `~/.config/environment.d/freellmapi.conf` into the Hyprland session.

## Keeping upstream updates

The shell updates from this fork, so upstream changes travel through it.

`ii-sync-upstream` (`~/.local/bin/ii-sync-upstream`, clone at
`~/Projects/ii-p3drovfx-fork`, origin = this fork, upstream = P3DROVFX) merges
upstream/dev into the fork and pushes. It runs on its own every six hours from
a systemd user timer (`ii-sync-upstream.timer`); the log is at
`~/.local/state/ii-p3drovfx/sync.log`. It can also be run by hand.

If upstream ever edits one of the two patched files, the merge keeps the local
version and says so in the log.

Syncing is separate from deploying on purpose: deploying restarts the shell,
so that stays a deliberate act. When the fork has new commits, the shell's
own update button offers them:

```sh
ii-p3drovfx update --keep-config
```
