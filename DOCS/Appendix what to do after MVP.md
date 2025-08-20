# **Appendix — Key Sections (in case you can’t switch canvases)**

## **/upgrade Page Spec (MVP)**

**Purpose:** Convert interested parents while staying kid‑safe and transparent. No email required in‑app; purchase flow framed for parents.

**Primary entry points:**

* Post‑lesson celebration after Variables (soft upsell)  
* Hitting daily AI hint limit (3/day on free)  
* Attempting to open a Premium‑only module (e.g., Functions)  
* Header/nav “Upgrade” button (visible but unobtrusive)

**Audience:** Parent/guardian viewing on the same device; copy addresses the parent directly.

**Success metrics:** Checkout starts/completes, restore‑purchase success rate; median time on page ≤ 45s.

**Information architecture (top→bottom):**

1. **Hero summary** — “Unlock more learning power” \+ short parent‑focused subtitle.  
2. **Plans widget** — Monthly (€4.99) vs Annual (€29.99); Annual marked “Best value”.  
3. **Feature matrix** (Free vs Premium): AI hints (3/day vs Unlimited); Offline (Lessons only vs Full modules \+ 3D); Badges/Streaks (Limited vs Extra); Access to new modules (Wait vs Early Access); Summary history (Current week vs Last 12 weeks \+ certificates).  
4. **Trust & safety** — no ads, no chats, local‑first, cancel anytime, Stripe‑secured checkout.  
5. **FAQ** — 4–6 short Q\&As (What am I buying? Multi‑device? Restore? Refunds? Why no email?).  
6. **Legal footer** — Privacy, Terms, Refund Policy.

**States:** Free / Premium active / Offline / Reduced motion.

**Accessibility:** WCAG AA; focus order logical; keyboard navigable; screen‑reader labels for prices/savings.

**Copy tone:** Friendly, concise, parent‑addressed (e.g., “Support your child’s curiosity with more hints and offline play.”)

**Analytics (privacy‑first):** upgrade\_view, upgrade\_cta\_click, plan\_selected, checkout\_started, checkout\_succeeded, checkout\_abandoned (no PII).

---

## **Design Guidelines Addendum — Premium Styling**

**Premium badge**

