# **masterplan.md — Code Island (v1.1)**

## **1\) Overview & Objectives**

**Code Island** is a playful, web \+ mobile web learning app that teaches kids (9–13) Luau scripting for Roblox through short story lessons, interactive challenges, and guided AI hints. Learners practice core concepts (Variables, Loops, Events) and then apply them directly in Roblox Studio. The app also nurtures organization, focus, and computational thinking.

**Launch scope (MVP):** 3 modules — Variables, Loops, Events — delivered in a **hybrid** presentation: bright 2D UI with **small interactive 3D vignettes** (react‑three‑fiber) as module intros.

**Principles:** fun‑first • safe‑by‑design • frictionless onboarding • local‑first • mobile‑friendly • offline‑capable.

---

## **2\) Target Audience**

* **Primary:** Kids 9–13 who play Roblox and want to create.

* **Secondary:** Parents/guardians who value structured, safe coding education.

**Launch language:** English‑only. **Next:** Portuguese (Portugal).

---

## **3\) Core Features (MVP)**

1. **Story Lessons** — mentor‑led dialogue (Professor Pixel, Captain Loop, Eventina).

2. **Interactive Challenges** — scaffolded exercises with instant, deterministic checks.

3. **Guided AI Support** — short, age‑appropriate hints/explanations only (no open chat), with tiered hints.

4. **Progress & Rewards** — XP, badges, simple streaks; progress per module.

5. **Snippets Library** — save code drafts locally to revisit later.

6. **Parent Recap (view‑only)** — optional parent link (6‑digit code/QR) to a read‑only dashboard \+ **weekly summary in‑app with downloadable PDF**.

7. **Offline‑friendly** — PWA caching; free: lesson text/media, premium: full modules (incl. challenges \+ 3D vignettes).

8. **Light Onboarding** — nickname \+ age gate; no email required.

**Nice‑to‑have (deferred):** Search across completed lessons/snippets.

---

## **4\) High‑Level Stack (recommended)**

* **Frontend:** Next.js (React, App Router), PWA enabled; Framer Motion; **react‑three‑fiber** for 3D vignettes.

* **Editor:** Monaco (Lua mode) with kid‑friendly theme.

* **State:** Zustand (local persistence). Feature flags for Premium.

* **Content:** JSON‑driven lessons/specs versioned in repo; CDN for assets.

* **AI:** Provider API behind guarded endpoints (hints/explanations/feedback). Strict prompts and clamps.

* **Storage:** IndexedDB (progress, attempts, snippets, settings, entitlement token). Minimal server for sync/parent tokens only.

* **Deploy:** Vercel/Netlify; global CDN.

**Why:** Fast iteration, predictable performance, supports desktop+mobile, hybrid 3D delight without heavy complexity.

---

## **5\) Conceptual Data Model (MVP)**

**Local (IndexedDB):**

* **DeviceProfile** { deviceId, nickname, settings{audio, motion, contrast, dyslexiaFont}, createdAt }

* **Progress** { moduleId → { stepsCompleted\[\], xp, badges\[\], streak } }

* **Snippet** { snippetId, title, code, tags\[\], moduleId, updatedAt }

* **Attempt** { challengeId, code, passed, timestamp, hintsUsed }

* **ParentLink** { status: none|pending|linked, parentToken (hashed), expiresAt }

* **Entitlement** { tier: free|premium, issuedAt, renewsAt?, source:"stripe" }

* **SyncTicket** { ticketId, oneTimeCode, expiresAt, payloadRef }

**Server‑minimal:**

* **ParentSession** { parentId, childAnonId, lastSeenAt }

* **SummaryCache** { childAnonId, weekId, weeklyDigest }

* **SyncInbox** { ticketId, payloadEncrypted, expiresAt }

*No PII by default; parent email is not required in‑app (Checkout may collect receipts within Stripe only).*

---

## **6\) UI/UX Principles & Design Direction**

* **Bright & playful** palette (sky blue primary, sunny accents); WCAG AA contrast.

* **Typography:** Fredoka (headings), Nunito (body), JetBrains Mono (code); dyslexia‑friendly toggle (Atkinson Hyperlegible).

* **Motion:** fast, purposeful; reduced‑motion toggle disables camera moves/confetti.

* **Touch‑first:** hit targets ≥44px; thumb‑safe mobile layouts.

* **3D style:** low‑poly, saturated; ≤25k tris/vignette; ≤512px textures; fallback poster for low‑end devices.

---

## **7\) Security & Privacy**

* **Local‑first:** no accounts; avoid PII.

