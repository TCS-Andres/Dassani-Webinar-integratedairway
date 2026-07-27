# Integrated Airway Practice Institute — Landing Page

Enrollment landing page for Dr. Meghna Dassani's **Integrated Airway Practice® Institute** —
an annual membership / complete practice-transformation program for dentists building
airway-centered practices.

## Design
Same design system as the *So What / Done Overthinking* webinar page (Dr. Dassani's personal
brand): blush/pink/plum/emerald/navy palette, DM Serif Display + DM Sans + Allison (script
accent), inline-SVG accents. Static HTML + Tailwind (CDN) + AOS scroll animations. No build step.

Open `index.html` directly, or deploy the folder as-is to Vercel / Netlify / Cloudflare Pages /
GitHub Pages.

## Structure
```
.
├── index.html     # enrollment page (standalone + funnel destination)
├── webinar.html   # free webinar registration page (ad landing / top of funnel)
└── images/        # IAPI logomark (iapi-logo.webp) + favicon, Dr. Dassani photos,
                   # community/event photos, and the featured-*.png press logos
```

## Brand assets
Uses the official **Integrated Airway Practice® logomark** (green "ai" monogram — shown in
full color on light sections, as a white silhouette on dark). The favicon is generated from
it. The "Community" section uses two real IAPI event photos. The instructor section has an
**"As Featured In" looping logo carousel** (Forbes, TEDx, Medium, Fox 34, WBOC, WRDE, SWAAY,
Oxford Talks, BRAINZ): each press logo was background-removed and rendered in one uniform dark
tone (`#1A1A1A`) via `images/featured-*.png`, so they read cleanly on the light background.
The marquee pauses on hover and falls back to a static wrap under `prefers-reduced-motion`.
Original logo source files are preserved in `press-logos-src/` (not used by the page).

## Content source
Content adapted from https://www.integratedairwaypracticeinstitute.com/ — headline, the
five curriculum pillars, the Integrated Airway Practice® framework (6 steps), the four
progression levels, membership perks, the "imagine one year from now" outcomes, pricing,
instructor bio, and FAQ.

## The funnel (two pages, one design system)
- **`webinar.html`** — a focused free-webinar registration page (single "Register Free" goal,
  minimal nav, countdown, credibility carousel). This is the **ad landing page** / top of
  funnel. Its CTAs funnel down to the enrollment page, and the post-registration message
  invites the same.
- **`index.html`** — the enrollment page. Works **standalone** (organic, SEO, direct links)
  *and* as the **funnel destination**. Its "Join Free Webinar" CTAs point to `webinar.html`
  (for visitors not yet ready for the paid membership), so the two cross-link both ways.
  Registration lives only on `webinar.html`; the enrollment page's embedded webinar section
  keeps the "message from Dr. Dassani" video and hands off to it.

Primary CTAs used consistently: **Enroll Now** (→ `#enroll` pricing on `index.html`) and
**Join Free Webinar / Register Free** (→ `webinar.html`).

## Before going live
1. **Enrollment / checkout links** — the two **Enroll** buttons in the pricing section
   currently open a `mailto:` to meghna@meghnadassani.com as a functional placeholder.
   Replace both `href`s (marked with `TODO` comments) with the real checkout links
   (e.g. Stripe) — one for the **$649/mo monthly** plan, one for the **$7,000 paid-in-full** plan.
2. **Webinar date/time** (`webinar.html`) — the page uses a placeholder date (Wed Aug 19, 2026,
   7 PM CT). Set the real date in three synced spots: the hero **pills**, the **final-CTA line**,
   and the **`WEBINAR_DATE`** constant that drives the countdown. For an evergreen/on-demand
   webinar, remove the `#countdown` block + timer instead. The registration form posts to
   FormSubmit — swap to the webinar platform (Zoom/WebinarJam) or Kit when ready.
3. **Webinar video embed** — once the "message from Dr. Dassani" video is filmed, paste the
   Vimeo/YouTube embed URL into the `VSL_EMBED_URL` constant near the bottom of `index.html`
   (the video lives in the enrollment page's webinar hand-off section). Until then it shows a
   styled title card with a "coming soon" chip, so the page can ship first.
4. **Testimonials** — the source site shows placeholder testimonials that reference an
   unrelated *"Financial Freedom Bootcamp"* (Martin Marino, Bill Bayaud, Susan Smith). Those
   were **intentionally not copied**. Add real dentist/member quotes in the clearly-marked
   `TESTIMONIAL SLOT` comment block (in the "Community" section).
5. **Contact email** — all contact points use meghna@meghnadassani.com. Swap to a dedicated
   Institute inbox if one exists (the source operates under *Sleep. Breathe. Dream LLC*).
6. **OG images** — both pages use a placeholder (a repo-hosted photo of Dr. Dassani). Give
   each its own 1200×630 graphic (`index.html` = program, `webinar.html` = webinar); see the
   TODO in each `<head>`.

## Notes / faithfulness
- The **paid membership** (enrollment/pricing) is the core offer; the **free webinar** is a
  no-cost, top-of-funnel entry point that leads into it.
- Headings use Title Case; layout is mobile-first (image-led hero, stacked cards, a two-CTA
  mobile sticky bar) with trimmed copy for balance.
- No CE-credit or accreditation is claimed; the source makes no such claim, and the FAQ
  reflects that ("it's more than a CE course").
