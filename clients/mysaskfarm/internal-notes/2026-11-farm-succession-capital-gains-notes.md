# Internal notes: Farm Succession and Capital Gains (November 2026), review change log

Not client facing. The November draft is already "With Client" (BLOG Masterlist), so it was **not** rewritten. Only real errors were fixed in `../blogs/2026/2026-11-farm-succession-capital-gains.md` on 2026-11-30. **Mirror each change below into the client's Google Doc by hand** (the `.md` and the Google Doc don't sync). The `.docx` was rebuilt.

The draft still uses the older all-in-one format (editor note, GBP/social and implementation notes inside the `.md`). That was left as-is to avoid restructuring a file the client already has; if the Google Doc contains those internal sections, remove them there per `memory/client-facing-blog-drafts.md`.

## Review pass 1 (2026-11-30): changes made

| # | Section | Current text (find in Google Doc) | Replace with | Why |
|---|---|---|---|---|
| 1 | How Capital Gains Work (link) | link to `https://mysaskfarm.com/acre-farmland-worth-saskatchewan/` | `https://mysaskfarm.com/blog/how-much-farmland-acre/` | Old URL returns **404**; the September post went live at a different slug under /blog/ |
| 2 | Succession Planning (link) | link to `https://mysaskfarm.com/sell-farmland-unit-or-pieces/` | `https://mysaskfarm.com/blog/should-you-sell-your-saskatchewan-farmland-as-a-unit-or-in-pieces/` | Old URL returns **404** |
| 3 | Succession Planning (link) | link to `https://mysaskfarm.com/feeling-the-weight-of-selling-your-farmland-lets-navigate-it-together/` | `https://mysaskfarm.com/blog/feeling-the-weight-of-selling-your-farmland-lets-navigate-it-together/` | Old URL only works through a 301 redirect; link the live URL directly |
| 4 | What to Do Before You List, step 5 (link) | link to `https://mysaskfarm.com/best-time-sell-farmland-saskatchewan/` | `https://mysaskfarm.com/blog/best-time-sell-farmland-saskatchewan/` | Same: 301 redirect, link the live URL |
| 5 | The Lifetime Capital Gains Exemption, para 1 | "According to CRA, the LCGE for qualified farm or fishing property is $1,250,000 for 2025," | "According to CRA, under proposed changes, the LCGE for qualified farm or fishing property is $1,250,000 for 2025," | CRA's own pages (Line 25400, modified 2026-02-05; RC4060 Ch. 6, modified 2026-04-16) still say the $1,250,000 figure is "under proposed changes". The draft stated it as settled law |
| 6 | FAQ "How much is the lifetime capital gains exemption for farmland?" | "...at $1,250,000 for 2025, which is a maximum deduction..." | "...at $1,250,000 for 2025 (under proposed changes), which is a maximum deduction..." | Same as #5 |

All four replacement links returned HTTP 200 on 2026-11-30.

## Review pass 2 (2026-11-30): changes made

| # | Section | Current text | Replace with | Why |
|---|---|---|---|---|
| 7 | Transferring Farmland to a Child While You're Alive | "to a child (a definition that includes grandchildren and great-grandchildren in some cases)" | "to a child (CRA's definition also includes grandchildren, great-grandchildren and a child's spouse or common-law partner)" | RC4060 Ch. 6 lists grandchildren, great-grandchildren and a child's spouse/common-law partner as children for this rule without qualification; "in some cases" was inaccurate and the spouse category was missing |
| 8 | Meta description character count (header line, internal) | "(157 characters)" | "(158 characters)" | Script count is 158. Still within the 150 to 160 range; no wording change |

## Verified and left unchanged (canada.ca, 2026-11-30)

- One-half taxable capital gain for 2025 (RC4060 Ch. 6). The cancelled inclusion-rate increase wording stands.
- QFFP: 24-month ownership by you, spouse/common-law partner, child, parent or family farm partnership; "used mainly" in farming with a family member "actively engaged on a regular and ongoing basis"; gross revenue test for some property; different rules for land acquired before June 18, 1987 (the draft's "depends on when you acquired it" is consistent).
- LCGE $1,250,000 for 2025, maximum deduction $625,000; "Indexation of the LCGE will resume in 2026" (RC4060).
- Transfer on death to a child: within 36 months of death; land used mainly in farming on a regular and ongoing basis by the deceased, spouse/common-law partner or any child (matches the draft).
- Lifetime transfer to a child: Canadian-resident child; any amount between ACB and FMV (UCC to FMV for depreciable property, not relevant to bare land).
- Statistics Canada per-acre figures ($1,798 in 2021, $2,943 in 2025): match Table 32-10-0047-01 as recorded in the September post's notes.

## Still open (not changed)

- **`[PM TO VERIFY]` 2026 LCGE amount:** still unresolved. CRA's Line 25400 page (modified 2026-02-05) shows 2024 and 2025 only. Secondary sources (an accounting firm blog) cite $1,275,000 for 2026, matching the AAFC figure noted on 2026-10-23, but no canada.ca page confirmed it on 2026-11-30. Keep the placeholder; do not publish a 2026 figure until CRA lists it.
- **Primary keyword use:** "how to avoid capital gains on inherited farmland canada" appears once verbatim (intro, without "canada") plus the FAQ question form. Below the 5 to 7 target, but the post is with the client and this isn't an error; flag only if Andrew wants an SEO tweak.
- **Word count** is about 1,976 words (H1 through FAQ, excluding image notes and placeholders), close to the 2,000 cap. The fixes above added about 10 words.
- **Slug:** the draft lists `/farm-succession-capital-gains-saskatchewan/`. Live posts sit under `/blog/`, so it will publish at `https://mysaskfarm.com/blog/farm-succession-capital-gains-saskatchewan/`. Set the slug manually in WordPress (posts 3 and 4 got auto-generated long slugs).
- The implementation notes inside the `.md` say "Internal links (6 distinct)" but list 5 paths; the actual count is 5 distinct internal destinations. Internal only.
- The October post's editor note asks for a link to this post once live; update it with the `/blog/` URL above.
