# Promotion pack / 推廣包（draft only — not posted）

Prepared 2026-12-31. Nothing here has been posted, submitted, or pushed.
Static demo (after Pages publish): https://thorughbred78ai-svg.github.io/flagship-demo.html
Showcase: https://thorughbred78ai-svg.github.io/

## Existing awesome-list PRs (checked 2026-12-31, all open)

- awesome-gis#438 — Add taiwan-gis-ai
- awesome-rust-com/awesome-rust#197 — Add taiwan-gis-ai to Geospatial
- lianghsun/awesome-taiwan-project#30 — taiwan-gis-ai / taiwan-gov-data-mcp / taiwan-water-open-series
- ycsmiley/awesome-taiwan-mcp#3 — Add taiwan-gov-data-mcp

Do not chase maintainers. If a PR is closed for scope, do not resubmit the
same entry without a material change. Forks stay unarchived while PRs are open.

## Ready-to-submit one-liners (verify each list's format/licence first)

- [taiwan-geosecure](https://github.com/thorughbred78ai-svg/taiwan-geosecure) — Rust geospatial trust infrastructure: GeoTrust hash chains, catalog, processing, CRS, OGC foundations, evidence records and security gateway (MIT).
- [taiwan-water-hub](https://github.com/thorughbred78ai-svg/taiwan-water-hub) — Unified Taiwan water GIS: 16 categories, time series, indicators, OGC/WFS/WMS/STAC/PMTiles with evidence/datum/unit metadata (MIT).
- [taiwan-gis-ai](https://github.com/thorughbred78ai-svg/taiwan-gis-ai) — 114 Taiwan GIS layers with local Ollama Q&A and reports; data stays on device (MIT).
- [taiwan-gov-data-mcp](https://github.com/thorughbred78ai-svg/taiwan-gov-data-mcp) — 41 MCP tools for Taiwan government open data, incl. read-only DuckDB SQL (MIT).
- [taiwan-gov-application-portal](https://github.com/thorughbred78ai-svg/taiwan-gov-application-portal) — Search Taiwan government applications, similar services, checklists and official links; collects no personal data (MIT).
- [taiwan-visitor-portal](https://github.com/thorughbred78ai-svg/taiwan-visitor-portal) — Six-language visitor hub for Taiwan: transport, phrases, emergency, payment and GIS map (MIT).
- [taiwan-ai-knowledge-base](https://github.com/thorughbred78ai-svg/taiwan-ai-knowledge-base) — Local-first Rust RAG over a folder and allowlisted URLs, cited answers, no cloud path (MIT).

Candidate lists to check before submitting: awesome-rust (geospatial / MCP),
awesome-gis, awesome-mcp-servers, awesome-taiwan-project, awesome-taiwan-mcp,
awesome-rag / awesome-local-ai lists. Check contribution rules, alphabetical
order, description length, and whether self-submission is allowed.

## Show HN / Reddit draft (English)

Title: Show HN: 77 Taiwan open-data projects (71 MIT OR Apache-2.0 + 5 AGPL-3.0-only zh-TW apps) — local-first Rust, cannot_judge instead of fake answers

I built a suite of local-first Rust services for Taiwan open data: geospatial
trust (hash-chained evidence), a unified water GIS, GIS + local Ollama Q&A,
an MCP server with 41 government-data tools, a government-application finder
that collects no personal data, a six-language visitor hub, and a local RAG
knowledge base. Design rules across the suite: bind 127.0.0.1 by default,
socket activation with idle exit, evidence/datum/unit metadata, and
`cannot_judge` whenever data is missing — never presented as safe.
Static demo with screenshots and synthetic samples:
https://thorughbred78ai-svg.github.io/flagship-demo.html
Feedback welcome, especially on the GeoSecure evidence model and MCP tool design.

## 社群貼文草稿（繁中）

台灣開放資料專案 77 套（MIT OR Apache-2.0 雙授權 71＋繁中應用 AGPL-3.0-only 5＋Profile 1，逐套授權見展示站）：地理資安、水資源 GIS、本機 AI 問答、
政府資料 MCP、政府申請搜尋（不蒐個資）、六語旅客平台、本機 RAG 知識庫。
原則：預設只綁 127.0.0.1、資料缺漏標 cannot_judge 絕不假裝安全、AI 輸出附證據。
靜態 demo（截圖＋合成範例）：https://thorughbred78ai-svg.github.io/flagship-demo.html

## Shorts / video queue

- Done: GeoSecure EN Short with zh subtitles (v2, 19.62s) — upload unconfirmed.
- Next candidates: Water Hub (16 categories in one map), Gov Data MCP
  (41 tools for your agent), Visitor Portal (six languages + GIS),
  Knowledge Base (folder RAG, no cloud). Reuse the hot-Shorts template:
  2s hook, big captions, synthetic demo, cannot_judge callback, single CTA.
  Keep characters/music/diagrams original; disclose synthetic voice.

## Honest limits for every post

- Static demo has no backend/live data; full function runs locally.
- Not official, not certified; OGC conformance is not claimed.
- AI/model output needs professional/human final judgment.
- Do not paste secrets or personal data into demos or issues.

## S-tier internationalisation (2027-01-02, drafts only — not posted)

Focus four: taiwan-gov-data-mcp (41 MCP tools, crates.io + MCP Registry),
taiwan-geosecure (geospatial trust/evidence), taiwan-water-hub
(16-category water GIS, OGC/WFS/WMS/STAC), taiwan-gis-ai (local Ollama
GIS Q&A). Per-repo English drafts live in each repo's
`docs/PROMOTION-DRAFTS.md` (gov-data-mcp: `docs/DIRECTORY-SUBMISSIONS.md`).
Licence counts: public non-fork 77 = MIT OR Apache-2.0 雙授權 71 + AGPL-3.0-only 5
(spreadsheet/email/notes/pdf/presentation zh-TW apps) + 1 unlicensed
Profile README. Never describe the whole suite as MIT.
