# **PRD 1 — Implementation Plan & Scope (v1)**

## **Scope Summary**

Deliver a **web \+ mobile web** learning app with 3 modules (Variables, Loops, Events), hybrid 3D vignette intros, story lessons, interactive challenges, *guided* AI hints (no open chat), progress & rewards, snippets (local), PWA offline (free: lessons; premium: full), and parent link with weekly summary (in‑app \+ PDF). **Search** is deferred and limited to completed content later.

**Onboarding & accounts:** Device‑first, nickname \+ age gate, no email. Optional **Parent Link** via 6‑digit code/QR provides read‑only progress.

**Monetization:** Free core \+ Premium (unlimited hints, full offline, extra badges, early access to new modules, summary history). Payments via Stripe.

---

## **Content & Storage Clarification (MVP)**

* **Supabase** is used for **sync tickets** (`SyncInbox`), **Parent Link tokens**, **entitlements** (via Stripe webhooks), and **summary cache**.

* **Lesson content remains CDN‑served static JSON** (authored as YAML/Markdown → compiled to JSON) for the MVP; no database required for lessons.

## **Guiding Priorities**

1. **Simplicity \> breadth** — ship the core learning loop first.

2. **Local‑first, privacy‑first** — avoid PII; keep data on device by default.

3. **Deterministic before AI** — reduce bugs and flakiness; AI is an assist, not a gate.

4. **Delight with small 3D** — tiny vignettes for wow, but keep perf safe for mobile.

---

## **Phased Plan (ordered for scalability & low bug‑risk)**

### **Phase 0 — Foundations (1–2 weeks)**

**Outcomes:** Shared design language, performance guardrails, content format.

* Design tokens \+ component inventory (buttons, inputs, dropdowns, cards, toasts, progress).

* Editor theme (dark, readable); Monaco integrated.

* Content schema (dialogue, code‑demo, challenge, roblox‑try) \+ authoring checklist.

* Perf budgets: vignettes ≤25k tris; ≤512px textures; no heavy post‑FX.

* Tech spikes: PWA install banner; QR/code generation & scanning.

* CI/CD with preview deploys; basic Lighthouse on PRs.

### **Phase 1 — Core Learning Loop (2–3 weeks)**

**Outcomes:** Playable end‑to‑end module.

* Lesson Player renders JSON steps; persists progress per device; resume works.

* Deterministic validators: variables present & numeric; for loop 1..N; ClickDetector:Connect pattern.

* Challenge UX: Check → pass/fail messages; Need a nudge entry point (no AI yet).

* Snippets Library (local IndexedDB): create/edit/delete/duplicate; tags; last updated.

* Progress, XP, badges v1; celebration UX; streaks counter.

* “Try it in Roblox Studio” notes per challenge.

### **Phase 2 — AI & Offline (1–2 weeks)**

**Outcomes:** Safe, bounded assistive AI \+ offline foundation.

* API endpoints with strict prompts: tiered hints (level\_1, level\_2, reveal), explain‑like‑I’m‑9, feedback.

* Guardrails: max lengths, topic scoping to current lesson, profanity filter, rate limits.

* Daily hint quota (free 3/day; premium unlimited) with clear UI.

* PWA caching: lesson text/media offline; offline banner & retry states.

### **Phase 2.5 — Commerce & Upsell (addendum)**

**Outcomes:** Stripe‑backed Premium with minimal data collection.

* Feature flags for Premium (unlimited hints, full offline, extra badges, early access).

* Stripe products & prices; hosted Checkout; success/cancel routes.

* Webhooks: grant/revoke entitlements idempotently; local receipt token; restore via Parent Link or device.

* Upsell surfaces: after Variables completion, on daily hint limit, on entering a premium module.

* Legal copy in checkout; Stripe Tax \+ SCA enabled.

### **Phase 3 — Parent Link & Weekly Summary (1–2 weeks)**

**Outcomes:** Safe parent visibility; still account‑less for kids.

* Generate/link via 6‑digit code/QR; 15‑minute expiry; revoke at any time.

* Parent read‑only dashboard (modules, badges, recent attempts, hint usage).

* Weekly summary view (last 7 days) **\+ downloadable PDF** (no email in MVP).

### **Phase 4 — Polish & Launch (1–2 weeks)**

**Outcomes:** Delight, accessibility, reliability.

* 3D vignette per module; audio cues; haptics on supported devices.

