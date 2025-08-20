# **PRD 2 — Design Guidelines (v1)**

## **Brand Tone**

**Bright & playful**, friendly, confidence‑building. Keep language short, upbeat, and kid‑readable. Micro‑delight over spectacle; clear focus on learning.

## **Color System (WCAG AA compliant)**

**Primary palette**

* **Primary / Sky Blue:** \#3B82F6 (buttons, key CTAs)

* **Primary Dark (hover/active):** \#1D4ED8

* **Accent 1 / Sun Yellow:** \#F59E0B (rewards, highlights)

* **Accent 2 / Coral:** \#F97316 (celebrations, attention)

* **Accent 3 / Mint:** \#10B981 (success)

**Neutrals & Surfaces**

* **Surface 0 / App Background:** \#F8FAFC

* **Surface 1 / Card:** \#FFFFFF (with soft shadow)

* **Borders/Dividers:** \#E2E8F0

* **Text Primary:** \#0F172A

* **Text Secondary:** \#334155

**Code surfaces**

* **Editor Background:** \#0B1220

* **Editor Text:** \#E5E7EB

**Feedback states**

* **Success:** \#10B981

* **Warning:** \#F59E0B

* **Error:** \#EF4444

**Usage notes:** Favor high contrast. Keep backgrounds light with colorful accents; reserve Coral for celebratory or limited attention elements.

---

## **Typography**

* **Headings:** *Fredoka* — 700/600 (playful, rounded)

* **Body/UI:** *Nunito* — 400/500/600 (high legibility for kids)

* **Code:** *JetBrains Mono*

* **Accessibility toggle:** *Atkinson Hyperlegible* (global switch)

**Sizes & rhythm**

* Base body: **16px** min (mobile & desktop)

* Line height: **1.5–1.7**

* H1: 32–36px; H2: 24–28px; H3: 20–22px

* Caption/help text: 12–14px

---

## **Spacing, Layout & Breakpoints**

* **Grid:** 8px scale (8/16/24/32/48/64)

* **Containers:** 16px padding (mobile), 24–32px (desktop)

* **Touch targets:** ≥ **44×44px**

* **Card radius:** 16–24px; **Input radius:** 12px

* **Shadows:** soft (y=8, blur=24, 12% black)

* **Breakpoints:**

  * Mobile: ≤640px

  * Tablet: 641–1024px

  * Desktop: ≥1024px

---

## **Components (States & Behavior)**

### **Buttons**

* **Primary (Blue):** default (\#3B82F6) → hover (\#1D4ED8) → active (press 0.98 scale) → disabled (30% opacity)

* **Secondary (Outline):** 2px \#3B82F6 border; hover fills \#EFF6FF; active subtle inset

* **Tertiary (Text):** Underline on hover; no heavy color fills

* **Shape:** Rounded‑2xl; icon left optional; loading state with spinner

### **Inputs & Textareas**

* Border 2px \#E2E8F0; focus ring \#93C5FD; error ring \#FCA5A5

* Help text below (12–14px); clear button optional on mobile

### **Select / Dropdown**

* Surface 1 with 8px radius; shadow; item height ≥40px; hover fill \#F1F5F9; selected shows checkmark

### **Chips / Badges**

* Rounded pills; small icon optional; color‑coded: success=Mint, info=Blue, warning=Yellow

### **Toasts**

* Auto‑dismiss 3s (non‑blocking); variants success/warn/error; icon on left; close affordance

### **Progress**

* Bar with label; confetti on completion (short burst); show % and step count

### **Tabs / Segmented Control**

* 8px radius; selected segment filled in Primary; others Surface 1; focus ring visible

### **Cards**

* Mentor cards show avatar or vignette thumbnail; CTA at bottom; padding 16px; spacing 12px

### **Code Editor Theme (Monaco)**

* Dark background; high‑contrast keywords; active line highlight; caret size increased; 16px font default

---

## **Motion & Sound**

* **Durations:** 150–250ms for UI; 600–900ms for vignette camera moves

* **Easing:** cubic‑bezier(0.2, 0.8, 0.2, 1\)

* **Micro‑animations:** button press shrink 0.98; success pop \+ confetti (800ms)

* **Reduced motion:** fade/scale only, no camera pans; toggle respected globally

* **Audio cues:** soft “pop” for correct; gentle “thunk” for incorrect; global mute toggle; captions available

---

## **3D Style Guide (Hybrid)**

* **Look:** Low‑poly, saturated colors; simple shading; subtle AO

* **Performance budget:** ≤25k tris per vignette; ≤3 materials; textures ≤512px; no heavy post‑FX

* **Interaction:** rotate island; max 1–2 hotspots; tooltips simple

* **Fallback:** static poster image for low‑end devices or reduced‑motion

---

## **Iconography & Illustration**

* Friendly, rounded strokes; avoid sharp/violent imagery

* Consistent stroke weight; clear silhouettes; alt text for all meaningful images

---

## **Accessibility**

* WCAG 2.1 AA color contrast

* Keyboard navigable; focus visible at all times

* Labels for controls; ARIA where needed; descriptive alt text

* Toggles in **Settings:** reduced motion, high contrast, dyslexia‑friendly font

* All sound has captions or visual equivalents

---

## **Content Voice & Microcopy**

* Address the learner directly: “Let’s…” “Try…”

* Keep sentences short; avoid jargon; use approved metaphors:

  * Variables \= **boxes**

  * Loops \= **robot repeats**

  * Events \= **doorbell**

* Positive framing; celebrate attempts, not just success

---

## **Premium Styling Addendum**

**Premium badge**

* Shape: rounded pill ≥24px height; ⭐ icon left

* Color: **Premium Gold** (\#F59E0B) with dark text (\#0F172A) for contrast ≥ 4.5:1

* Placement: profile header, plan card, confirmation toasts; avoid on primary CTAs

**Pricing widget**

* Annual plan has a “Best Value” ribbon in **Mint** (\#10B981)

* Segmented plan toggle; selected in Primary (blue) with white text

**Upsell cues**

* Use **Coral** icons, not Coral backgrounds; keep copy encouraging (“More hints when you’re curious\!”)

**Empty states for free limits**

* Illustration \+ one‑line benefit \+ primary CTA to **Upgrade**; secondary “Keep learning free”

---

## **Responsive Patterns**

* Bottom nav on mobile (Home / Lessons / Snippets / Settings)

* Sticky progress bar during lessons on mobile; collapses on desktop

* Editor: full‑width on mobile; side‑by‑side code \+ result art on desktop

---

## **Internationalization & Localization**

* **Launch:** English only

* **Next:** Portuguese (Portugal) — plan content keys now; avoid hard‑coded strings

---

## **Asset Guidelines**

* Mentor art & vignette posters: transparent PNG or WebP; ≤200KB each

* Lottie or lightweight PNG sequences acceptable for celebratory moments

* Icon set: unified source (e.g., custom set or consistent library)

---

## **QA Checklist (Design)**

* Contrast checks pass on all text & controls

* Focus order intuitive across pages

* Buttons, selects, editor controls usable at 16px base on small phones

* Reduced‑motion toggles remove camera moves and confetti burst

* Dyslexia‑friendly font toggle preserves layout

---

## **Governance**

* Maintain a **Design Tokens** file (colors, radii, spacing, shadows, typography) as single source of truth

* Document component variants with usage examples (do/don’t)

* Run **Design Review** before Phase 1 sign‑off and again before launch polish