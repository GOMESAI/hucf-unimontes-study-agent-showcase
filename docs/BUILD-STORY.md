# Build Story (High-Level Engineering Summary)

> *A concise, recruiter-safe narrative rewritten from the author's private chronological engineering diary. Internal file paths, question content, prompts, and exam-calibration notes are intentionally omitted.*

---

### 1. Starting From a Real Shift-Work Problem
As a nursing technician working in critical care and surgical units, I saw how poorly generic AI chats serve hospital professionals studying between `12×36` shifts. They hallucinate statutory rules, confuse Technician vs. Nurse legal authority, and dump unmanageable review backlogs after a couple of busy days. Before wiring any LLM, I defined strict constraints: **two tracks only** (*Nursing Technician* and *Nurse*), honest **pre-edital** labeling (`2027` = possible forecast only), a **base-first** retrieval foundation, and zero-card hosting/AI choices accessible in Brazil.

### 2. Catching Real Regulatory Updates Early
Direct verification of official Brazilian nursing and civil-service sources surfaced major updates that older online summaries still get wrong — including **2024 professional council revocations** (staffing calculations and electronic nursing records) and a constitutional update overriding an older state-statute probation timeline. Rather than fixing these once in prose, I built **automated revoked-norm redirect guards** so outdated searches always warn the learner and surface current rules.

### 3. Practical Learning Flow & Automated Math Checks
Rather than dropping tired shift workers straight into hard questions, modules follow a structured sequence inspired by public language-learning pedagogy: **practical concept first → worked example → common traps → progressive 3-level practice (`Low→Med`, `Med→High`, `High→Very High`)**. All nursing dosage, drip-rate, and pediatric rehydration formulas were verified programmatically inside automated tests. Visual inspection of generated study PDFs also caught layout and draft-note defects that text-only tests missed.

### 4. Base-First Static UI & Security Hardening
Before enabling generative AI, I shipped a lightweight static interface (`HTML5`, `CSS3`, vanilla `ES Modules`) working entirely from a sanitized bundle with strict CSP (`script-src 'self'`). Headless browser QA caught subtle UX gaps (missing restore action for reported items, internal labels visible to students, a `favicon.ico` `404`, and responsive grid overflow risks). Client-side impersonation filtering for renameable study modes was hardened with **FNV-1a 32-bit hashes** to avoid shipping restricted terms in plaintext.

