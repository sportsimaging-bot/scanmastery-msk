# ScanMastery: MSK Ultrasound — Deployment Instructions

**Course:** ScanMastery: MSK Ultrasound (first course in the ScanMastery series)
**Entry point:** `index.html` (course landing page)
**Architecture:** static site. No server-side rendering, no build step, no bundler, no framework.
**Size:** ~480 MB (HTML + images + short MP4 clips).
**Target mount point:** `/scan-academy/msk/` (or whatever you configure — see "Where this mounts" below).

---

## What's in this package

```
ScanMastery_MSK/
├── index.html                         ← landing page, 10 module cards
├── msk_foundations_tab1.html          ← Module 01: Foundations
├── msk_shoulder_tab2.html             ← Module 02: Shoulder
├── msk_elbow_tab3.html                ← Module 03: Elbow
├── msk_wrist_hand_tab4.html           ← Module 04: Wrist & Hand
├── msk_hip_pelvis_tab5.html           ← Module 05: Hip & Pelvis  (see "Hands-off" below)
├── msk_knee_tab6.html                 ← Module 06: Knee
├── msk_ankle_foot_tab7.html           ← Module 07: Ankle & Foot
├── msk_rheumatology_tab8.html         ← Module 08: Rheumatology
├── msk_sports_medicine_tab9.html      ← Module 09: Sports Medicine
├── msk_exam_review_tab10.html         ← Module 10: Exam Review
│
├── case_library/                      ← clinical case images + short clips
├── course_images/                     ← anatomy diagrams, probe photos, lecture stills
└── images/                            ← per-module image sets (anatomy, pathology, video)
```

Every asset referenced by the HTML is inside this package. The package is self-contained — no external CDN dependencies beyond Google Fonts (loaded over HTTPS).

---

## How to serve it

Any static host works. Three options in order of simplicity:

**Option A — drop into an existing route.** Copy the whole `ScanMastery_MSK/` directory under your site's static root (e.g., `/public/scan-academy/msk/`). Point a route at `index.html` and you're done.

**Option B — Replit static deployment.** Create a Static deployment, set the public directory to this folder, and deploy. The entry point (`index.html`) will be served at the deployment root.

**Option C — quick local preview.**
```bash
cd ScanMastery_MSK
python3 -m http.server 8000
# open http://localhost:8000/
```

There is no `package.json`, `requirements.txt`, or build step. Nothing to install.

---

## Where this mounts on the site

The landing page (`index.html`) has a top "Back to Courses" link pointing at `/scan-academy`:

```html
<a href="/scan-academy">← Back to Courses</a>
```

This assumes the broader ScanMastery catalog lives at `/scan-academy` on the site. If your catalog lives somewhere else, update that one `<a href>` in `index.html`. Every other link inside the course is relative (`msk_shoulder_tab2.html`, `images/...`, etc.), so the course works regardless of what mount path you choose.

---

## Architecture conventions (so you know what you're looking at)

- **One HTML file per module.** Each tab is a single self-contained HTML file with inline CSS and inline JavaScript. No external `.css` or `.js` files. This is a deliberate constraint — it keeps each module independently portable and trivial to preview.
- **Tab navigation.** Every tab has an identical nav bar at the top ("◆ 01 02 03 … 10") plus `←` / `→` prev/next links, and bottom nav buttons ("Previous Tab / Back to Course / Next Tab"). All relative links; all resolve.
- **Landing page (`index.html`).** 10 module cards, each linking to a tab file. Clean grid layout, no routing magic.
- **Knowledge Checks (KCs).** Inline quiz widgets at the end of each tab. Scoped with `.closest('.knowledge-check')` — no global DOM IDs, no cross-tab collisions.
- **Lightbox.** Click any clinical image to enlarge. Pure DOM — no library.
- **TOC scrollspy.** Left-rail table of contents highlights the current section as the reader scrolls. Uses `IntersectionObserver`.
- **No framework.** No React, no Vue, no Tailwind build. Just vanilla HTML/CSS/JS.
- **No audience filter / role-picker widget.** Earlier prototypes shipped a "role bar" that highlighted sections per audience. It was removed deliberately — the reader is trusted to skip sections that don't apply to them, the way you'd skip a chapter in a textbook. Do not reintroduce it.

---

## Do NOT modify

- **`msk_hip_pelvis_tab5.html` (Module 05: Hip & Pelvis).** This module is maintained directly by the course author (Jag). Do not rewrite its content, restructure its sections, or "clean up" its markup. Ship it exactly as-is.
- **Clinical content generally.** Threshold values (e.g., "median nerve CSA > 10 mm² at tunnel inlet"), scan protocols, pathology captions, and case data are authored by a clinician. Do not edit them unless instructed. Chassis edits (nav, typography, layout) are fine.
- **Image paths.** Don't rename `course_images/`, `images/`, or `case_library/`. Don't flatten them. The HTML has hundreds of hard-coded relative paths.

---

## Safe changes

If you need to integrate this course into a broader site, these changes are safe:

1. **The top "Back to Courses" link** in `index.html` (one `<a href="/scan-academy">`). Change the href to whatever your catalog route is.
2. **Adding a wrapper header/footer** via your site's template system — as long as you don't alter the course's own `<body>` content.
3. **Adding analytics** — a single `<script>` tag near `</body>` in each HTML file is fine. There are 11 files (`index.html` + 10 `msk_*tab*.html`).
4. **Adjusting the `<title>`** if your site has a naming convention for course pages.

Everything else should stay as-is unless the course author requests a change.

---

## Verification

Before going live, open `index.html` in a browser and:

1. Click each of the 10 module cards on the landing page — verifies every tab loads.
2. On any tab, scroll through. Verify images load (no broken thumbnails).
3. Click a clinical image — verify lightbox opens and closes.
4. Scroll to the bottom of a tab and click through a Knowledge Check — select an answer and verify you get immediate feedback.
5. Use the top-nav `01 … 10` buttons to jump between tabs.
6. Use the bottom-nav "Previous Tab / Next Tab / Back to Course" buttons.

There are no known errors. The course was smoke-tested (jsdom) and reports `0 JS errors` across all 10 tabs.

---

## Versioning

This package was built on 2026-04-19 from internal revision `2026.1`. The `TECHNICAL_SWEEP_2026-04-18.md` file in the source tree has the most recent audit trail (not included in this package — ask the author for it if you need the engineering history).

---

## Who to contact

Course author: Jag (sportsimaging@ccmsu.com). Any clinical-content question, any "can we reorder the sections" question, any "should we change this threshold" question — route to Jag.
