# Agent Note: Minimal preset win32 platform gating

Status: implemented

English | [中文](2026-08-15-minimal-preset-win32.zh.md)

## Problem

The shipped `minimal` agent preset composed its shell exclusively from the persistent bash PTY stack (`dsh-terminal` → `dsh-terminal-bash` → `dsh-tool-bash-persistent`) with no platform gate. The mount succeeded on win32, but the first `bash` call failed inside `dsh-subprocess-local`: `spawnTerminal` calls `createProcessInspector()`, which throws `terminal inspection is unsupported on platform win32` because only linux and darwin are implemented. Minimal was therefore unusable on Windows, while `standard`, `code`, and `cordis` already ran there by gating `tool-bash`/`tool-pwsh` per platform and consuming the confined pwsh executor the host composition provides on win32.

## Decision

`minimal` keeps the persistent bash PTY stack on POSIX and composes `tool-pwsh` on win32. Each of the three PTY rows in the `persistent-shell` group carries `disabled: !!js process.platform === 'win32'`, and a new top-level `tool-pwsh` row carries the inverted gate. No new service is required: the win32 host already provides `shell` (the confined pwsh executor), `shellEnv`, `sandbox`, and `approval`. The preset's complete persona is unaffected — `tool-pwsh` registers a `systemPrompt.section()`, but assembly keeps only the complete persona. The preset description, the client locale bundles, and the reference README pair now state the platform-dependent shell.

## Alternatives considered

- **Implement a win32 persistent PTY stack.** A win32 `ProcessInspector` plus a terminal-pwsh backend with PowerShell prompt control (the community `dsh-win-terminal-inspector` covers the first layer) would preserve state persistence on Windows. Rejected for this change: multi-package work far larger than the gap it closes, and no shipped consumer beyond `minimal` needs it.
- **Gate the `persistent-shell` group row once.** The loader's `Entry.disabled` walks owning parent entries, so one gate on the group would disable the whole stack. Rejected: every shipped precedent gates rows directly, keeping each gate visible beside the row it disables.
- **Map minimal's bash to Git Bash** (the community `dsh-gitbash-preset` approach). Rejected: the terminal inspector still throws on win32, so the stack fails deeper than the shell path, and the repo's win32 story is the confined pwsh executor.

## Consequences

- A win32 session now composes `pwsh` + `str_replace_editor`; POSIX behavior is unchanged (persistent bash PTY + `str_replace_editor`).
- win32 gives up state persistence across pwsh calls — the same per-call trade-off the other presets make on Windows.
- `windows-shell.spec.ts` pins every gate expression for both platforms; `web-agent-presets.e2e.ts` and `minimal-preset.snapshot.ts` branch on `process.platform`.
- The web test scaffold realizes `{{cwd}}` seed placeholders as JSON-escaped Windows paths, so the keyless web lane's seed fixtures parse on win32.
- The preset's bare `dsh-fs-local` filesystem still bypasses the host `workspace-write` sandbox, so `str_replace_editor` remains unfenced. That gap is pre-existing and deliberately out of scope for this change; upstream [Discussion #523](https://github.com/deepseek-ai/deepseek-harness/discussions/523) tracks it.
