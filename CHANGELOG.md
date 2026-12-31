# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

0.1.3：模板墙扩到 1084 条，新增「赛博霓虹电路字·UPDATE NOW」英文海报模板（含实测样图）。修了两处旧问题：更新文案错误处；`prompt_wall_adapt` 从结构化 JSON 提取画面描述时会丢掉字面标题，现在会把 `text` 字段原样带上。

## [0.1.3] - 2026-12-31

### Added

- 自制模板 自制海报01: stylized single-line English neon-circuit poster (`UPDATE NOW`), with local sample thumbnail and wide letter spacing in cyan/magenta matching the base illustration.

### Fixed

- Stale entry count (1083) in `package.json`, `README.md`, `docs/DETAIL.md`, `locale/*.json`, `UPSTREAMS.md`, `index.js` and `smoke-host.mjs` now matches the bundled 1084 entries.
- `prompt_wall_adapt` no longer drops literal `text` fields when extracting a scene description from a structured JSON spec; exact headline copy is appended for text-rendering targets.
- Removed leftover gold color and duplicate palette entries from 自制海报01.

## [0.1.2] - 2026-12-13

### Added

- 6 in-house templates, `lib` marked 自制: category 视频封面 (封面T1–封面T5: gruvbox data card, Catppuccin cartoon lettering, dark-green causal infographic, Tokyo Night lab illustration, Solarized 3D checklist) and 技术图表 (流程T9 generation flowchart). Prompts are model-agnostic with quoted-literal labels; thumbnails are local sample renders.
- Validated on four local image models (H3-Image, Qwen-Image-2.1, Ming-Design, Ideogram 4.6; 36 renders, seed 7): large-label text passes verbatim checks on all four engines; dense small CJK text (subtitles, terminal lines) stays unreliable on non-H3 engines, keep those slots short or empty when switching models.

## [0.1.1] - 2026-11-22

### Changed

- Re-categorized entries that did not match upstream, added new categories
  and re-filed the affected templates.

## [0.1.0] - 2026-11-21

Initial release.

### Added

- Prompt wall in the DSH sidebar: 1077 community image-generation prompt
  templates with example thumbnails, masonry layout at native aspect ratios,
  sticky search/filter bar, category dropdown, favorites, inspire mode
  (24 random draws), and a per-open default view setting.
- Template detail: two-column layout on wide screens, click-to-zoom lightbox
  scaled to the viewport, click-any-code-to-copy.
- `prompt_wall` agent tool: search / get / categories / favorites over the
  bundled data. No network at runtime.
- `prompt_wall_adapt` agent tool: normalizes a template for a target model
  (`qwen-image`, `h3-image`, `gpt-image`, generic). JSON structured specs are
  extracted into a scene description for text-rendering models and kept
  intact for `gpt-image`; `{argument}` slots take defaults or user values.
- In-panel help page (pick → generate → adapt → copy → favorite → share)
  and a compliance footer listing per-source licensing.
- Data: `data/entries.json` (1077 entries, nine upstream repos) plus local
  thumbnails under `data/thumb/`; per-source license texts under
  `licenses/upstream/` with `UPSTREAMS.md` as the index. Entries from one
  upstream whose LICENSE file 404s are not distributed.
- Smoke tests: `smoke-host.mjs` (routes, tools, adaptation, paging,
  settings) and `smoke-client.mjs` (fake-React render, wall, favorites,
  help).
