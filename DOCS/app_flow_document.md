# **PRD 3 — App Flow, Pages & Roles (v1.1)**

v1.1 adds **QR/6‑digit sync ticket lifecycle & cleanup** details.

## **Roles (MVP)**

* **Learner** (default): child user (9–13). Full app usage within free/premium entitlements. No personal data required.

* **Parent Viewer** (optional): read‑only view of a linked child’s progress via a **6‑digit code/QR**. No admin powers.

**No admin role in MVP.** Operational tasks (content updates, pricing) are handled outside the app.

---

## **Global UX Principles**

* **Path‑first learning:** linear progression through modules; search deferred and later limited to completed lessons only.

* **Delight with control:** small 3D vignettes; reduced‑motion toggle disables camera pans.

* **Local‑first:** works without sign‑in; progress/snippets stored on device (IndexedDB). Clear offline banners and graceful fallbacks.

* **Kid‑readable copy:** short sentences, friendly metaphors (variables=boxes, loops=robot repeats, events=doorbell).

* **Privacy:** no PII collection; Parent Viewer is read‑only and tokenized; tokens are short‑lived and revocable.

---

## **Primary Flows**

### **1\) Onboarding (device‑first)**

**Goal:** get the learner into the first lesson within 60 seconds, no account.

1. **Welcome** → short pitch; CTA **Start**.

2. **Age gate** → simple affirmation; link to kid‑readable Privacy.

3. **Nickname & avatar** (local only) → randomize button; skip allowed.

4. **(Optional) Install PWA** prompt → can be dismissed; remind later.

5. Land on **Island Map (Home)** with mentors (Variables, Loops, Events).

**Edge cases:** If local data exists, show **Continue where you left off**.

---

### **2\) Learn Module (lesson sequence)**

**Goal:** complete a lesson cycle: Dialogue → Demo → Challenge → Roblox Try → Reward.

1. **Module card** → open **3D vignette** (rotate/click hotspot) → **Start Lesson**.

2. **Lesson Player** steps:

   * **Dialogue** (mentor explains metaphor)

   * **Code Demo** (read‑only Monaco)

   * **Challenge** (starter code; Check; Need a nudge?)

   * **Roblox Try** (simple “how to try this in Studio” notes)

3. **Reward** → XP \+ badge animation; streak update; CTA **Next lesson** or **Back to Map**.

**Completion rule:** lesson marked complete when validators pass. Repeat attempts allowed.

---

### **3\) Challenge Check & Hints**

**Goal:** give predictable feedback, then gentle help.

1. Learner taps **Check** → run **deterministic validators**; show ✅/⚠️ messages.

2. If stuck, **Need a nudge?** → returns **Hint 1**; second tap → **Hint 2**; optional **Reveal** on third.

3. **Daily hint quota** enforced (free 3/day, premium unlimited). UI shows remaining.

**Telemetry:** `challenge_checked`, `hint_requested(level)`, `hint_limit_hit`.

---

### **4\) Save & Revisit Snippets**

**Goal:** capture ideas and reuse later.

1. In any challenge, **Save as snippet**.

2. **Snippets Library** shows title, module tags, last updated; actions: edit, duplicate, delete.

3. **Send to another device** → create short‑lived **6‑digit code/QR**.

**Edge:** if offline, export via QR only; import disabled until online.

---

### **5\) Cross‑Device Sync (no account)**

**Goal:** move a draft from phone → desktop quickly.

* **Send** on source device → display code/QR (expires in 15 minutes).

* **Import** on target device → enter code/scan QR → snippets appear.

* Rate‑limit attempts; show success/failure states.

**Security:** signed, short‑lived tickets stored server‑side; minimal payload; wipe on expiry.

---

### **6\) Parent Link & Weekly Summary (view‑only)**

**Goal:** allow a parent to see progress without creating an account.

* Learner taps **Link a Parent** → shows 6‑digit code/QR.

* Parent opens **/parent**, enters code/scans QR → sees **read‑only dashboard**:

  * Modules completed, badges earned, recent attempts, hint usage.

  * **Weekly summary (in‑app) \+ downloadable PDF**.

* Learner can **Revoke** link anytime; tokens expire automatically.

**No email required in MVP.**

---

### **7\) Offline Mode**

**Goal:** keep learning moving without connectivity.

* **Free:** lesson text/media cached; challenges available if assets present.

* **Premium:** full offline (lessons \+ challenges \+ 3D vignettes) where storage allows.

* Show **Offline** banner; queue non‑critical network actions.

---

### **8\) Upgrade to Premium**

**Goal:** convert with clarity and minimal friction.

* Triggers: finish Variables, hit daily hint limit, attempt to enter premium module.

* **/upgrade** page for parents: plans (Monthly/Annual), feature matrix, FAQ, Stripe‑secured checkout.

* On success: issue **entitlement token**; badge the UI; unlock premium features.

---

## **Page Map & Responsibilities**

### **/ — Home / Island Map**

* Shows mentors (Variables, Loops, Events), streak, XP, PWA prompt.

* CTAs: Continue, Start Variables, Snippets, Settings.

* Loads vignette posters; lazy‑loads 3D scenes on module pages.

### **/module/:id — Module Intro**

* Renders 3D vignette (perf‑checked; reduced‑motion → poster image).

* CTA: **Start Lesson**; shows module progress and rewards.

### **/lesson/:id — Lesson Player**

* Renders step sequence (Dialogue, Code Demo, Challenge, Roblox Try).

* **Check** (validators) and **Need a nudge?** (AI) in Challenge step.