* Accessibility passes: reduced motion, high contrast, dyslexia font toggle.

* QA device matrix; perf budgets; analytics (privacy‑first) enabled.

*Total MVP timeline: \~6–9 weeks; phases can parallelize partially.*

---

## **Done Criteria (per phase)**

* **P0:** Tokens, schema, 1 vignette prototype approved; CI green.

* **P1:** One full module playable end‑to‑end; validators hit ≥90% of test bank.

* **P2:** AI endpoints pass guardrail tests; free/premium hint quotas enforced; offline banner works.

* **P2.5:** Stripe Checkout live in test mode; entitlements issue/revoke idempotently; restore works.

* **P3:** Parent link flows (create/link/revoke) reliable across devices; summary PDF exports under 1s.

* **P4:** Lighthouse PWA ≥90; vignette FPS ≥50 on mid‑phones; zero P0 bugs.

---

## **Non‑Goals (MVP)**

* Email‑based accounts, teacher dashboards, social sharing/community, real execution of Luau in‑browser, forums/chats, open‑ended AI chat.

---

## **Risks & Mitigations (Implementation‑focused)**

* **AI instability:** Strict prompts, clamp outputs, deterministic checks first.

* **Mobile perf:** Asset budgets, lazy‑load vignettes, fallback 2D poster, reduced‑motion.

* **Children’s privacy:** Local‑first storage; no PII; short‑lived tokens; parent view read‑only.

* **Payments edge cases:** Idempotent webhooks; 48‑hour grace on payment\_failed; restore flow tested.

---

## **Dependencies & Interfaces**

* **Content team** delivers lesson JSON \+ review pass weekly.

* **Design** supplies tokens, component specs, vignette art direction.

* **Payments** needs Stripe account, products/prices, webhook endpoint.

* **Legal** provides privacy/terms/refund language (kid‑readable summary).

---

## **Analytics (privacy‑first)**

* Key events: lesson\_step, challenge\_checked, hint\_requested, upgrade\_view, plan\_selected, checkout\_started/succeeded.

* Local opt‑out toggle in Settings; no PII logged.

---

## **Rollback & Recovery**

* Blue/green or previous build rollback path.

* Feature flags for AI endpoints and Premium gating.

* Service worker versioning; cache busting on release.

---

## **Content Update Lifecycle (MVP)**

**Goal:** Ship lesson/content changes without redeploying the app code while keeping updates safe, cache‑friendly, and rollbackable.

### **Source → Build → Publish**

* **Authoring:** Creators edit **YAML/Markdown** → CI compiles to the app’s **JSON schema**.

* **Manifest:** CI updates a versioned **`content/manifest.json`** (includes `contentVersion`, file checksums/URLs, `schemaVersion`, `minimumAppVersion`).

* **CDN:** Lessons/assets are uploaded with **hashed filenames** and long‑cache headers (`Cache‑Control: public, max‑age=31536000, immutable`).

### **App behavior**

* On **app start** and when returning to **Home**, the app (and service worker) **fetches the manifest**.

  * If **version changed**, it downloads **only changed files**, caches them, and marks **“update ready.”**

  * If the learner is **mid‑lesson**, we **don’t hot‑swap** content. Show a small **“New content available”** toast; apply on **next navigation** or soft refresh.

* **Offline users** keep using cached content and update automatically next time they’re online.

### **Caching & TTLs**

* **Manifest TTL:** short (60–300s) with `stale‑while‑revalidate` to avoid thundering herds.

* **Assets/Lessons:** immutable hash URLs; the service worker cleans up old versions during the next activation.

### **Rollback**

* **Instant rollback** by pointing the manifest to the previous **`contentVersion`** (no code deploy). Clients pick it up on next start/navigation.

* Keep at least **2 previous manifest versions** available for safe fallback.

### **Schema changes (breaking vs non‑breaking)**

* Each manifest includes **`schemaVersion`** and **`minimumAppVersion`**.

* If content requires a newer app, show **“Update required”** (light refresh prompt). Avoid shipping breaking changes mid‑stage; batch them with app releases.

### **QA & Safety Gates (content only)**

* **Preview manifest** on staging; reviewers verify lessons render and validators pass.

* CI **content lint:** schema required fields, reading level, length limits, forbidden words.

* CI **validator coverage:** ensure deterministic checks exist for each challenge.

* **Perf guardrails:** asset size limits; 3D poster present for each vignette.