* **Age gate** with kid‑readable privacy summary.

* **Parent link:** short‑lived tokens (6‑digit/QR), read‑only, revocable.

* **AI safety:** topic‑bounded prompts, max length, profanity filter, no personal info.

* **Transport:** HTTPS/TLS; signed tokens; rate limits on public endpoints.

* **Compliance posture:** COPPA‑friendly by design; expand to formal consent if/when email features ship.

---

## **8\) Development Phases / Milestones**

**P0 — Foundations (1–2w):** tokens, component library, content schema, vignette prototype, PWA/QR spikes, CI.

**P1 — Core Loop (2–3w):** lesson player; validators; snippets; progress/XP/badges; Roblox Try notes.

**P2 — AI & PWA (1–2w):** guarded hint/explain endpoints; daily hint quota; cache lesson content; offline banner.

**P2.5 — Commerce & Upsell:** Stripe products/prices, hosted Checkout, webhooks to issue/revoke entitlements; upsell at finish Variables, hint‑limit hit, and premium module entry.

**P3 — Parent Link & Summaries (1–2w):** link via 6‑digit/QR; parent dashboard (read‑only); **weekly summary in‑app \+ PDF**.

**P4 — Polish & Launch (1–2w):** 3D vignettes per module; audio cues; accessibility passes; QA \+ perf budgets; privacy‑first analytics.

*Total MVP: \~6–9 weeks; parallelizable.*

---

## **9\) Risks & Mitigations**

* **Mobile 3D perf:** strict budgets, lazy‑load, fallback posters, reduced motion.

* **AI drift/verbosity:** strict prompts, clamp outputs, deterministic checks first.

* **Child privacy:** local‑first, short‑lived tokens, no chats.

* **Content scalability:** JSON schema \+ authoring checklist; review cadence.

* **Roblox mismatch:** clear “Try in Studio” notes in each lesson.

---

## **10\) Future Expansion**

* New modules: Functions; Tables/Objects; Events advanced; OOP patterns.

* Search across completed lessons/snippets.

* Parent email recaps; educator plans; classroom mode.

* Cloud sync via parent account; achievements gallery; seasonal events.

* Localization (EN→PT), accessibility presets.

---

## **11\) Monetization & Pricing (MVP)**

**Model:** Free core \+ optional Premium.

**Free:** full access to 3 MVP modules; **3 AI hints/day**; offline cache for lesson text/media; parent weekly summary **in‑app \+ PDF**.

**Premium:** **unlimited AI hints**; **full offline** (lessons \+ challenges \+ 3D vignettes); extra badges & streak multipliers; **early access to new modules**; **summary history** (last 12 weeks) \+ printable certificates.

**Pricing (initial):** Monthly €4.99; Annual €29.99 (best value). Optional limited‑time Founders Pass €39.99.

**Paywall:** Keep all MVP modules free; upsell after Variables, on hint‑limit, and at premium module entry.

**License:** device‑based by default; if Parent Link exists, attach to parent profile for cross‑device recognition.

---

## **12\) Commerce & Payments (MVP)**

**Provider:** **Stripe** (trust, UX, flexibility). We do **not** store card data. Parent email (if entered) stays in Stripe for receipts; not retained in‑app.

**Entitlements:** local token stored on device; issue/revoke via webhooks; restore via Parent Link or same device.

**Tax & compliance:** **Stripe Tax** for VAT; SCA handled by Stripe.

**Upgrade UX:** **/upgrade** page; Monthly/Annual plans; clear, parent‑addressed copy.

---

## **12.1) Payments & Identity (MVP clarification)**

* **No child identification required.** All learning data (progress, attempts, snippets, settings) remains **local‑only** on the device (IndexedDB). No account creation; no email needed.

* **Who is identified in payments?** **Stripe** identifies the **payer (parent)** inside Stripe Checkout. The app **does not** collect or store the parent’s name or email; any receipt email is held by Stripe, not imported into the app.

* **What we store after purchase:** an **anonymous entitlement token** on the device (tier \+ validity) and a minimal **server entitlement record** (deviceId or parentLinkId, tier, status, period dates) \+ a **webhook audit** trail. **No PII.**

* **Restoring Premium:**

  * With **Parent Link**: entitlement is attached to the parent token → can be restored on another device linked by the parent.

  * Without Parent Link: entitlement is **device‑bound**; if the device is lost, Premium cannot be restored (trade‑off of being accountless). The UI will recommend creating a Parent Link after purchase.

* **Server‑minimal policy:** Server is used only for Stripe webhooks, short‑lived sync tickets, and parent viewer tokens. All learning data stays on‑device.

