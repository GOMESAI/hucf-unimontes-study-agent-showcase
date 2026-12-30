# Showcase Changelog

All entries record **public showcase changes** only, referencing the **private production commit (short hash)** they were derived from.

## `2026-12-30` — `v0.5.4-pilot-freeze`: Critical Care/IDs, AHA 2025 Day, Official Acronym Glossary & 4–6 Month Simulation *(private source: `b9f9e67`)*
- Updated [`README.md`](./README.md), [`README.pt-BR.md`](./README.pt-BR.md), [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md), and [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md) to reflect the **4-week pilot freeze (`PR-16` immutable base methodology)**, **`55`** official public sources, **`106`** curated official health/nursing acronyms (stopword-safe BM25 expansion, `7` ISMP Brasil high-risk warnings, `2` ambiguous-acronym guards, and grounded AI prompt hints), dedicated **AHA 2025** BLS/ALS study day, recalibrated BM25 refusal floor (`7.0`), **`sw.js v8`**, **`64`** passing private checks, and quantitative `4`-week vs. `4–6` month capacity simulation summaries (zero commercial items, prompts, PDFs, or SQL copied).

## `2026-12-29` — `v0.5` 4-Week Shift Pilot, Anti-Memorization, Wound Care & Maternity Expansion *(private source: `a0d0999`)*
- Updated [`README.md`](./README.md), [`README.pt-BR.md`](./README.pt-BR.md), [`docs/METHODOLOGY.md`](./docs/METHODOLOGY.md), and [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md) to reflect the **4-week Mon–Fri pilot** with `"Você está no plantão?"` adaptive pacing (`~40 min` vs. `2–3 h`), **continued error-study remediation**, **Fisher-Yates anti-memorization shuffling** (canonical key preservation), strict **`> 80%` level-unlock gate**, honest **`Ranking & Níveis`** panel (zero fake peers), **7 track-scoped revocation guards** (catching `COFEN 567/2018 → 787/2025`), updated clinical coverage summaries (2025–2026 updates, wound care, hospital immunization, obstetrics, and newborn care — high-level only, zero commercial items copied), **`sw.js v4`**, and **`53`** passing private checks.

## `2026-12-29` — Stage 4 Live Completion & Desktop SW Hotfix *(private source: `88b2eac`)*
- Updated [`README.md`](./README.md), [`README.pt-BR.md`](./README.pt-BR.md), [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md), and [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md) to reflect verified live **Workers AI** primary (`~11 Neurons`/answer, zero fallback), opt-in base-first AI UI, turn-based local voice (`TTS`/`STT` with mandatory editable preview; server Whisper gated), optional zero-CDN **Supabase RLS** sync, **`44`** passing private checks, and the **Service Worker `v3`** fix for Cloudflare Pages `308` Pretty URLs.
- Refreshed `assets/screenshots/app-memory-desktop.png` (still empty/fictional state, zero student data) showing the optional Supabase sync card.

## `2026-12-29` — Initial Public Showcase Release *(private source: `c750323`)*
- Published English-first [`README.md`](./README.md) and Portuguese companion [`README.pt-BR.md`](./README.pt-BR.md) with live pilot link (`https://hucf-unimontes-study-agent.pages.dev`) and honest pre-edital notices.
- Added [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) (Mermaid system diagram, Cloudflare Pages + Workers AI + Groq fallback + Supabase RLS overview), [`docs/METHODOLOGY.md`](./docs/METHODOLOGY.md) (Triad governance, validation approach, versioned *edital*-remap lifecycle), [`docs/SECURITY-OVERVIEW.md`](./docs/SECURITY-OVERVIEW.md) (CSP, zero-secret policy, LGPD posture), and [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md) (high-level rewritten narrative).
- Added `5` fictional / empty-state UI screenshots under `assets/screenshots/` (zero student data, zero commercial question-bank items).
- Added viewing/evaluation-only [`LICENSE`](./LICENSE) (no open-source reuse grant).
- Deliberately withheld all commercial study content, question bank, PDFs, prompts, production source code, database SQL, internal exam parameters, and secrets.
