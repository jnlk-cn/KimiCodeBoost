# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Public GitHub repository and automated release workflow.

## [6.0.3] - 2026-07-01

### Changed

- 首个公开发布的 KimiCodeBoost 版本。本项目基于 [Superpowers](https://github.com/obra/superpowers) 仓库，针对 Kimi Code CLI 进行了全面适配、中文触发词优化与改进。
- Renamed bootstrap skill from `using-superpowers` to `using-kimicodeboost`.
- Removed agent-specific compatibility; plugin now targets only Kimi Code CLI.
- Replaced `.superpowers/` local state directory with `.kimicodeboost/`.
- Renamed `docs/superpowers/` to `docs/kimicodeboost/`.
- Renamed the brainstorming browser tool from "Visual Companion" to **"Visual Assistant"** and documented it in `README.md`.

### Removed

- Remote telemetry in the brainstorming visual assistant; it now displays only a local text label.
- Compatibility manifests and hooks for Claude Code, Codex, Cursor, OpenCode, Pi, and Gemini CLI.

[Unreleased]: https://github.com/jnlk-cn/KimiCodeBoost/compare/v6.0.3...HEAD
[6.0.3]: https://github.com/jnlk-cn/KimiCodeBoost/releases/tag/v6.0.3
