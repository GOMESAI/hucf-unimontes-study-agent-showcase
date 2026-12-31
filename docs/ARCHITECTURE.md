# Architecture Overview

> **Live Pilot:** https://hucf-unimontes-study-agent.pages.dev *(pre-edital, in development)*  
> *High-level conceptual view only — production source code, prompts, and database SQL remain private.*

---

## System Diagram

```mermaid
flowchart TB
    subgraph Client["Student Device (Mobile-First Static PWA Shell)"]
        UI["Static Front End\n(HTML5 / CSS3 / Vanilla ES Modules)"]
        LOC["Local Study State\n(Offline-Friendly Resume, Export & Wipe)"]
        RET["Client-Side Lexical Retrieval\n(Track Isolation + Revoked-Norm Guards)"]
    end

    subgraph Edge["Cloudflare Pages (Edge & Serverless)"]
        HDR["Strict Security Headers\n(CSP script-src 'self', connect-src supabase, DENY, HSTS, microphone=(self))"]
        ASK["Server-Side Ask Proxy\n(Same-Origin, JWT + Single-Session 401 + Pilot 403 Gate, PII Scrub)"]
        CFG["Runtime Public Config Endpoint\n(Boolean Flags + Public URL/Key Only)"]
        STT["Gated Voice STT Endpoint\n(Disabled by Default — Turn-Based Cascade Plan)"]
    end

    subgraph AI["AI Resilience Cascade (Zero-Card Free Tiers)"]
        WAI["Cloudflare Workers AI Binding\n(Primary — Zero Data Retention / No Training)"]
        GQ["Groq Free Tier\n(Automatic Backup LLM & Planned Whisper STT)"]
    end

    subgraph DB["Supabase Free (Optional Auth & Cross-Device Sync — Zero-CDN Fetch Client)"]
        AUTH["Email Auth + Admin MFA (TOTP)"]
        RLS["Row-Level Security\n(Owner-Only Policies + LGPD Erasure)"]
    end

    UI --> HDR
    UI --> LOC
    UI --> RET
    UI --> ASK
    UI --> CFG
    UI -. "gated (future)" .-> STT
    ASK --> WAI
    WAI -. "fallback on error/empty" .-> GQ
    GQ -. "fallback on limit/outage" .-> RET
    STT -. "planned (future)" .-> GQ
    UI -. "planned sync" .-> AUTH
    AUTH --> RLS
```

---

## Architectural Design Choices

1. **Base-First Before Generative AI:** Every question goes through lexical retrieval and track filtering **first**. When no verified official chunk meets the relevance threshold, the server refuses immediately without invoking an LLM — preventing hallucinations and conserving daily free quotas.
2. **Zero-Card, Privacy-Respecting Free Stack:**
   - **Cloudflare Pages** hosts static assets globally with commercial use allowed and zero server management.
   - **Cloudflare Workers AI** serves as the primary model binding (ZDR, no training on Free tier, hard daily Neuron cap with zero surprise billing).
   - **Groq Free** acts as automatic failover when the primary model fails, returns empty content, or hits capacity (no training by default).
   - **Supabase Free** provides PostgreSQL, Auth, and strict owner-only Row-Level Security without requiring a credit card during pilot validation.
3. **Resilient Degradation (4-Layer Failure Margin):**
   - If the primary AI provider fails → automatic fallback to the backup provider.
   - If both AI providers hit quota or timeout → graceful fallback to verified local base excerpts (`base_only`).
   - If browser storage is wiped or exported → clean LGPD JSON/CSV export and full reset remain instant.
   - **Planned voice option:** Turn-based only (`SpeechSynthesis` local TTS + push-to-talk STT cascade with **mandatory editable transcript confirmation** before sending, zero raw audio persisted, and full text fallback).
4. **Public-Safe Runtime Configuration Only:**
   - Only intentionally public non-secret configuration (`SUPABASE_URL`, publishable browser key guarded by RLS, and capability booleans) is ever returned to browsers.
   - Server-side credentials (such as `GROQ_API_KEY`) live solely in encrypted Cloudflare Pages environment bindings — never in Git, static bundles, or logs.
   - **Workers AI primary extraction verified live:** Supporting multi-block OpenAI-style responses and disabling unnecessary reasoning tokens dropped fallback rate to zero (`~11 Neurons`/answer on the pilot test).
   - **Service Worker `v39` safety & lean mobile budget:** Navigation requests (`mode === "navigate"`), `*.html`, and `/api/*` bypass caching completely so Cloudflare Pages `308` Pretty URLs never trigger Chromium `net::ERR_FAILED` blank screens. Static cache stores only the compact shell plus lightweight `96px`/`256px` circular WebP Triad emblems (`512px` watermark artwork stays excluded from offline precache). Only the single movable floating orb animates while AI/TTS runs (fixed seals remain static, minimizing GPU/battery load). Mobile navigation uses a compact `123px` auto-height row with `‹`/`›` scroll arrows, a persistent scroll/selection rail, and a centered active tab, plus `ResizeObserver` + `visualViewport` zoom mitigation without blocking accessible pinch-zoom. Tracks use a strict single-week accordion with a separated guide stage, and the notebook supports full state-preserving round trips to matching HTML guide sections (`0` data mutations).
   - **Hard-locked auth, single-active-session & 4-week pilot gate:** Unauthenticated visitors see only the public cover (`#login` / `#cadastro`, neutral track selection only). The AI proxy validates the caller's Supabase Auth JWT (`401`), single-active-session token hash (`401 session_superseded` — newest sign-in wins atomically via monotonic epoch, zero IP-only blocking), and server-side `28`-day / early-completion pilot window (`403` when ended, admin exempt from expiry only) using solely the caller's JWT — never privileged backend secrets.
   - **Server-gated owner observability & sanitized failure alerts:** Administrative views stay hidden behind a server-side privilege check (zero hardcoded emails in client code), rendering daily/weekly/monthly native SVG telemetry charts, Free-tier inactivity pause tracking, pilot-window status, and PII-scrubbed client/API error alerts with rate-limiting and one-click resolution.
   - **Acronym-aware base-first RAG:** A curated **`123`-entry** official acronym glossary expands `3+`-letter codes case-insensitively and `2`-letter codes uppercase-only before BM25 ranking (recalibrated `7.0` strong-hit refusal floor), surfaces `7` `ISMP Brasil` unsafe-abbreviation alerts and `2` ambiguity guards, and injects structured `glossaryHints` into grounded LLM prompts.
   - **Zero-CDN Supabase sync (debounced, offline queue & LWW):** Client sync uses pure `fetch`, `sessionStorage` tokens, a local weak-password denylist (`min 10 chars`), a `2.5s` debounced queue with exponential backoff (`5s / 15s / 45s`), per-record *last-write-wins* merging (`updated_at`), visible header sync state (`Salvo` / `Salvando…` / `Pendente` / `Offline`), complete device wipe on logout, owner-RLS tables with explicit least-privilege `GRANT`s (`10` versioned migrations), aggregate Owner-Mode behavioral analytics, change-only daily Top-10 rank notifications, and a single-click LGPD cloud erasure RPC.
5. **Strict Static-Asset Discipline:** Zero inline scripts, zero inline event handlers, zero external tracking scripts, and zero third-party runtime Python packages (`Python 3.12 stdlib` for the private build/QA pipeline).