* **Future (post‑MVP) options:** optional cloud profiles tied to the Parent Link for seamless cross‑device sync; still privacy‑preserving and opt‑in.

## **13\) Success Metrics (high‑level)**

Purpose: define what “good” looks like for the MVP and the first 90 days after launch. Metrics are privacy‑first (no PII), aggregated, and actionable.

### **A) North‑star outcomes**

* **Learning progress:** Kids complete lessons and master core concepts.

* **Delight with safety:** App feels fast, stable, and respectful of privacy.

* **Parental confidence:** Parents can easily see progress (view‑only).

* **Sustainable business:** Premium upgrade is clear, fair, and low‑friction.

### **B) Activation & Onboarding**

* **Time to first lesson** (median): *≤ 60s* (goal), *≤ 45s* (stretch)

* **First‑session completion (Variables L1)**: *≥ 80%* start → finish

* **PWA install opt‑in rate** (eligible devices): *≥ 20%*

**How measured:** `lesson_step` events (timestamps), `pwa_prompt_shown`, `pwa_installed`.

### **C) Learning Flow & Mastery**

* **Lesson completion rate (per module)**: *≥ 65%* (Variables), *≥ 55%* (Loops), *≥ 50%* (Events)

* **Challenges passed without hints**: *40–60%* (healthy range)

* **Hints per challenge (median)**: *≤ 1.5* (guided, not dependent)

* **Repeat attempts until pass (median)**: *≤ 2*

* **Studio try‑outs** (Roblox Try CTA clicks per 100 starters): *≥ 30*

**How measured:** `challenge_checked` (pass/fail), `hint_requested(level)`, `roblox_try_clicked`.

### **D) Retention & Engagement**

* **D1 / D7 / D30 retention**: *30% / 15% / 8%* (initial) → stretch *35% / 18% / 10%*

* **Weekly active learners (WAL)**: track absolute and % growth

* **Sessions per week (median)**: *≥ 3*

* **Streaks ≥ 3 days (share of active)**: *≥ 25%*

**How measured:** anonymous deviceId sessionization; `lesson_step` activity windows.

### **E) Parent Link & Summary**

* **Parent link conversion** (from learners who see the prompt): *≥ 25%*

* **Weekly summary views** (linked parents): *≥ 60%*

* **PDF downloads** (per linked parent per month): *≥ 1*

**How measured:** `parent_link_created`, `parent_dashboard_viewed`, `summary_pdf_downloaded`.

### **F) Performance & Reliability**

* **3D vignette FPS (mid‑range phones)**: *≥ 50 fps* median

* **Initial load (3G Fast, fresh cache)**: *\< 3.0s* TTI

* **Lighthouse PWA score**: *≥ 90*

* **Crash‑free sessions**: *≥ 99.5%*

* **Offline success rate** (served from cache when offline): *≥ 95%*

**How measured:** RUM beacons (no PII), Lighthouse CI, perf logs, service‑worker telemetry.

### **G) Accessibility & UX Quality**

* **Contrast violations in production**: *0*

* **Reduced‑motion toggle usage**: track %, aim *≥ 5%* adoption (awareness)

* **Dyslexia‑friendly font usage**: track %, aim *≥ 5%*

* **Keyboard nav issues reported**: *0 P0/P1*

**How measured:** automated audits \+ user settings events.

### **H) Monetization (Premium)**

* **Upgrade funnel** (view → select plan → checkout start → success):

  * View → Start: *≥ 25%*

  * Start → Success: *≥ 65%*

  * Overall conversion (WAL → Premium): *3–5%* (MVP), *5–8%* (post‑fit)

* **Refund rate** (30‑day): *\< 2%*

* **Entitlement restore success** (via Parent Link): *≥ 90%*

**How measured:** `upgrade_view`, `plan_selected`, Stripe Checkout \+ webhook outcomes, `restore_success`.

### **I) Safety & Privacy**

* **PII captured in‑app**: *0*

* **Moderation flags** (profanity in inputs): monitored baseline; aim *\< 1%* of hint requests

* **Security incidents**: *0*

### **J) Review Cadence & Decisions**

* **Weekly**: activation, learning flow, performance; ship small improvements

* **Monthly**: retention, parental engagement, monetization; adjust roadmap

* **Launch “Go/No‑Go”**: Use the checklist in the appendix; all critical gates green or accepted yellow with mitigation

Targets are starting points; we’ll tune after the first two cohorts of users. All metrics remain privacy‑first and aggregated (no personal data).

