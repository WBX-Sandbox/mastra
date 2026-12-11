# Changelog

## [0.2.0] – 2026-12-11

- New option `secrets`: names of secrets saved in the WBX Sandbox portal (e.g. `['GITHUB_TOKEN']`),
  set as environment variables when the sandbox is created. The value never passes through the agent
  and is shown as `[secret NAME]` in command output and files.
- Uses `wbxsandbox` ^0.5.0 (was ^0.2.2).

## [0.1.1] – 2026-11-25

- Releases are published only through npm trusted publishing (OIDC, staged); the temporary
  bootstrap token used for the very first version is gone from the release workflow.
- No code changes.

## [0.1.0] – 2026-11-25

First release: WBX Sandbox as a Mastra workspace sandbox.

- `WBXSandbox`: get-or-create by `id` (the sandbox name), attach by `sandboxId`, sleep on `stop()` with files
  kept, delete on `destroy()`.
- Commands with streamed output, timeouts, env overlay, working directory, abort.
- Background processes (`processes.spawn`, output, stdin, kill) on WBX background processes.
- `writeFiles` (with file modes), public HTTPS port URLs (`networking.getPortUrl`).
- Checkpoints on WBX disk snapshots (`checkpointName`, `seedCheckpointName`), `clone()`.
- Desktop control for the `desktop` template (Mastra computer tools).
- `wbxSandboxProvider` for MastraEditor.
