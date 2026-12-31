# Security & Privacy Overview

> *High-level posture summary — omits concrete schema SQL, regex internals, and operational runbooks intentionally.*

---

## 1. Zero-Secret-in-Code Policy

- **No credentials committed:** API keys, database passwords, `.env` files, and privileged backend tokens never enter Git, static front-end bundles, or chat logs.
- **Cloud-native bindings:** Runtime secrets (such as backup LLM keys) live exclusively inside encrypted **Cloudflare Pages** environment bindings.
- **Fail-closed secret scanning:** Both the private QA gate and the **public showcase allowlist sync** run automated secret/email/path/internal-term scanners and abort immediately on any match.
- **Repository hygiene:** GitHub `Dependency graph`, `Dependabot alerts`, and `Dependabot security updates` are enabled on the private production repository (supplemented locally because native Secret Scanning is not included on Free private repos).

---

## 2. Front-End & Edge Hardening

- **Strict Content Security Policy:** `script-src 'self'` enforced via HTTP response headers — zero inline scripts and zero inline DOM event handlers anywhere in production pages.
- **Standard security headers active on the live pilot:** `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Strict-Transport-Security`, and `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`.
- **Voice gated by default:** Audio transcription endpoint fails closed (`403`) until explicitly enabled alongside deliberate `microphone=(self)` review. Raw audio is never stored.
- **Same-origin API checks & payload caps:** Server-side endpoints reject cross-origin `POST` requests, bound request sizes, sanitize outbound error codes, apply best-effort rate limiting, and mask common Brazilian PII patterns before outbound AI calls.
- **Safe custom-label validation:** User-chosen display names for `Mentor` / `Study Buddy` are checked synchronously with hashed blocklist tokens to prevent impersonation without shipping offensive or restricted strings in plaintext client code.

---

## 3. LGPD (Brazil — Law 13.709/2018) Posture

- **Data minimization:** Zero patient data, zero CPF/RG collection, zero banking details, and zero behavioral tracking ads.
- **Hard-locked workspace, single-active-session, JWT & pilot-window gate:** Anonymous visitors see only the public pre-edital cover (`#login` / `#cadastro`). Internal routes redirect back to login before loading study bundles; AI endpoints verify caller JWTs (`401`), server-side **single-active-session** SHA-256 token hashes (`401 session_superseded`, atomic monotonic epoch — newest sign-in wins, never IP-only blocking, no invasive fingerprinting), and the `28`-day / early-completion pilot lock (`403`, admin exempt from expiry while following the same 1-device rule) using only the caller's token — never privileged `service_role` keys.
- **Least-privilege table grants & anti-tamper guards:** Anonymous database access is revoked across all tables; authenticated users receive owner-RLS CRUD on study tables, `INSERT`-only on sanitized error telemetry, and zero direct grants on the admin allowlist, active-session table, or session audit log (RPC-only access). Database triggers prevent non-admin learners from extending expiry dates or reverting early completion. Soft session-replacement rate limiting (`12 / 10 min`) throttles abuse without permanently locking out legitimate device switches.
- **Local-first cache with explicit wipe & preserved LGPD rights:** While signed in, progress caches locally for offline resilience and syncs via a debounced retry queue (*last-write-wins* by `updated_at`); signing out wipes account cache, session tokens, and queue markers from the device. Study progress is never persisted for logged-out visitors, and pilot expiration never deletes learner data — export and erasure remain available on the lock screen.
- **High-level storage allocation (owner-RLS tables + least-privilege RPCs):** Credentials live solely inside managed authentication (`auth.users` hashed passwords); learner profile (incl. server-side 4-week window & per-track daily Top-10 check), pilot registration (`18+` + versioned consent), study history, support inbox (`SLA 48h`), in-panel notifications (direct read closed so admin sender IDs are never exposed), minimal dwell telemetry, exact technical AI cache (zero PII in SHA-256 keys), pseudonymous AI usage counters, and public chunk embeddings (`pgvector` `HNSW`) are isolated per owner via **Row-Level Security** (default deny, verified with a transactional two-user isolation test). Developer observability, sanitized error alerts, and aggregate behavioral analytics are gated strictly by a server-side admin check; one-click cloud erasure removes all user rows including telemetry events.
- **Legal basis, anti-derivation & international transfer:** Privacy notice explicitly documents LGPD legal bases (consent, service execution, legitimate security interest), anti-derivation posture (ranking collective hidden in pilot; Top-10 alerts return only the caller's position), and international edge/AI/DB processing (Cloudflare, Groq, Supabase) under minimization (zero name/email/password/health data sent to LLM APIs).
- **AI privacy alignment:** Primary free-tier inference (`Workers AI`) offers Zero Data Retention and no training on Free tier; backup (`Groq Free`) does not train on customer data by default.
- **Automated CI enforcement:** Private repository runs `qa_gate`, `unittest` (`153/153`), deterministic SSOT checks, and a fail-closed showcase leak scan dry-run on every push/PR.

---

## 4. Public Showcase Boundary

Updates to this public repository flow solely from an explicit **default-deny allowlist** inside the private repository. Every candidate sync is scanned for secrets, personal emails, internal exam parameters, and restricted paths, and requires **manual diff review and explicit owner approval** before pushing.
