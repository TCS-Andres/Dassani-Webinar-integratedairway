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
├── index.html   # the landing page
└── images/      # IAPI logomark (iapi-logo.webp) + favicon, Dr. Dassani photos,
                 # community/event photos, and the BRAINZ press logo
```

## Brand assets
Uses the official **Integrated Airway Practice® logomark** (green "ai" monogram — shown in
full color on light sections, as a white silhouette on dark). The favicon is generated from
it. The "Community" section uses two real IAPI event photos; the instructor section shows a
BRAINZ "as featured in" press badge.

## Content source
Content adapted from https://www.integratedairwaypracticeinstitute.com/ — headline, the
five curriculum pillars, the Integrated Airway Practice® framework (6 steps), the four
progression levels, membership perks, the "imagine one year from now" outcomes, pricing,
instructor bio, and FAQ.

## Before going live
1. **Enrollment / checkout links** — the two **Enroll** buttons in the pricing section
   currently open a `mailto:` to meghna@meghnadassani.com as a functional placeholder.
   Replace both `href`s (marked with `TODO` comments) with the real checkout links
   (e.g. Stripe) — one for the **$649/mo monthly** plan, one for the **$7,000 paid-in-full** plan.
2. **VSL embed** — once the video is filmed, paste the Vimeo/YouTube embed URL into the
   `VSL_EMBED_URL` constant in the script at the bottom of `index.html`. Until then the video
   frame shows a styled title card with a "coming soon" chip, so the page can ship first.
3. **Testimonials** — the source site shows placeholder testimonials that reference an
   unrelated *"Financial Freedom Bootcamp"* (Martin Marino, Bill Bayaud, Susan Smith). Those
   were **intentionally not copied**. Add real dentist/member quotes in the clearly-marked
   `TESTIMONIAL SLOT` comment block (in the "From the Institute" section).
4. **Lead-capture form** — the "get the curriculum guide" form posts to FormSubmit
   (meghna@meghnadassani.com). Swap to the dedicated Kit (ConvertKit) form when ready.
5. **Contact email** — all contact points use meghna@meghnadassani.com. Swap to a dedicated
   Institute inbox if one exists (the source operates under *Sleep. Breathe. Dream LLC*).
6. **OG image** — replace the placeholder (a repo-hosted photo of Dr. Dassani) with a
   program-specific 1200×630 graphic (see TODO in `<head>`).

## Notes / faithfulness
- This is an **enrollment / sales page** for a paid membership — not a dated free webinar —
  so the webinar mechanics (countdown, "save my free seat", role-based registration form)
  from the So What page were replaced with pricing tiers and enrollment CTAs.
- No CE-credit or accreditation is claimed; the source makes no such claim, and the FAQ
  reflects that ("it's more than a CE course").
