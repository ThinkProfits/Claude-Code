# Brief for Claude Code: Vision Plumbing — Read-Only WordPress Revision Check (`wp-vision`)

**From:** The Man (on Francis's approval, Sat 12 Dec 2026, 08:45 PHT)
**Client:** Vision Plumbing Heating Cooling (`https://visionplumbingandheating.com`)
**Mode:** STRICTLY READ-ONLY. Do not edit, restore, or publish anything on the site. One paced session via `wp-vision`.

## Goal
Pull the WordPress change history between **2026-10-27 and 2026-11-25** for three pages so we can pinpoint who edited them, when, and what the pre-Nov 3 homepage version looked like (when `/` ranked #2.9–4.3 for Kelowna plumbing head terms):

1. **Homepage:** `/`
2. **Emergency plumber page:** `/residential/emergency-plumber-kelowna/`
3. **Vernon hub:** `/vernon-plumbing-hvac/`

## What to pull (read-only)
1. **WordPress page revisions** (dates/times with timezone, author/user, and exact diffs for title, meta, H1, top H2s, main body sections, and Elementor/Yoast changes) for all three pages covering Oct 27 – Nov 25, 2026 (plus the most recent revision immediately before Oct 27 as baseline).
2. **Simple History log** (or equivalent WP activity log if installed) for Oct 27 – Nov 25, 2026 covering edits to those three pages, canonical/Yoast changes on `/vernon-plumbing-hvac/`, and any batch saves around Nov 4–5 and Nov 24–25.
3. Specifically confirm:
   - What exact revision of `/` was live before **Nov 3–4 (US/Pacific)**, and what changed in the H1/first H2/body copy (our Nov 26 diagnosis noted the old first H2 `"Local Kelowna Plumbing Company & Family-Owned Since 1986"` changed to `"Contact Kelowna's Award-Winning Plumbers"`).
   - Who fixed the canonical loop on `/vernon-plumbing-hvac/` and when.
   - What changed in the ~Nov 25 save of `/residential/emergency-plumber-kelowna/`.

## Where to report back
Save the read-only findings report to:
`E:\GrokBot\tasks\open\2026-12-12__vision__claude-report-wp-revisions.md`

Include exact revision IDs, timestamps (with timezone), authors, and key text/heading diffs so Local SEO Strategist can draft a targeted restore once Francis and Andrew review.