* Awards XP/badges; shows next step or back to module.

### **/snippets — Snippets Library**

* List grid; (search/filter later); actions: view, edit, duplicate, delete.

* **Send to another device** (create code/QR).

### **/sync — Device Sync**

* **Send**: generates short code/QR; shows countdown timer; cancel/regenerate.

* **Import**: code input \+ QR scanner; success/failure; imported items listed.

### **/parent — Parent Viewer**

* Enter code/scan QR; render read‑only dashboard.

* Modules/badges/recent attempts; **Weekly summary \+ PDF**.

* **Revoke link** (from learner device only) explained here.

### **/upgrade — Plans & Checkout**

* Pricing toggle (Monthly/Annual), feature matrix, trust copy, FAQ.

* Stripe Checkout integration; success/cancel return routes.

### **/settings — Preferences & Legal**

* Toggles: reduced motion, high contrast, dyslexia‑friendly font, audio.

* Data: reset device data; manage Parent Link; restore purchases.

* Legal links: Privacy, Terms, Refund Policy (kid‑readable summaries).

### **/legal — Policy Pages**

* Privacy, Terms, Refund — simple, readable; downloadable PDFs.

---

## **Entitlements & Access Rules**

* **Free:** all 3 MVP modules; 3 AI hints/day; offline lessons text/media.

* **Premium:** unlimited hints; full offline; extra badges; early access to new modules; summary history.

* **Parent Viewer:** read‑only; cannot change child data; no checkout from child’s device (upgrade page targeted to parent context).

---

## **Data & Storage (conceptual)**

* **Local (IndexedDB):** device profile, progress, attempts, snippets, settings, entitlement token (if any).

* **Server (minimal):** sync tickets; parent viewer tokens; webhook audits; entitlements (no PII).

* **Retention:** local data persists until user resets; server tokens expire automatically and are purged.

---

## **Error Handling & Edge Cases**

* **Offline:** banner with limited features; retries queued; disable parent/sync until online.

* **Hint quota reached (free):** show friendly limit card \+ **Upgrade** CTA.

* **Invalid/expired sync or parent codes:** show gentle error; allow regenerate.

* **Validator fails repeatedly:** suggest rereading code demo; offer hint 1\.

* **3D perf issues:** auto‑fallback to poster; log perf flag.

---

## **Telemetry (privacy‑first)**

Track anonymous events (no PII):

* `lesson_step`, `challenge_checked`, `hint_requested`, `hint_limit_hit`, `snippet_saved`, `sync_send`, `sync_import`, `parent_link_created`, `parent_link_revoked`, `upgrade_view`, `checkout_started`, `checkout_succeeded`.

* Local opt‑out in Settings.

---

## **Sync Tickets — Lifecycle & Cleanup (MVP)**

Technical notes for **/sync** endpoints; aligns with Masterplan §12.2.

### **Ticket model**

* **SyncInbox** `{ ticketId, codeHash, payloadEncrypted, createdAt, expiresAt, redeemedAt? }`

* **TTL:** 15 minutes; configurable per environment.

* **Payload size cap:** ≤ 16 KB (snippets \+ minimal metadata). Compress before encrypt if needed.

### **Storage, security, and use**

* **Store:** ephemeral KV (e.g., Redis with TTL) or DynamoDB TTL; entries auto‑expire.

* **Encrypt:** AES‑GCM (server secret) for `payloadEncrypted`.

* **Hash codes:** Argon2/bcrypt of the 6‑digit code; never store the raw code.

* **Single‑use:** mark `redeemedAt` and delete immediately after successful import.

* **Atomic claim:** ensure first redeemer wins; idempotent handlers.

### **Cleanup strategy (multi‑layer)**

1. **TTL eviction** by the store (primary).

2. **Lazy cleanup on access**: any read attempts purge expired tickets.

3. **Scheduled sweep**: daily cron removes stragglers and emits metrics.

4. **Storage guardrails**: alert if total bytes \> threshold (e.g., 50 MB) or avg payload \> 12 KB.

### **Rate limits & abuse protection**

* **Create tickets**: max 5 per device/hour (20/day).

* **Redeem attempts**: max 5 wrong codes/10 minutes per IP \+ device fingerprint; temporary lockout on abuse.

### **Data minimization & retention**

* **Zero PII** in payloads; snippet code \+ tags only.

* **Logs**: aggregate counters only (created, redeemed, expired), no content.

### **UX & error states**

* **Expired**: “That code timed out. Let’s make a fresh one.” → Regenerate.

* **Already used**: treat as expired; suggest regenerate.

* **Offline**: sender can display QR offline; receiver import requires online.

### **Metrics**

* `tickets_created`, `tickets_redeemed`, `tickets_expired`, `avg_payload_bytes`, `p95_time_to_redeem`.

---

## **Non‑Goals & Deferrals**

* No social features, forums, or direct messaging.

* No admin/teacher dashboards in MVP.

* Search deferred; when introduced, limited to completed content.

* No in‑app email collection (Checkout may accept parent email for receipt within Stripe only).

---

## **Acceptance Criteria (high‑level)**

* A learner can complete **Variables→Loops→Events** lessons end‑to‑end on mobile and desktop.

* A learner can save/edit/duplicate snippets and move one snippet to another device with a 6‑digit code.

* AI hints work with a friendly tone; free quota enforced; premium removes the cap.

* Parent Viewer can be linked with a 6‑digit code and see a weekly summary \+ download a PDF.

* Offline mode serves lesson content; premium caches full modules.

* Reduced‑motion and dyslexia font toggles apply globally without breaking layouts.

