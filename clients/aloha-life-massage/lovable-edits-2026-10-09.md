# Aloha Life: Lovable edits from Shawn's call (2026-10-09)

Project: **Maui Luxury Spa** (`f52a47a4-163a-4052-b86a-67809f0d334c`), Shawn's workspace. Not the "Remix (Aloha Life Massage)" project (`aa57ab0f`), which is a separate lotus-logo variant.
Editor: https://lovable.dev/projects/f52a47a4-163a-4052-b86a-67809f0d334c
Not published. Preview needs a Lovable login.

## Done (each verified by diff)

| # | Task | Commit | Notes |
|---|---|---|---|
| 2 | Premium VIP moved to Massage dropdown | cde9f4d | VIP copy softened: no "late-night", same-day "possible when a massage therapist is available" |
| 3 | Couples massage removed | a4d4012, ed3861b | Page deleted, `/couples-massage-maui` redirects to `/massage-services-maui`. Couples Facial and Back Facial removed too (dropped at 2026-06-17 meeting). Couples/sunset copy on area pages rewritten. |
| 4–6 | Hot Stone + Pregnancy added to dropdown; "In-Room" wording removed | bd07430 | Pregnancy = $30 add-on (matches Acuity "Pregnancy Massage Upgrade"). Hot stones = included in Silver/Gold/Platinum. |
| 8 | Pricing matched to Acuity + deep links | b42ff04, b248158 | See pricing below. Every package card links to its own Acuity category, plus a "group options" link. |
| 9 | What to Expect page under About | b248158 | `/what-to-expect`, in About dropdown after About Us |
| 10 | Footer rebuilt | 5d8a072, e475522 | Columns: Massage, Spa, About, Service Areas, Contact. `id="footer-reviews"` slot ready for the review widget. |
| — | Excluded areas removed | 5d8a072, e475522 | Wailuku, Kahului, Hana pages removed and redirected to `/service-areas`; "all of Maui" changed to "the island of Maui" |

## Individual massage service pages (same day, second request)

One data file (`src/data/massageServices.ts`) plus one dynamic route (`/massage-services-maui/:slug`) rendered by the existing `FocusedServicePage`. Commits dddbf62, b36545b, 16b8f17. The copy is our rewrite of the live alohalifemassage.com service pages, with their medical claims (depression, immune, detox) left out.

Slugs were chosen from Google Keyword Planner US volumes (Semrush API units were at zero):
- "lomi lomi massage maui" gets 320/mo vs "lomilomi" at 10, so the slug is `lomi-lomi-massage`.
- "prenatal massage maui" gets 90/mo vs "pregnancy" at 0, so the slug is `prenatal-massage`. The nav label stays "Pregnancy Massage".
- Other volumes: deep tissue 320/mo, therapeutic 260/mo, Swedish 70/mo.

| Page | New URL | Live-site URL to 301 at cut-over | Target keyword |
|---|---|---|---|
| Deep Tissue | /massage-services-maui/deep-tissue-massage | /services/deep-tissue-mobile-massage/ | deep tissue massage maui |
| Swedish | /massage-services-maui/swedish-massage | /services/swedish-mobile-massage/ | swedish massage maui |
| Therapeutic | /massage-services-maui/therapeutic-massage | /services/therapeutic-mobile-massage/ | therapeutic massage maui |
| Lomi Lomi | /massage-services-maui/lomi-lomi-massage | /services/lomilomi-mobile-massage/ | lomi lomi massage maui |
| Sports | /massage-services-maui/sports-massage | /services/sports-mobile-massage/ | sports massage maui |
| Hot Stone | /massage-services-maui/hot-stone-massage | /services/hot-stones-mobile-massage/ | hot stone massage maui |
| Prenatal | /massage-services-maui/prenatal-massage | (none) | prenatal massage maui |
| Premium VIP | /massage-services-maui/premium-vip | /services/premium-mobile-massage-therapy-services/ | — |

Search intent for all: commercial/local (book a mobile massage). The old `/premium-mobile-massage-therapy-services` redirects to the new VIP URL. Hub cards show "Learn more" links. The nav, the footer and every old `#anchor` link point to the new pages. Two approved blog.ts edits: the sports link, and "evening sessions" changed to "your first day on the island".

## Area tiles linked (commit e69d15c)

The 9 tiles in the "We come to you" section (`AreasGrid.tsx`, on the home page and every service page) now link to `/service-areas/<slug>`. Rows are centred, a "See all service areas" link is added below, and the VIP blurb now says "massage therapists".

## Individual facial pages (2026-10-14, commits 6a52731, aa72304)

