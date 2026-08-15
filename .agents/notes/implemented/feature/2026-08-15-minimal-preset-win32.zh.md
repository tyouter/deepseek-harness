# Agent Note: Minimal 预设的 win32 平台门控

Status: implemented

[English](2026-08-15-minimal-preset-win32.md) | 中文

## Problem

随附的 `minimal` agent preset 的 Shell 完全由持久 bash PTY 栈（`dsh-terminal` → `dsh-terminal-bash` → `dsh-tool-bash-persistent`）构成，没有任何平台门控。在 win32 上挂载本身会成功，但第一次调用 `bash` 就会在 `dsh-subprocess-local` 内部失败：`spawnTerminal` 调用 `createProcessInspector()`，而后者因只实现了 linux 与 darwin 而抛出 `terminal inspection is unsupported on platform win32`。因此 minimal 在 Windows 上不可用；而 `standard`、`code`、`cordis` 早已通过按平台门控 `tool-bash`/`tool-pwsh`，并消费宿主组合在 win32 上提供的受限 pwsh 执行器来运行。

## Decision

`minimal` 在 POSIX 上保留持久 bash PTY 栈，在 win32 上组合 `tool-pwsh`。`persistent-shell` 组内的三行 PTY 各自携带 `disabled: !!js process.platform === 'win32'`，新增的顶层 `tool-pwsh` 行携带反向门控。无需新增服务：win32 宿主已提供 `shell`（受限 pwsh 执行器）、`shellEnv`、`sandbox` 与 `approval`。该预设的完整 persona 不受影响——`tool-pwsh` 会注册一个 `systemPrompt.section()`，但组装时只保留完整 persona。预设描述、客户端语言包与 reference README 配对现在都按平台描述 Shell。

## Alternatives considered

- **实现 win32 持久 PTY 栈。** win32 版 `ProcessInspector` 加上带 PowerShell 提示符控制的 terminal-pwsh 后端（社区插件 `dsh-win-terminal-inspector` 覆盖了第一层）可以在 Windows 上保留状态持久性。本次否决：跨多个包的工程量远大于它填补的缺口，而且除了 `minimal` 之外没有随附消费方需要它。
- **只在 `persistent-shell` 组行上挂一次门控。** loader 的 `Entry.disabled` 会向上遍历所属父项，因此在组行上挂一个门控就能禁用整条栈。否决原因：所有既有先例都直接在行上挂门控，让每个门控紧挨着它禁用的行。
- **把 minimal 的 bash 映射到 Git Bash**（社区插件 `dsh-gitbash-preset` 的做法）。否决：terminal inspector 在 win32 上依然会抛错，因此栈在比 shell 路径更深的层次就会失败，而本仓库的 win32 方案是受限 pwsh 执行器。

## Consequences

- win32 会话现在组合 `pwsh` + `str_replace_editor`；POSIX 行为不变（持久 bash PTY + `str_replace_editor`）。
- win32 放弃了跨 pwsh 调用的状态持久性——与其他预设在此平台上的按次调用取舍一致。
- `windows-shell.spec.ts` 为两个平台钉住所有门控表达式；`web-agent-presets.e2e.ts` 与 `minimal-preset.snapshot.ts` 按 `process.platform` 分支。
- Web 测试脚手架现在以 JSON 转义后的 Windows 路径代入 `{{cwd}}` 种子占位符，使无密钥 web 通道的种子 fixture 能在 win32 上解析。
- 该预设的裸 `dsh-fs-local` 文件系统仍绕过宿主 `workspace-write` 沙箱，因此 `str_replace_editor` 仍不受围栏约束。这是既有缺口，本次改动有意不处理；上游 [Discussion #523](https://github.com/deepseek-ai/deepseek-harness/discussions/523) 在跟踪它。