* Shape: rounded pill ≥24px height; ⭐ icon left.  
* Color: **Premium Gold** (\#F59E0B) with dark text (\#0F172A) for contrast ≥ 4.5:1.  
* Placement: profile header, plan card, success toasts; avoid on primary CTAs.

**Pricing widget**

* Annual plan ribbon: “Best Value” in **Mint** (\#10B981).  
* Segmented plan toggle; selected in Primary (blue) with white text.

**Upsell cues**

* Use **Coral** icons (not backgrounds); encouraging tone (“More hints when you’re curious\!”).

**Empty states (free limits)**

* Small illustration \+ one‑line benefit; primary CTA → /upgrade; secondary → “Keep learning free”.

---

## **Payments Webhooks & Minimal Data Policy (Stripe)**

**Subscribed events (minimum viable):**

* `checkout.session.completed` — grant entitlement  
* `invoice.payment_succeeded` — renew entitlement  
* `invoice.payment_failed` — grace/limited state; show manage link  
* `customer.subscription.updated` — reflect status changes  
* `customer.subscription.deleted` — schedule downgrade at period end  
* `charge.refunded` / `charge.refund.updated` — revoke/adjust entitlement  
* `checkout.session.expired` — clean up pending intents

**Processing rules:**

* Idempotent handling using Stripe event IDs; verify signatures.  
* Extract only what’s needed: { productId, priceId, amount, currency, periodStart, periodEnd, status }.  
* Map entitlement to **deviceId** by default; if **Parent Link** exists, attach to parent profile (childAnonId) for cross‑device recognition.  
* Generate local **entitlement token** (signed) stored on device; never store card data.

**Local server storage (minimal):**

* **Entitlement** { entitlementId, deviceId|parentId, tier, status, issuedAt, renewsAt, source:"stripe", receiptRef }  
* **Webhook audit** { eventId, type, receivedAt, processedAt, outcome }  
* **No PII** retained from Stripe payloads; receipt email (if any) remains in Stripe.

**Failures & retries:**

* On webhook failure, return non‑200 so Stripe retries; background job replays idempotently.  
* 48‑hour grace after payment\_failed before downgrading.

**Security:** HTTPS; rotate webhook secrets; least‑privilege keys; rate‑limit public endpoints.

**Test strategy:** Stripe test mode \+ fixtures for all event types; record/replay; manual QA on low‑end mobile for upgrade UX.

---

## **Jira‑Ready Epics & Stories (v1)**

*T‑shirt sizes: XS (≤0.5d), S (1–2d), M (3–5d), L (6–10d). Each story has acceptance criteria (AC).*

**EPIC‑00 — Foundations & Design System**

* DS‑001 Design tokens & themes (S) — AC: palette AA, CSS vars exported.  
* DS‑002 Component library v1 (M) — AC: buttons/inputs/select/cards/toasts/progress with states.  
* DS‑003 Editor theme (S) — AC: dark Monaco, legible keywords, 16px default.  
* OPS‑001 CI/CD (S) — AC: PR previews, staging deploy, basic Lighthouse.

**EPIC‑01 — Lesson Player**

* LP‑001 Step engine renders JSON lessons (M) — AC: dialogue, code‑demo, challenge, roblox‑try; resume state.  
* LP‑002 Dialogue UI (S) — AC: avatar, text, Next; reduced‑motion compatible.  
* LP‑003 Code demo viewer (S) — AC: read‑only Monaco; caption; copy button.  
* LP‑004 Challenge step (M) — AC: starter code; Check; Need a nudge; result panel.

**EPIC‑02 — Deterministic Validators**

* VAL‑001 Rubric runner & validators v1 (S) — AC: mustMatch/mustNotMatch \+ custom (loop 1..N, var number, click connect).  
* VAL‑002 Test bank coverage (S) — AC: ≥90% pass/fail coverage.

**EPIC‑03 — Snippets Library**

* SN‑001 CRUD snippets (IndexedDB) (M) — AC: create/edit/delete/duplicate; tags; timestamps.  
* SN‑002 Import/Export via code/QR (M) — AC: 6‑digit code; 15‑min expiry; rate‑limited.

**EPIC‑04 — Progress, XP & Badges**

* PR‑001 XP & completion tracking (S) — AC: XP on first pass; progress bar.  
* PR‑002 Badges v1 (S) — AC: “Variable Starter”, “Loop Master”, “Event Expert”.

**EPIC‑05 — Guided AI**

* AI‑001 Hint endpoint with guardrails (M) — AC: level\_1, level\_2, reveal; length clamps; topic‑bounded; profanity filter.  
* AI‑002 Explain like I’m 9 (S) — AC: ≤120 words; approved metaphors; no PII.  
* AI‑003 Daily hint quota (S) — AC: free 3/day; premium unlimited; UI reflects remaining.

**EPIC‑06 — PWA & Offline**

* PWA‑001 Installable app (S) — AC: manifest \+ service worker; install prompts.  
* PWA‑002 Cache lessons (free) (S) — AC: text/media offline; banner.  
* PWA‑003 Premium full offline (M) — AC: challenges \+ 3D vignettes cached for premium.

**EPIC‑07 — Parent Link & Summary**

* PL‑001 Link via 6‑digit/QR (S) — AC: 15‑min expiry; revoke.  
* PL‑002 Parent dashboard (M) — AC: modules, badges, attempts, hint usage.  
* PL‑003 Weekly summary \+ PDF (S) — AC: last 7 days; export PDF.

**EPIC‑08 — 3D Vignettes**

* 3D‑001 Vignette framework (S) — AC: r3f scene; perf check; poster fallback.  
* 3D‑002 Variables island (S); 3D‑003 Loops ship (S); 3D‑004 Events gate (S) — AC: ≤25k tris; ≤512px textures; FPS ≥50 mid‑phones.

**EPIC‑09 — Commerce & Upgrade**

* PAY‑001 Pricing & plans UI (/upgrade) (S) — AC: accessible; matrix; toggle.  
* PAY‑002 Stripe Checkout (M) — AC: hosted checkout; return routes; SCA.  
* PAY‑003 Webhooks & entitlements (M) — AC: idempotent grant/revoke; local receipt; restore via Parent Link/device.  
* PAY‑004 Upsell triggers (S) — AC: post‑Variables, hint‑limit, premium module entry.

**EPIC‑10 — Analytics**

* AN‑001 Event schema & logger (S) — AC: key events; local opt‑out.  
* AN‑002 Basic dashboards (S) — AC: funnel \+ progression tiles.

**EPIC‑11 — Accessibility & Settings**

* AX‑001 Reduced motion \+ high contrast (S) — AC: toggles; persists.  
* AX‑002 Dyslexia‑friendly font (S) — AC: applies app‑wide; stable layout.

**EPIC‑12 — QA, Hardening & Launch**

* QA‑001 Device matrix testing (S) — AC: Chrome/Safari/Edge; iOS 16+; Android 11+.  
* PERF‑001 Perf budgets (S) — AC: Lighthouse PWA ≥90; vignette FPS ≥50; bundle ≤200KB gz where feasible.  
* REL‑001 Release checklist (S) — AC: all gates passed; rollback plan rehearsed.

---

## **Pre‑Launch Checklist (Go/No‑Go v1)**

**Content & Curriculum**

**Privacy & Compliance**

**Performance & Reliability**

**UX & Accessibility**

**Payments & Entitlements**

**Analytics & Observability**

**Security**

**Store & Deployment**

**Support & Docs**

**Go/No‑Go**

