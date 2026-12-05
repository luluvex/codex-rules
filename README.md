# Codex Global Engineering Rules

A minimal-sufficient approach to AI-assisted engineering: complete the requested task correctly and safely while avoiding unnecessary context, tool calls, tests, and complexity.

[English rules](AGENTS.md) · [中文参考](AGENTS.zh-CN.md) · [Changelog](CHANGELOG.md)

## Installation

Copy the English `AGENTS.md` to the Codex global configuration directory on each computer:

| Platform | Default destination |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\AGENTS.md` |
| Linux / macOS | `~/.codex/AGENTS.md` |
| Custom Codex home | `$CODEX_HOME/AGENTS.md` |

Use the actual Codex home directory when customized. Save as UTF-8. Back up and reconcile any existing global instructions rather than overwriting them blindly. A global `AGENTS.override.md` takes precedence over `AGENTS.md` in the same directory.

Start a new Codex session after installation. Project-specific instructions may refine or override global instructions.

See the [official Codex AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md/).

## Design principles

Correctness and safety first; precise scope; minimum sufficient implementation and context; risk-proportional verification; evidence-based debugging and completion; rules maintained according to actual value.

## Versioning

The initial baseline is v0.4. The English file is canonical; the Chinese file is for reference. Review the changelog before updating. Copy the updated file to each machine manually; this repository does not automatically synchronize local Codex settings.

The rules have not yet been validated by controlled experiments. Evaluate actual task success, correctness, token consumption, execution time, and unnecessary changes before adding or removing rules.

## 中文说明

本仓库用于跨设备管理 Codex 全局规则。将英文 AGENTS.md 复制到实际 Codex 配置目录，检查是否存在覆盖规则，然后开启新会话即可。以英文版本为准，中文译本用于维护和审查。当前不包含自动同步脚本，也不要求安装额外 Skills 或 MCP。
