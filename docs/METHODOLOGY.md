# Engineering Methodology & Triad Governance

> **Status:** `IN DEVELOPMENT` — *official Triad seal integrated (`2026-12-30`); canonical rules `PR-01..PR-22` + `5` blocking gates enforced in CI.*

---

## 1. Triad Governance (Functional Separation of Duties)

Rather than letting a single workflow write, approve, and publish unverified content, development is divided into three explicit gates plus owner sign-off:

| Role | Responsibility | Authority Boundary |
| :--- | :--- | :--- |
| **Ptah (Builder)** | Builds ingestion, retrieval, PDF generation, front-end views, and serverless proxy stages. | Cannot self-approve clinical accuracy, privacy, public copy, git pushes, or launch. |
| **Ma'at (Auditor with Veto)** | Runs automated checks on citations, track boundaries, revoked norms, CSP hygiene, secret leaks, and originality. | Any veto blocks progression or publication until fixed and re-tested. |
| **Thoth (Explainer & Memory)** | Produces plain-language PT-BR rationales, versioned changelogs, and provenance-tagged diary records. | Preserves historical decisions additively — never rewrites past errors away. |
| **Project Owner (Human Control)** | Nursing domain check, stage-gate approval, sole authority for commits, pushes, cloud secrets, and showcase sync. | Required explicitly before any production deploy or public showcase update. |

---

## 2. Core Engineering Rules (Summary)

- **Source-Anchored Accuracy:** Every factual study item and answer must cite an active official public source. Revoked or superseded norms trigger explicit redirect alerts instead of being taught as current.
- **Honest Refusal Over Guessing:** Out-of-base queries and unpublished exam parameters (cutoff scores, future exam board, syllabus weights) are refused transparently.
- **Strict Two-Track Separation:** Technician-only items cannot claim nurse-exclusive tags, and nurse-exclusive context cannot leak into technician retrieval.
- **Zero-Backlog Shift Design:** Daily spaced-review queues are hard-capped (`15` items/day) and simulations save incrementally on every click to tolerate interruptions and weak hospital connections.
- **Simulation Integrity:** Timed simulations lock hints and answer keys while the clock runs and label results clearly as `SIMULAÇÃO`.
- **Anti-Copy & Originality:** Study items, explanations, and summaries are authored originally; commercial third-party materials are never cloned.

---

## 3. Validation & Testing Approach

- **Automated Private Gate (`0` errors baseline) & CI:** Checks schema integrity, citation presence, revoked-norm guards, forbidden-term isolation, strict CSP (zero inline `<script>` / event handlers), canonical Triad rules (`PR-01..PR-22`, `5` blocking gates, governed 3-loop self-learning), secret patterns, fail-closed showcase leak scan, deterministic SSOT metrics, and SHA-256 manifest consistency.
- **Automated Test Suite (`153/153` checks passing, `0` failures):** Covers retrieval precision/refusal, strict track isolation across `7` revoked-norm guards, **`69`** active official sources (`43` flagged `needs_full_pdf_check`), **`97`** chunks, **`114`** unique commented items (`66` per track), **`29`** pre-exam PDF guides, **`102`** isolated post-launch staged items, programmatic clinical math checks, 4-week shift-pilot invariants, `> 80%` level gating, Top-10 daily notification (zero third-party exposure), RLS Dev analytics, `v39` admin-only `DEV` top bar + strict accordion + state-preserving study ↔ notebook round trip + teach-once & `standalone`-suppressed iPhone pin guide, `v38` persistent mobile tab bar + zoom hardening + real study panel + Thoth `Erros & Memória` redesign + landing deduplication, Part D plain-language tracks presentation (collapsible weeks, `4` tags, `19/19` `320–1366px` zero-overflow, zero data mutations), single living movable AI orb (fixed seals frozen), Florence Lamp `PD`/`PN` + `AUTO` clock theme, collapsible rail/mobile fold, single-active-session epoch enforcement, Stage 2 AI routing/exact-cache/circuit-breaker (`70/90/100%`), iOS/WebKit `v26a` voice safeguards + Stage 1 humanization, and zero-weakened-assertion CI hygiene.
- **Headless Visual Inspection:** Multi-viewport captures and rendered DOM verification under strict `script-src 'self'` CSP headers caught real layout, orphan-box, and missing-control issues before release.
- **Blind Live Evaluation:** A `20`-question blind Portuguese benchmark run against the deployed pilot tests factual grounding, revoked-norm traps, honest refusals, citation formatting, and automatic provider failover.

---

## 4. Versioning & Official *Edital* Remap Lifecycle

1. During the **pre-edital** phase, every study item and simulation carries a `pre_edital_simulation` marker.
2. When the official HUCF/Unimontes *edital* is published, the syllabus will be audited against the existing competency maps.
3. Items are mapped, updated, retired, or added in a **versioned release** recorded in the changelog — preserving prior audit trails rather than overwriting history silently.
