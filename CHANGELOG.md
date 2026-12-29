# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- OpenAI (ChatGPT/Codex) package now declares the existing Slice MCP server (`"mcpServers": "./.mcp.json"` in `.codex-plugin/plugin.json`). The portal rejected the previous package with "This package omits the plugin's existing MCP".

- OpenAI package 1.0.2 resolves the portal findings "App icon required" and "Incomplete review information": adds `assets/logo.png` (`interface.logo` / `interface.composerIcon`) and 5 positive + 3 negative review test cases.

- Claude plugin directory findings: set `privacyPolicyUrl` in `.claude-plugin/plugin.json` (`PRIVACY_URL_MISSING`) and moved the icon from `assets/logo.png` to `.claude-plugin/icon.png` (`ICON_PLACED_ELSEWHERE`). `scripts/build-release-codex.sh` still packages it as `assets/logo.png`, the path the OpenAI manifest names.

### Added

- `plugins/slice-global/.codex-plugin/plugin.json` and `scripts/build-release-codex.sh` so the OpenAI package is built from this repo instead of edited by hand.

### Changed

- App icon is now 1024×1024 (was 256×256; Anthropic's plugin directory asks for a square PNG of 512–2048 px). It is used in both the Claude and OpenAI listings.

- The OpenAI package version is no longer tied to the Claude plugin version; it is bumped per portal upload.

## [1.0.0] - 2026-05-19

### Changed

- **Renamed plugin** from `slice` to `slice-global` to use a brand-tied name (the unscoped `slice` namespace is shared with unrelated `slicejs` projects). MCP tools now appear under the `mcp__slice-global__*` prefix.
- Bumped to `1.0.0` for the first stable public release.
- Removed duplicate `version` field from the marketplace manifest plugin entry; `plugins/slice-global/.claude-plugin/plugin.json` is now the single source of truth.
- Marketplace `category` switched from `data` (not in Anthropic's official set) to `productivity`.
- Fixed `homepage` in `plugin.json` (was pointing at an unrelated `docs.slice.com` domain) to `https://github.com/Global-Slice/claude-plugin`.

### Removed

- `PreToolUse` hooks that injected per-call skill-loading directives. Claude Code already auto-invokes skills based on their frontmatter `description`, so the hooks were redundant token overhead.
- Unreferenced `assets/logo.png` (the plugin manifest schema has no icon field).

## [0.1.0] - 2026-05-11

### Added

- Initial public release: read-only Slice MCP plugin for Claude Code with 8 skills covering cap-table, securities, compliance, equity compensation, funding rounds, waterfall, workflows, and board presentation analysis.
