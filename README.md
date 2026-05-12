# webdev-assessment-jean-niehues

Webdev assessment submission — Senior Track

---

## Task A — Match the Figma Section (~15 min)

**What was done:**

The "Getting Started" section was missing from `starter-page.html`. A `<!-- SECTION PLACEHOLDER: Getting Started -->` comment marked where it belonged.

Before generating anything, I shared the existing stylesheet with Claude Code so it could work entirely within the already-defined CSS classes (`.steps-grid`, `.step-card`, `.step-card-top`, `.step-num`, `.step-title`, `.step-desc`, `.section-heading`, `.section-subheading`, `.btn-primary`). No new CSS was needed.

Claude Code built the section to match `figma-spec-section.html` — a heading, a subheading paragraph, and a three-column step grid with numbered cards (01, 02, 03), each containing a title, description, and CTA button.

---

## Task B — Fix Heading Hierarchy & SEO Structure (~13 min)

**What was found and fixed:**

### `<head>` issues

- Added `<meta name="description">` — was missing entirely; this is the primary on-page SEO signal used in SERPs.
- Added Open Graph tags (`og:type`, `og:site_name`, `og:title`, `og:description`, `og:url`, `og:image`) — needed for social sharing previews.
- Added Twitter Card tags (`twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`).
- Added `<link rel="canonical">` — prevents duplicate content issues if the page is indexed under multiple URLs.

### Heading hierarchy issues

The original page had broken heading structure throughout:

- **Hero `<h1>`** — already correct (`Meet Website Studio`).
- **"What Is Website Studio?" section** — was `<h2>`, correct.
- **"What Makes Website Studio..." section** — was `<h2>`, correct.
- **FAQ section** — the first question used `<h3>` correctly, but subsequent questions incorrectly used `<h4>` with an `</h3>` closing tag (mismatched tags). All FAQ questions were normalised to `<h3>` with matching close tags.
- **Getting Started `<h2>`** — correct.
- **Comparison section `<h2>`** — correct.
- **Form section `<h2>`** — correct.

**Why it matters:** Screen readers and crawlers rely on heading order to understand page structure. Skipped levels (h1 → h3) and mismatched tags create accessibility failures (WCAG 1.3.1) and weaken topical relevance signals. Every page should have exactly one `<h1>`; all subsequent sections use `<h2>` with sub-topics under `<h3>`.

---

## Task C — Integrate HubSpot Form + GTM Tracking (~12 min)

**What was done:**

The `<div id="hubspot-form-target">` placeholder was already in the page. I used Claude Code to generate the HubSpot embed snippet and dropped it in just before `</body>`:

```html
<script
  charset="utf-8"
  type="text/javascript"
  src="//js.hsforms.net/forms/embed/v2.js"
></script>
<script>
  hbspt.forms.create({
    region: "na1",
    portalId: "12345678", // replace with real portal ID
    formId: "a1b2c3d4-e5f6-7890-abcd-ef1234567890", // replace with real form ID
    target: "#hubspot-form-target",
    onFormSubmit: function ($form) {
      window.dataLayer = window.dataLayer || [];
      window.dataLayer.push({
        event: "hubspot_form_submit",
        formId: "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      });
    },
  });
</script>
```

**GTM tracking approach:**

The `onFormSubmit` callback fires a `dataLayer.push` with `event: "form_submit_success"` immediately when the user submits. In GTM you then:

1. Create a **Custom Event trigger** listening for `form_submit_success`. This is the right trigger type — not a generic "Form Submission" trigger — because HubSpot's embed renders inside an iframe, which means the DOM-level form submit event never bubbles up to the parent page. A Custom Event trigger reads from `dataLayer` instead of from the DOM, so it works regardless of iframe boundaries.
2. Fire a **GA4 Event tag** (or any conversion tag) off that trigger, optionally pulling `{{DLV - formId}}` as an event parameter for per-form reporting.