`src/data/facialServices.ts` + `/facial-services-maui/:slug`, on the same template as the massage pages. Copy is new (the live site has no facial pages), so the "what's included" details are generic. **Dani needs to confirm them.**

| Page | URL | Booking |
|---|---|---|
| Classic Facial | /facial-services-maui/classic-facial | "Call to Book" (tel:), because it isn't on Acuity |
| Hydrating Facial | /facial-services-maui/hydrating-facial | Acuity Skin Care, $149 |
| Anti-Aging Facial | /facial-services-maui/anti-aging-facial | Acuity Skin Care, $149 |
| Microneedling | /facial-services-maui/microneedling | Acuity Skin Care, $235 (ProCell microchanneling) |

- `/microneedling-maui` and `/microchanneling-maui` redirect to the new microneedling page. The old page's unverified claims ("medical-grade numbing", "sterile single-use cartridges", "series of 3") were dropped.
- Keyword Planner, US, monthly: "facial maui" 170 (the hub's term), "microneedling maui" 50, "microchanneling maui" 0, "hydrafacial maui" 40 (not offered). Individual facial terms are about 0.
- Target keywords: "<facial> maui", "microneedling maui". Search intent: commercial/local.

### Imagery problem (site-wide, open)
Lovable reviewed every stock image. Only `lanai.jpg` (one table, daytime, no people) meets Dani's rules (no side-by-side couples imagery, no evening/sunset):
- `couples.jpg`: two guests getting side-by-side facials. **Removed from all uses** (facial hub, home Facial card, one blog). Replaced with lanai.jpg; the file is kept.
- `signature.jpg`: two massage therapists working side by side at sunset. Breaks both rules.
- `lanai2.jpg`: two tables side by side.
- `sunrise.jpg`: reads as sunset.
- `beachfront.png`: two tables, golden hour.
These are still used across the home page, the massage, facial and waxing pages, 5 of 7 massage detail pages, 3 of 4 facial detail pages and 9 blogs. Fix: get real daytime Maui photos from Dani (one guest or one table). Don't use AI images of non-Maui places (2026-06-17 rule).

## Pricing source (Acuity, pulled 2026-10-09)

Booking site: https://AlohaLifeMassageAppointmentBooking.as.me/ . Acuity shows prices including Hawaii GET (4.712%). The site shows base prices.

- Bronze: 60 $149 · 75 $175 · 90 $199 · 120 $299
- Silver: 60 $175 · 75 $205 · 90 $235 · 120 $323
- Gold: 75 $249 · 105 $299 · 120 $350
- Platinum: 120 $499 · 150 $569
- Facials: Hydrating 60 $149 · Anti-Aging 60 $149 · Microchanneling (ProCell) 60 $235. The Classic Facial isn't on Acuity, so the site says "call to book".
- Pregnancy upgrade $30. Travel fees: Lahaina/Kaanapali $25, Kapalua $30, Launiupoko $20, Ulupalakua $30.
- **Waxing is not on Acuity.** The waxing bundle prices on the site were made up by Lovable. Left as they are on purpose (Dani may remove waxing); revisit.

## Still open

- **1. Logo / brand name "Aloha Life Mobile Massage & Spa"**: the homepage header now shows the "MOBILE MASSAGE & SPA" logo (seen in the Lovable screenshot, 2026-12-22). The dark version was not checked. **Still open:** page copy and meta still say "Aloha Life Mobile Spa". Update `BRAND` in `src/data/site.ts`, meta and schema once Shawn settles the business name (D1).
- **7. Turn PPC back on**: needs someone with Google Ads access. No write access from Claude. Conversion tracking has been down about 90% year over year since June 2026, so fix tracking first or the campaign runs blind. Suggested budget US$5–20/day, depending on season and whether tracking is fixed. Keep the Hana/Nahiku/Wailuku/Kahului exclusions and the adult-intent negatives.
- **11. Footer GBP reviews**: decision is a free widget (e.g. Trustindex). A team member creates the widget account and connects the GBP, then gives the embed code to Lovable to place in `#footer-reviews`. The hard-coded "240+ reviews" stays until then (GBP had 257 in Aug 2026).
- Valentine's couples blog (`src/data/blog.ts`, slug `couples-massage-maui-valentines-in-room-guide`) still promotes couples and side-by-side massage and a "sunset slot". The wedding blog also says "couples massage the evening before". Needs a decision: rewrite or remove.

## SEO safe fixes from the 2026-11-25 audit (sent 2026-11-25/26)

Source: [new-site-seo-audit-2026-11-25.md](new-site-seo-audit-2026-11-25.md). Only fixes that need no client decision. Each was checked against its diff.

| # | Batch | Commit | Verified |
|---|---|---|---|
| 1 | "Therapist" wording sweep: every standalone "therapist(s)" → "massage therapist(s)" / "massage therapists and estheticians" in 13 files. Review quotes, team role titles and "Shiatsu therapist father" left alone. | 9b1ef91 | Yes (diff read; no "massage massage" doubles) |
| 2 | Schema/head clean-up: static DaySpa JSON-LD removed from index.html; meta keywords removed; favicon type fixed; all aggregateRating + Review markup removed (home, service areas, reviews); ServiceAreas/ServiceAreaDetail now use the shared businessLd; bundles Product → Service; NotFound gets title + noindex; footer tel:+1; optional `modifiedIsoDate` on posts. `noindex, nofollow` kept (pre-launch). Lovable also added AGENTS.md, roadmap.md and a metadata test. | d734235 | Yes |
| 3 | Titles ≤60 chars (suffix "Aloha Life"), 3 meta descriptions, area H1 → "Mobile Massage in <Area>, Maui", Deep Tissue + Premium hub links, hub durations, "guaranteed" H2 removed, superlatives/area-scope fixes. Homepage H1 NOT changed (Shawn's call). Join Our Team and Retreats titles left long (not in scope). Two blog metaTitles are 61 characters. | fa98f89 | Yes (grep: no "guaranteed", area H1 + hub links present) |

Not done (need decisions D1–D8 in the audit): prerender/SSR, server 301s, domain/NAP, forms, analytics, blog re-import, waxing, retreats.

## Status check 2026-12-22

Read from source at the latest commit, `fa98f89` (2026-11-25). Not published, no edits since. One Lovable draft exists ("Aloha Life Massage", created 2026-10-08) with no edits in it. Pages were not checked visually beyond the homepage screenshot. Page speed and Lovable's hosting options (prerendering, real 301s) are untested.

**Built:** 46 URLs in `sitemap.xml`: home, 3 service hubs, 7 massage pages, VIP, 4 facial pages, Brazilian waxing, service-area hub + 9 areas, About, What to Expect, Retreats, Reviews, FAQ, Join Our Team, blog index + 12 posts.

| Audit # | Blocker | Status |
|---|---|---|
| P0-1 | Prerender / SSR | Open: nothing in `package.json`, `index.html` body is an empty `#root` |
| P0-2 | Sitewide `noindex, nofollow` | Still on. Correct before launch, remove at cut-over |
| P0-3 | Production domain | Open: still `maui-zen-on-demand.lovable.app` (D1) |
| P0-4 | Server-side 301s | Open: `<Navigate>` only, old-site URLs not mapped in code |
| P0-5 | Soft 404s | Partly fixed: `noindex` added to NotFound (d734235), no real 404 status set up |
| P0-6 | Forms | Open: all 4 only show a success toast. No Lovable database enabled |
| P0-7 | Analytics | Open: no GTM found |
| P0-8 | Blog | Open: 12 stubs, 3 posts missing |
| P0-9 | Waxing | Open: placeholder prices, some below the $150 wax-only minimum (D6) |
| P0-10 | Retreats | Open: 2026 dates, one retreat in Hana (D7) |

Also open: sunset homepage hero, and no "massage" in the homepage H1.

## Unmerged draft, 2026-12-22

Draft "2026-12-22 SEO/UX fixes: GTM, Privacy/Contact, forms, 15 blogs" (`drft_01maf3e1bdf5vvd9gasn045z9c`), created 14:45 UTC. This updates the status check above: that table describes the main version, which is still `fa98f89`. Lovable's history doesn't show who sent the requests.

| Commit | What it did |
|---|---|
| 3e1873f | GTM-55VXMC3 plus booking, phone and email click events; `/contact` and `/privacy-policy` with footer links; the 4 toast-only forms replaced with email/call buttons |
| 44ddc41 | All 15 full posts imported from the live site; Dani byline and Person author schema |
| d0000fa | QA round: FAQ questions, comparison tables and internal links restored in the blogs; Lovable hosting section removed from the privacy page |

Lovable reports the build and all 53 tests passing. We have not checked the draft visually.

Before merging:
- Confirm GA4 receives the events (Lovable says this was not tested).
- Confirm `info@alohalifemassage.com` with Dani. CLIENT.md says Dani no longer uses the old Aloha address and wanted it removed from the site, and the new buttons all send there.
- Lovable flagged that the imported blogs mention couples treatments and evening/sunset appointments. The later QA files were not checked for this.
- `sitemap.xml` was left unchanged on purpose, so it lacks the 2 new pages and 3 added posts.