### 5. Live Pilot Deployment & First Benchmark Surprises
Deploying the live pilot on **Cloudflare Pages** (after moving past Cloudflare's unified Worker default UI) paired with **Workers AI**, **Groq Free** backup, and **Supabase** RLS validation surfaced four real-world lessons immediately:
- **Graceful failover worked on call #1:** When the primary Workers AI binding returned empty extracted content, the proxy transparently failed over to Groq Free with zero downtime; diagnostic reason codes were added safely to fix primary extraction next.
- **Data-API URL hygiene:** An accidentally appended `/rest/v1/` suffix on the Supabase URL was automatically caught by live config probing and hardened with origin normalization.
- **Natural-language retrieval recall:** One Portuguese grammar question failed strict token coverage despite a high IDF score — fixed with a guarded high-confidence term rule while keeping out-of-base refusals intact.
- **Mobile readability & exact citations:** Live responses revealed raw LaTeX formatting and minor citation-ID drift, immediately resolved via stricter prompt formatting rules and tighter benchmark scoring.

### 6. Production Debugging Wins & Next Steps
- **Workers AI primary unlocked live:** After adding safe key-only diagnostics, disabling unnecessary thinking tokens and parsing multi-block response shapes moved primary traffic onto Cloudflare Workers AI (`~11 Neurons`/answer, ZDR), keeping Groq Free cleanly as automatic backup.
- **Desktop blank screen root-caused & cured:** Cloudflare Pages *Pretty URLs* returns `HTTP 308` for `*.html`, which caused an earlier Service Worker precaching HTML to abort Chromium desktop navigations with `net::ERR_FAILED`. Moving to `sw.js v3` (bypassing navigations, `*.html`, and `/api/*` plus `no-store` headers on `/sw.js`) fixed it cleanly and was verified live across desktop views.
### 7. Restructuring Around Real Shifts, Mastery Gates & `2025` Revocations (`v0.5`)
- **4-week adaptive pilot:** Reorganized study into flexible `Mon → Fri` weeks (`S1: Level 1`, `S2: Level 2`, `S3: Level 3 Part 1`, `S4: Level 3 Part 2`) with an extended Thursday drill and a `Fri–Sun` assessment window. Every module opens with **"Você está no plantão?"** (`~40 min` compact vs. `2–3 h` extended, same teaching flow), storing pilot progress cleanly inside the existing RLS-protected JSONB checkpoint (zero SQL schema break).
- **Continued error study, shuffling & strict `> 80%` unlock:** Replaced raw error-ID tables with full-question remediation cards showing the exact missed option, grounded sources, worked example, personal cue, and retry/level/track links. Added **Fisher-Yates shuffling** for questions and safe alternatives (protecting cross-letter wording while keeping canonical answer keys intact), a strict **`> 80%` rule** (`8/10` stays locked; `9/10` and `9/11` unlock) and an honest **`Ranking & Níveis`** panel (personal Top 10, zero fake peers).
- **Another live revocation caught:** Expanding into wound care surfaced **`COFEN 567/2018` → revoked by `COFEN 787/2025`**, added as two **track-isolated redirect guards** alongside `2025–2026` immunization, obstetrics, and newborn guidelines — verified by **`53` passing checks** (`0` QA gate errors).

### 8. Official Nursing Acronyms, AHA 2025 & Knowing When to Freeze (`v0.5.4-pilot-freeze`)
- **Gap audit & clinical/resuscitation upgrades:** A literal keyword audit revealed missing coverage in critical care, hand-hygiene timings, and endemic infectious diseases, prompting high-priority expansion plus a dedicated **AHA 2025** BLS/ALS study day respecting Technician vs. Nurse legal boundaries.
- **Stopword-safe acronym assimilation:** Built a **`106`-entry** official acronym glossary linked to public Brazilian repositories (**BVSMS/MS**, **COFEN**, **ISMP Brasil**, **EBSERH**), enforcing uppercase-only matching on `2`-letter codes (preventing common Portuguese prepositions from colliding with medical acronyms) and passing decoded hints + ISMP safety warnings directly into grounded AI prompts.
- **Refusal threshold caught by automated tests:** Adding verified content shifted BM25 IDF weights just enough for an out-of-base query to score above `6.0`; the automated refusal gate caught it immediately, prompting recalibration to **`7.0`** while preserving rare-term recall.
- **Intentional pilot freeze (`PR-16`):** Rather than endlessly adding themes before real learner feedback, I froze scope at **`v0.5.4-pilot-freeze`** for the `4`-week pilot and ran a local capacity simulation (`4` weeks vs. `4–6` months) to plan post-pilot variant scaling and cache capacity objectively.

### 9. Owner Observability, Living Triad Seal & Pilot Readiness (`v0.6.2`)
- **Final-period review & honest scoping (`PR-17`):** Structured the final cycle of both the `4`-week pilot and future `6`-month semester as a full-scope comprehensive review while keeping out-of-scope tertiary topics superficial/locked.
- **Zero-hardcoded-email admin mode & failure alerts:** Built a hidden Developer Mode verified strictly server-side with daily/weekly/monthly native SVG charts, inactivity pause monitoring, and PII-scrubbed client/API error triggers (redacting emails, IDs, phone numbers, and tokens before storage).
- **Double-layer nickname safety & official-launch email gate:** Replaced plaintext client-side profanity regexes with FNV-1a 32-bit hashes paired with server-side database checks, kept collective ranking blocked during validation (personal SVG evolution chart active), and wired an email-verification gate/resend flow ready to flip on with custom SMTP at launch.
- **Featherweight mobile UX:** Converted the official `1600×1600` (`338 KB`) Triad artwork into circular WebP emblems (`3.5 KB` / `17.0 KB` / `48.6 KB`), synchronized GPU-only halo animations to local `pt-BR` speech synthesis (`prefers-reduced-motion` aware), added a compact header clock, personalized greeting (`Bom dia / Boa tarde / Boa noite`), and a `5`-step guided tour — reaching **`74`** passing automated checks (`0` QA errors).

### 10. Remaining Steps
- Run the pilot SQL migrations in Supabase, enable the owner account UID via the dashboard SQL Editor, collect real-device feedback from nursing colleagues over `4` weeks, review remaining full-text official source PDFs, enable mandatory email confirmation with custom SMTP before public launch, and execute a versioned remap once the official *edital* is published.