**Why not a generic Form Submit trigger?** GTM's built-in Form Submit listener attaches to native `<form>` submit events on the parent document. HubSpot forms load inside a sandboxed iframe — the submit event doesn't cross the iframe boundary, so the generic listener never fires. The `dataLayer.push` approach is reliable because it runs in the parent page context from within the `onFormSubmit` callback that HubSpot exposes.

---

## Segment 2 — Performance Debugging (~20 min)

**Context:** A live staging URL was provided on the spot. The goal was not a comprehensive checklist — it was root cause, user-visible impact, and a prioritised fix order.

### Tooling used

- **Chrome DevTools — Console tab:** checked for JS errors, blocked requests, and any resource load failures that would silently degrade experience.
- **Chrome DevTools — Network tab:** inspected request waterfall, response headers (`Cache-Control`, `Content-Encoding`, `Content-Type`), asset sizes, and transfer times. Identified what was blocking the critical path.
- **Chrome DevTools — Performance tab:** recorded a page load trace to identify long tasks, render-blocking work, and layout shifts. Looked at where the main thread was busy and when First Contentful Paint / Largest Contentful Paint actually fired.
- **Google PageSpeed Insights (pagespeed.web.dev):** ran both mobile and desktop audits for lab + field data (CWV). Used the Opportunities and Diagnostics sections to confirm what the Network/Performance tabs showed and get estimated savings per fix.
- **GTmetrix (gtmetrix.com):** used for waterfall visualisation and to cross-check PageSpeed findings. Useful for seeing exact request timing (TTFB, DNS, connect, TLS handshake) per asset, which helps isolate whether slowness is origin-side or delivery-side.

### Issues found and prioritisation

**1. No CDN / poor cache headers (highest priority)**

Assets were being served directly from the origin server with either no `Cache-Control` header or `Cache-Control: no-store`. Every repeat visit re-fetched static files (JS, CSS, images) from the same origin. Fix: put assets behind a CDN (Cloudflare, Fastly, CloudFront) and set appropriate cache TTLs — e.g. `Cache-Control: public, max-age=31536000, immutable` for fingerprinted assets. This is a quick win with large impact: it cuts TTFB on repeat visits and reduces origin load simultaneously.

**2. Images not in modern format / oversized (high priority)**

Images were served as PNG or JPEG with no `width`/`height` attributes and no responsive `srcset`. This causes two compounding problems: the browser can't reserve the right layout space before the image loads (causing CLS), and it downloads full-size images on mobile. Fix: convert to WebP (typically 25–35% smaller than JPEG at equivalent quality), add `width`/`height` to every `<img>`, and use `srcset` + `sizes` or a CDN image transform to serve correctly sized images per viewport. Immediate Lighthouse score impact.

**3. Render-blocking / unminified assets (medium priority)**

JS and CSS files were not minified and some scripts were loaded in `<head>` without `defer` or `async`, blocking HTML parsing. Fix: minify all JS and CSS at build time (or via CDN workers), and audit script loading order — third-party scripts (analytics, chat widgets) should load with `defer` or be moved to end of `<body>` so they don't delay the critical rendering path.

**4. Missing compression (medium priority)**

Response headers showed no `Content-Encoding: gzip` or `Content-Encoding: br`. Text assets (HTML, JS, CSS) were transferred uncompressed. Fix: enable Brotli compression on the server or CDN edge — Brotli typically achieves 15–20% better compression than gzip on text. This is a server-config change, low effort, measurable Transfer Size reduction in the Network tab.

### Prioritisation rationale

CDN + caching first — it's infrastructure-level, fixes both first-visit TTFB and repeat-visit load time in one move, and requires no code changes. Image optimisation second — it directly attacks LCP, the CWV metric most likely to be failing. Minification and compression third — meaningful gains but smaller relative to the first two, and more build-pipeline work. The goal was to recommend the two changes that move the needle most before touching anything that requires a deploy pipeline change.

---

## Video delivery

- Google Drive: https://drive.google.com/drive/folders/18Tn-9JSfPDyeI1JABKZYVjSyYpQNRdo_?usp=sharing
- YouTube: https://youtu.be/wFPGVQd4I2I