### **Observability**

* Emit `content_version_loaded`, `manifest_fetch_ok/error`, `content_download_error` (no PII).

* Alert if manifest fetch fails \> **2%** over 15 min or if asset download errors spike.

### **Edge cases**

* **Storage quota exceeded:** show friendly message and allow retry; service worker purges oldest cached content.

* **Partial download:** keep prior version active; retry in background.

### **Diagram — Content Update Lifecycle**

flowchart TD  
    A\[Creators edit YAML/Markdown\] \--\> B\[CI builds JSON\]  
    B \--\> C\[Update content/manifest.json (version, checksums)\]  
    C \--\> D\[Upload hashed lessons/assets to CDN\]  
    D \--\> E\[Service Worker fetches manifest on app start/home\]  
    E \--\>|New version?| F{Yes}  
    F \--\> G\[Download changed files\]  
    G \--\> H\[Cache new content\]  
    H \--\> I\[Show 'New content available' toast\]  
    I \--\> J\[Apply on next navigation\]  
    F \--\>|No| K\[Keep current cached content\]

sequenceDiagram  
    participant Author  
    participant CI  
    participant CDN  
    participant App  
    participant SW as Service Worker  
    Author-\>\>CI: Commit lesson edits (YAML/MD)  
    CI-\>\>CI: Validate (schema, lint, assets)  
    CI-\>\>CDN: Publish JSON \+ assets (hashed)  
    CI-\>\>CDN: Update manifest.json (version, checksums)  
    App-\>\>SW: Start / return Home  
    SW-\>\>CDN: Fetch manifest.json (stale-while-revalidate)  
    CDN--\>\>SW: Manifest (same or new)  
    alt New version  
        SW-\>\>CDN: Fetch changed files  
        SW-\>\>App: Signal update ready  
        App-\>\>User: Toast 'New content available'  
        User-\>\>App: Navigate/refresh  
        App-\>\>SW: Activate new cache  
    else No change  
        SW-\>\>App: Continue with cached content  
    end

---

## **Launch Visibility & Indexing Policy**

Define how public the app is at each rollout stage and how search engines are handled.

### **Stage 0 — Internal Alpha**

* **Access:** staging subdomain; password/invite‑code gated; optional IP allowlist.

* **Indexing:** `robots.txt` \= `User-agent: * Disallow: /`; add **`X‑Robots‑Tag: noindex, nofollow`** on all responses; meta `<meta name="robots" content="noindex,nofollow">` as belt‑and‑suspenders.

* **Sitemap:** **none**.

* **Payments:** Stripe **test mode** only; upgrade UI hidden.

### **Stage 1 — Closed Beta (invite‑only)**

* **Access:** production host; **invite codes** required; upgrade UI visible only via invite flag.

* **Indexing:** keep **noindex** (`robots.txt` deny \+ `X‑Robots‑Tag: noindex`); no sitemap.

* **Branding:** small **“Beta”** ribbon; parent note on what’s in/out.

### **Stage 2 — Soft Launch (quiet public URL)**

* **Access:** public URL (no invite required) but low‑key rollout (optionally **region‑limited**).

* **Indexing:** option A: keep **noindex** for the first 1–2 weeks; option B: allow indexing but **exclude marketing pages** until ready. No sitemap until ready to flip.

* **Controls:** feature flags for AI limits, 3D fallback, and upgrade exposure.

### **Stage 3 — Public Launch**

* **Access:** fully open; marketing live.

* **Indexing:** **remove noindex**, enable caching; ship `robots.txt` allowing crawl; generate & publish **sitemap.xml**; submit to search consoles.

* **SEO hygiene:** correct canonical URLs, meta/OG tags, app manifest.

### **Operational switches (env‑driven)**

* `APP_STAGE` \= `alpha | beta | soft | public`

* `ROBOTS_NOINDEX` boolean toggles `X‑Robots‑Tag` \+ `robots.txt` template.

* `INVITE_ENABLED` for beta gating; `UPGRADE_EXPOSED` to toggle paywall visibility.

* Generate `sitemap.xml` only when `APP_STAGE=public`.

### **Monitoring & gates**

* Track 404/500 rates, crash‑free sessions ≥ 99.5%, and core KPIs (see Success Metrics §13).

* **Flip to next stage** only when gates pass (per the rollout plan) and Go/No‑Go checklist is green.

