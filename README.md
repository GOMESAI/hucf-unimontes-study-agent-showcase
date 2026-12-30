# HUCF/Unimontes Study Agent — Architecture & Engineering Showcase

> **Live Pilot:** https://hucf-unimontes-study-agent.pages.dev *(live pilot — pre-edital, in development)*  
> **Portuguese companion:** [`README.pt-BR.md`](./README.pt-BR.md) · **Changelog:** [`SHOWCASE-CHANGELOG.md`](./SHOWCASE-CHANGELOG.md) · **License:** Viewing & evaluation only ([`LICENSE`](./LICENSE))

**Built by:** [Gabriel Gomes da Silva (`GOMESAI`)](https://github.com/GOMESAI) · [LinkedIn](https://www.linkedin.com/in/gabriel-gomes-599030142) — Nursing Technician (`CTI` & Surgical Unit, `UNIMONTES`, Montes Claros, MG) transitioning into Health Data & Software Engineering (`ADS`, `Unigranrio | Afya`).

---

## Honest Status & Scope Notices

- **Pre-edital pilot (`IN DEVELOPMENT`):** Targets the authorized public civil-service exam for **Hospital Universitário Clemente de Faria, Montes Claros, Unimontes (HUCF/Unimontes)**. Official exam notice (*edital*), exam board, syllabus, weights, and dates have **not** been published yet; **`2027` is only a possible forecast**.
- **Strictly two tracks:** **Nursing Technician** (*Técnico em Enfermagem*) and **Nurse** (*Enfermeiro*). Shared subjects are reused inside both tracks rather than split into an artificial third track.
- **No affiliation & no guarantee:** Independent project — **not** official HUCF/Unimontes, not affiliated with exam boards or prep courses, and makes **no approval guarantee**.
- **Showcase role:** This public repository documents the architecture, methodology, security posture, and fictional-data interface previews behind the live pilot. Production source code, content, prompts, and data stay in a separate private repository.

---

## Why This Exists (Beyond a Generic Chatbot)

Hospital shift workers (`12×36` schedules, night shifts, short breaks) face three recurring failures with generic study chats:
1. **Hallucinated rules & outdated norms:** Free-form chatbots mix up Technician vs. Nurse legal scopes or cite revoked professional resolutions as current.
2. **Broken continuity & review backlog:** Traditional apps dump overwhelming overdue queues after consecutive shifts instead of resuming precisely where the learner stopped.
3. **Premature cost & privacy exposure:** Calling expensive LLMs or collecting personal data before validating verified source grounding creates avoidable LGPD and budget risk.

This system takes a **base-first** engineering approach: verified official sources, deterministic retrieval with honest refusal, automated quality gates, and strict security headers come **before** generative AI.

---

## Key Features (For Recruiters & Product Reviewers)

- **Two role-isolated tracks:** *Nursing Technician* and *Nurse* — strict retrieval filtering prevents nurse-exclusive scope from leaking into technician study sessions.
- **Renameable study modes:** **Mentor** (structured hints before answers, gap diagnosis) and **Study Buddy** (*Colega de Estudos*, collaborative step-by-step recall). Custom display names are strictly validated against institution/impersonation abuse and alter label only — never accuracy rules.
- **Resume-where-you-left-off & 4-week shift pilot (`Mon → Fri`):** Single persistent learner checkpoint (`Continue de onde parou`) across a flexible 4-week pilot (`S1: Level 1`, `S2: Level 2`, `S3: Level 3 Part 1`, `S4: Level 3 Part 2`) with a **mandatory in-module shift check-in** (*"Você está no plantão?"* — `~40 min` compact vs. `2–3 h` extended, same teaching method), 3 weekly drills (3rd extended on Thursday), and a Friday–Sunday assessment window for `12×36` schedules.
- **Continued error study notebook:** Every miss records the exact option picked across both training and timed simulations, displays the full question stem and wrong choice, walks through a 4-step official-source remediation flow (with optional grounded AI explanation, TTS audio, and personal cue), and lets learners retry the exact question, jump back to the track module, or pick a level (highlighting where they missed).
- **Anti-memorization shuffling & strict `> 80%` mastery gate:** Fisher-Yates shuffling for question order (unseen → missed → passed) and safe alternative shuffling (auto-protecting cross-letter references while storing canonical keys), paired with a strict **`> 80%`** rule (minimum `8` distinct questions) to unlock the next level and an honest **`Ranking & Níveis`** panel (personal Top 10 preview — collective ranking intentionally locked until post-pilot launch, zero fake students).
- **Official nursing acronym glossary & safety alerts:** Curated **`123`** official Brazilian health/nursing acronyms linked to public government/council repositories (**BVSMS/MS**, **COFEN**, **ISMP Brasil**, **EBSERH**) with **safe case-aware BM25 query expansion** (2-letter codes require uppercase so Portuguese stopwords never misfire), **`7` ISMP Brasil "DO NOT USE" prescription alerts**, **`2` ambiguous-acronym context guards**, and runtime hints injected into grounded AI prompts.
- **Dedicated AHA 2025 resuscitation study day:** Structured across 3 progressive phases — **Phase 1 (BLS)** and **Phases 2–3 (In-Hospital ALS & Post-ROSC)** — integrated into Week 3 Wednesday under strict Technician vs. Nurse legal boundaries.
- **Immutable core methodology (`PR-16`), final-period review (`PR-17`) & locked post-launch staging (`v0.6.9`):** Content scope stays disciplined around the real hospital profile across **`69`** official public sources (with honest PDF-verification status flags) while keeping out-of-scope tertiary areas superficial/locked; the final cycle (**Week 4** in the `4`-week pilot and **Month 6** in the future `6`-month semester) is always a **full-scope comprehensive review**. Future domain expansions are authored and structurally validated inside an isolated post-launch staging package (matching `same_level_group` rotation, `> 80%` mastery gate, and `4`-week duty/home plans) without mutating the active pilot bundle.
- **Personal ranking + native SVG evolution chart (collective ranking locked):** Displays a clean local/personal preview chart (`80%` dashed threshold, zero CDN) while collective leaderboards stay intentionally disabled until post-pilot launch (zero fake students).
- **Privacy-first registration (`18+`), hashed nickname filter & LGPD telemetry:** Optional email/password signup enforces adult age gating, versioned consent (`pilot-v1.0`), double-layer nickname safety (FNV-1a hashes client-side with zero plaintext slurs + server-side database rules), and minimal visibility-aware dwell telemetry (zero raw IP, zero free search text). Email confirmation flag + resend flow are ready to enforce globally at official launch.
- **Server-gated owner observability & failure-alert triggers:** Hidden Developer Mode unlocks exclusively through a server-side admin check (zero hardcoded emails in client code), surfacing daily/weekly/monthly native SVG usage charts, Free-tier inactivity pause monitoring, live API probes, and PII-scrubbed error/alert capture with one-click resolution.
- **Auth-gated study panel, server-side JWT & 4-week pilot window (`v0.6.4`):** Logged-out visitors view only the public pre-edital cover (optional neutral track selection carried into signup) and clear **`Entrar`** (`#login`) / **`Começar`** (`#cadastro`, `18+` adult signup with `10`-char minimum password, password reset, and email-confirmation resend) entry points. Deep links into the study workspace redirect cleanly back to login, and the AI proxy enforces server-side **Supabase Auth JWT verification (`401`)** plus a **server-enforced 4-week (`28`-day) / early-completion pilot lock (`403`)** with anti-tamper guards, **`7d`/`1d` expiry warnings**, and a friendly lock screen preserving all data with LGPD export/delete rights (admin accounts remain exempt for maintenance).
- **Debounced offline-first cloud sync & explicit logout wipe:** Signed-in progress syncs via a debounced (`2.5s`) queue with exponential backoff (`5s / 15s / 45s`), online auto-flush, and per-record *last-write-wins* (`updated_at`) conflict merging, displaying live sync state (`Salvo` / `Salvando…` / `Pendente` / `Offline`). Signing out wipes all account cache and queued markers from the device.
- **Single-active-session policy (`v0.6.8`, non-IP-based):** One active device/browser session per account (including admin accounts, which remain exempt from pilot expiry). Newest successful sign-in wins atomically via a monotonic session epoch (`SELECT ... FOR UPDATE`), storing only SHA-256 hashes of unpredictable tokens and random browser IDs (zero invasive fingerprinting, zero IP-only blocking). Older sessions are disconnected via server-side `401` checks on AI/API routes, load, tab focus, and `60s` heartbeats, displaying a friendly Portuguese notice while preserving saved progress and offering local draft JSON backup when unsaved work exists.
- **Living Triad seal, draggable Quick Hub, interactive tour, iOS TTS hardening & Dual Adaptive theme (`v0.6.7–v0.6.13`):** Official Triad artwork optimized to circular WebP (`96px = 3.5 KB`, `256px = 17.0 KB`) inside a pure-CSS obsidian-glass header (`Início` cue, header-only `Entrar`/`Começar` at `360px`, permanent **`PD` / `PN` nursing-shift theme toggle** (*Plantão Diurno* / *Plantão Noturno* with medical-cross sun/moon SVG icons, backed by a `1.2 KB` gzipped CSP-safe external script and `AA/AAA` tokens)), canonical HTTPS auth redirects (`/#login`, never `localhost`), **draggable floating Triad orb** (Pointer Events, viewport clamping, `safe-area-inset-bottom`, `↺ Canto` reset) opening a non-blocking **Quick Hub** (quick search/ask/local voice, 1-tap navigation, `PR-09` simulation guard), spotlight popup tour with audio toggle/resume, **iOS/WebKit-hardened `speechSynthesis`** (synchronous post-cancel speech on iOS, single long utterance, audio/mic cross-stop, `silent_playback` fast-end detection + default-voice retry, and async AI tap-highlight prompt), **continuous `STT`** (`resultIndex` accumulation, `2.4 s` silence finalize, premature-pause auto-restart, and guaranteed button reset), and **network-first `sw.js v24`** with `?v=22`–`?v=24` cache-busting, `SKIP_WAITING`, `no-cache` HTML/asset headers, and loop-guarded `controllerchange` auto-refresh across both cover and `/app` (lean gzipped assets, zero CDNs).
- **Spaced review (`24h / 7d / 30d`):** FSRS-ready scheduling schema with a **hard daily cap of `15` items** to eliminate shift-work guilt and backlog spirals.
- **Timed simulation (`SIMULAÇÃO`):** Locks hints and answer keys while the clock runs, saves answers incrementally on every click (reload-safe), and requires a post-simulation debrief targeting the weakest subject.
- **Official-source citations with honest refusal:** Every factual response cites verified public Brazilian sources. Below relevance thresholds — or when asked about unpublished exam rules — the system **refuses instead of guessing**.

---

## Architecture Overview

![Landing desktop preview with fictional example dashboard](./assets/screenshots/landing-desktop.png)

```mermaid
flowchart LR
    U["Student Browser\n(Mobile-First Static UI)"] --> CF["Cloudflare Pages\n(Static public/ + Security Headers)"]
    U --> API["Server-Side Functions\n(Same-Origin Proxy & Guardrails)"]
    API --> WAI["Cloudflare Workers AI\n(Native Binding — Primary, ZDR)"]
    WAI -. "automatic fallback" .-> GQ["Groq Free Tier\n(Backup LLM & Future STT)"]
    API -. "safe base fallback" .-> BASE["Verified Local Base\n(BM25 + Revoked-Norm Guards)"]
    U -. "planned sync (RLS)" .-> SB["Supabase Free\n(Auth + Strict Row-Level Security)"]
```

- **Hosting & Edge:** Cloudflare Pages serving a lightweight static front end (`HTML5`, `CSS3`, vanilla `ES Modules`, zero mandatory Node build step) paired with server-side Pages Functions.
- **AI Resilience Cascade:** Native `AI` binding (Cloudflare Workers AI primary, `@cf/google/gemma-4-26b-a4b-it`, Zero Data Retention / no training on Free tier, verified live at `~11 Neurons`/answer) → Groq Free backup (no training by default) → honest `base_only` fallback so studying never crashes on provider limits.
- **Database & Privacy:** Supabase Free with strict Row-Level Security isolating every learner row to its owner, plus right-to-erasure deletion flow, wired optionally via a zero-CDN fetch client (`sessionStorage` session only). Only intentionally public runtime configuration (`SUPABASE_URL`, publishable browser key) is surfaced to the client; server keys stay strictly inside Cloudflare encrypted environment bindings.
- **Turn-Based Voice:** Browser-native `SpeechSynthesis` (`pt-BR`) plus push-to-talk `STT` with mandatory editable transcript confirmation before sending and zero raw audio persistence (`microphone=(self)`). Server-side Whisper backup stays intentionally gated off until explicitly enabled (`VOICE_ENABLED`).

Deep dives: [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) · [`docs/METHODOLOGY.md`](./docs/METHODOLOGY.md) · [`docs/SECURITY-OVERVIEW.md`](./docs/SECURITY-OVERVIEW.md) · [`docs/BUILD-STORY.md`](./docs/BUILD-STORY.md)

---

## Engineering Method & Validation

- **Triad Governance (`IN DEVELOPMENT` — official Triad seal integrated `2026-12-30`):**
  - **Ptah (Builder):** Executes pipelines, retrieval, UI, and serverless proxy stages.
  - **Ma'at (Auditor with Veto):** Enforces automated checks on citations, track boundaries, revoked norms, strict CSP, secret scans, and originality — any veto blocks release.
  - **Thoth (Explainer & Memory):** Maintains plain-PT-BR rationales, versioned changelog, and chronological engineering diary.
- **Automated Verification (Private Repo Baseline):** **`109`** automated unit/integration checks passing alongside the Ma'at QA gate (`0` errors), covering **`69`** official public sources, **`7` track-scoped revoked-norm redirect guards** (including `2024–2025` nursing revocations), **`123`** official acronyms with stopword-collision guards and ISMP safety flags, recalibrated BM25 honest-refusal thresholds (`7.0` strong-hit floor), track isolation, programmatic clinical math checks, strict CSP hygiene, Service Worker **`v24`** network-first + `?v=22`–`?v=24` module/theme cache-busting + loop-guarded `controllerchange`, Dual Adaptive theme persistence & `44px` header toggle, header-only auth entry & canonical HTTPS redirects, auth-gated panel & server-side JWT `401` + 4-week/completion `403` enforcement, **single-active-session concurrency/epoch/isolation checks (`a`–`j`)**, iOS/WebKit-hardened TTS checks, debounced offline LWW sync + logout wipe, `12+` RLS-protected tables with explicit least-privilege `GRANT`s and transactional live verification scripts (`begin; ... rollback;`), interactive spotlight tour with audio toggle & resume, `> 80%` mastery logic, FNV-1a hashed nickname safety, server-gated admin RPCs (zero hardcoded emails), mobile payload budgets, showcase default-deny sync, and secret/leak scanning.
- **Live End-to-End Validation:** A `20`-question blind Portuguese benchmark run against the live pilot verified grounded responses, automatic fallback resilience (`17/17` grounded answered live via backup + `3` honest base-gate refusals; `19/20` clinically/legally accurate on first pass), followed by Workers AI extraction tuning (`primaryFallbackReason: null`, `~11 Neurons`/answer) and a live fix for Cloudflare Pages `308` Pretty URLs interacting with the Service Worker.
- **Versioned Remapping:** All educational items carry status flags (`pre_edital_simulation`) so publishing the official *edital* triggers a tracked, versioned remap rather than silent overwrites.

---

## Fictional-Data Interface Previews

All captures below show **only fictional example labels or empty initial state** — no real student name, email, progress, or commercial question-bank item is included.

| Mobile-like Narrow View (~496px headless) | Empty Workspace Home | Timed Simulation Entry | Empty Error & Memory Panel |
| :---: | :---: | :---: | :---: |
| ![Narrow landing](./assets/screenshots/landing-mobile-496px.png) | ![Workspace home](./assets/screenshots/app-home-desktop.png) | ![Simulation entry](./assets/screenshots/app-sim-desktop.png) | ![Error and memory](./assets/screenshots/app-memory-desktop.png) |

*(Note: headless browser viewport floor on Windows renders at `496px`; physical `~390px` mobile device validation is scheduled before open pilot expansion.)*

---

## What Is Intentionally Not in This Repository

To protect intellectual property, learner privacy, and security posture, this public showcase **deliberately excludes**:
- The commercial study content, original question bank, commentary, competency blueprints, and pre-exam PDF guides;
- RAG system prompts, benchmark item sets, model evaluation sheets, and internal exam-calibration notes;
- Production front-end source code, serverless API implementations, pipeline scripts, and automated test fixtures;
- Database schema SQL definitions, environment files, pricing hypotheses, and operational secrets.

This separation is an intentional engineering boundary: the private repository remains the single source of truth, and updates flow here **only** through an explicit default-deny allowlist with fail-closed secret scanning and human diff review before any push.

---

## Viewing & Evaluation License

This showcase repository is provided strictly for **viewing and technical evaluation by recruiters, hiring managers, and collaborators**. No open-source license is granted, and **no reuse, redistribution, or commercial use** of content, design, documentation, or branding is permitted without explicit written permission from the author. See [`LICENSE`](./LICENSE).
