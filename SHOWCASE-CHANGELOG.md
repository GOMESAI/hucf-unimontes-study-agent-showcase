# Showcase Changelog

All entries record **public showcase changes** only, referencing the **private production commit (short hash)** they were derived from.

## `2026-12-29` — Stage 4 Live Completion & Desktop SW Hotfix *(private source: `88b2eac`)*
- Updated [`README.md`](./README.md), [`README.pt-BR.md`](./README.pt-BR.md), [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md), and [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md) to reflect verified live **Workers AI** primary (`~11 Neurons`/answer, zero fallback), opt-in base-first AI UI, turn-based local voice (`TTS`/`STT` with mandatory editable preview; server Whisper gated), optional zero-CDN **Supabase RLS** sync, **`44`** passing private checks, and the **Service Worker `v3`** fix for Cloudflare Pages `308` Pretty URLs.
- Refreshed `assets/screenshots/app-memory-desktop.png` (still empty/fictional state, zero student data) showing the optional Supabase sync card.

## `2026-12-29` — Initial Public Showcase Release *(private source: `c750323`)*
- Published English-first [`README.md`](./README.md) and Portuguese companion [`README.pt-BR.md`](./README.pt-BR.md) with live pilot link (`https://hucf-unimontes-study-agent.pages.dev`) and honest pre-edital notices.
- Added [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) (Mermaid system diagram, Cloudflare Pages + Workers AI + Groq fallback + Supabase RLS overview), [`docs/METHODOLOGY.md`](./docs/METHODOLOGY.md) (Triad governance, validation approach, versioned *edital*-remap lifecycle), [`docs/SECURITY-OVERVIEW.md`](./docs/SECURITY-OVERVIEW.md) (CSP, zero-secret policy, LGPD posture), and [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md) (high-level rewritten narrative).
- Added `5` fictional / empty-state UI screenshots under `assets/screenshots/` (zero student data, zero commercial question-bank items).
- Added viewing/evaluation-only [`LICENSE`](./LICENSE) (no open-source reuse grant).
- Deliberately withheld all commercial study content, question bank, PDFs, prompts, production source code, database SQL, internal exam parameters, and secrets.
