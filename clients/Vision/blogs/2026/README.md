# Vision: October 2026 blog drafts

Drafted 2026-10-26 with the `agency-blog-writer` skill and the rules in [CLIENT.md](../../CLIENT.md) section 8. These are the four **approved** October topics (BLOG Masterlist, Vision tab, **rows 88-91**, Topic Approved = TRUE).

Rows 117-120 are a different, unapproved set ("FRANCIS' TOPICS - too service page keyword focused") that covers similar subjects. They were not used and were left untouched.

Each `.md` holds the full deliverable: editor scope line, title tag, meta, slug, keywords, post, image notes, GBP post, Facebook and Instagram posts and Implementation Notes. Each `.docx` is built from its `.md` with `scripts/md_to_docx.py`.

| Row | Title | Primary keyword (Keyword Planner CA/mo) | Slug | Status |
|---|---|---|---|---|
| 88 | Boiler Repair vs. Replacement: How to Decide | boiler repair vs replacement (0; cluster: boiler replacement 170, how long does a boiler last 50) | /boiler-repair-vs-replacement/ | Draft, needs PM review |
| 89 | How Much Does Boiler Installation Cost in Kelowna? | boiler installation cost (70; boiler replacement cost 140) | /boiler-installation-cost-kelowna/ | Draft, needs Vision pricing, then PM review |
| 90 | Signs It's Time to Repipe Your Kelowna Home | signs you need repiping (0; galvanized pipes 1,000, corroded pipes 140) | /signs-you-need-repiping-kelowna/ | Draft, needs PM review |
| 91 | What a Sewer Camera Inspection Actually Finds | sewer camera inspection (480; drain camera inspection 720, peaks in October) | /sewer-camera-inspection-kelowna/ | Draft, needs PM review |

Semrush was not used for this batch. All volumes come from Google Ads Keyword Planner (Canada, Oct 2025 to Sep 2026).

## Before these go to Vision

- **`[VISION TO CONFIRM]` placeholders.** Search each file for this tag.
  - Row 89 has about 12 of them, all prices or timing, and can't go out until Vision supplies job data.
  - Row 88 needs a boiler lifespan range.
  - Row 90 needs repipe timing, cost, drywall and permit answers.
  - Row 91 needs the camera inspection price.
- **Cross-links once both boiler posts are live.** Rows 88 and 89 mention each other without a link. Add the links when both are published.
- **Live-site issues found while drafting (internal links need no approval):**
  - `/boiler-maintenance-in-winter/` links to `/boiler-services-kelowna/`, which is not a live URL. It should point to `/kelowna-boiler-services/`.
  - `/kelowna-boiler-services/` still says "Vernon & Penticton". It also still shows the FortisBC "up to $150" rebate, which may have expired (see CLIENT.md section 12).
  - `/residential/plumbing/clogged-drain-kelowna/` mentions "trenchless pipe repair" under sewer repair, but Vision does not do trenchless sewer. Row 91 links to this page, so fix it first.
- **kelowna.ca returned 403.** No City of Kelowna claims are made, so private sewer lateral responsibility and water hardness figures were left out. Gas permit facts come from Technical Safety BC.
- Run the blog-review-prompt in a fresh chat, then Andrew reviews, then Vision approves. Real Vision photos only.

## Drive and masterlist (2026-10-26)

Each post is uploaded as a Google Doc to Vision > Jobs > SEO > Blogs (2026). The doc holds only the title tag, meta, slug and the post itself (H1 through FAQ). The GBP post, social posts and notes are only in the `.md` here. The masterlist rows 88-91 link the docs. If you edit a `.md`, update its Google Doc too, because they don't sync.

# November and December 2026 blog drafts

These were drafted on 2026-11-30 with the `agency-blog-writer` skill. They are the eight approved rows in the BLOG Masterlist (Vision tab, November and December, Topic Approved = TRUE). The unapproved "FRANCIS' TOPICS" rows were not used.

Each post had a first draft, then two full review-and-rewrite passes. What each pass changed is logged in `internal-notes/<slug>-notes.md`, along with the scope line, image note, GBP post, social posts, sources and implementation notes. The client-facing `.md`/`.docx` holds only the title tag, meta, slug, keywords and the post.

| Month | Title | Primary keyword (Keyword Planner CA/mo) | Slug | Status |
|---|---|---|---|---|
| Nov | Why Does My Drain Smell Bad? | why does my drain smell (40; sewer smell in bathroom 480) | /why-does-my-drain-smell/ | Draft, needs PM review |
| Nov | No Hot Water? Here's How to Figure Out What's Going On | no hot water in house (880) | /no-hot-water-in-house/ | Draft, needs PM review |
| Nov | Warning Signs of a Clogged Pipe (Before It Becomes a Flood) | signs of a clogged pipe (0; clogged pipes 170) | /clogged-pipe-warning-signs/ | Draft, needs PM review |
| Nov | How to Lower Your Gas Bill This Winter in the Okanagan | how to lower gas bill in winter (10; fortisbc rebates 1,000) | /lower-gas-bill-winter-okanagan/ | Draft, needs PM review. FortisBC rebates were checked on 2026-11-30; check them again at publish |
| Dec | How Much Does It Cost to Switch to a Tankless Water Heater in Kelowna? | tankless water heater cost (1,600) | /tankless-water-heater-cost-kelowna/ | Draft. Blocked: 6 `[VISION TO CONFIRM]` price placeholders (conflicts with the CLIENT.md section 8 ban) |
| Dec | Winterizing a Vacant or Seasonal Okanagan Property | winterizing a vacant home (10) | /winterizing-vacant-home-okanagan/ | Draft. Vision needs to confirm its drain-down service and steps |
| Dec | Keep Your Gas Meter and Appliance Vents Clear This Winter | gas meter covered in snow (90; 880 in Jan) | /gas-meter-covered-in-snow/ | Draft. Publish early December |
| Dec | Slow Hot Water in the Morning? Here's What's Actually Going On | slow hot water in the morning (0; hot water recirculation pump 590) | /slow-hot-water-morning/ | Draft. Vision needs to confirm it installs recirculation pumps |

Semrush had no API units on 2026-11-30, so there was no PAA pull. The FAQs come from Keyword Planner question variants.

Open rule conflict: Andrew's CLIENT.md feedback (2026-10-30) says no inline image notes and no placeholders, while `memory/client-facing-blog-drafts.md` (2026-11-10) asks for inline `[IMAGE: ...]` notes. These drafts keep the image notes.

Live-site issues found: `/fortisbc-rebate-deadlines-2025/` and `/plumbing-heating-rebates/` are stale. `/smart-ways-to-save-on-air-conditioning-and-heating-costs/` offers a "free evaluation". The emergency plumber page has a stray furnace line. Details are in the notes files.

## Drive and masterlist (2026-11-30)

Reviewed drafts are uploaded as Google Docs to the client blog folder, and the masterlist rows are set to "Needs PM Review" with the Doc linked. If you edit a `.md` here, update its Google Doc too, because they don't sync.

- Nov: [drain smell](https://docs.google.com/document/d/1PuNPjI1fu8g8XoFJvN3Bk95bpT4BE-luNMsrDbIz0jA/edit) · [no hot water](https://docs.google.com/document/d/1gYazH8BGXA5jV6mcxwoqVmaHmYCPbd160wjbUask_JY/edit) · [clogged pipe](https://docs.google.com/document/d/1mQ0paL8lXSOFOpPAls_3MJSp1JW1pg2shTw3JOozwzk/edit) · [gas bill](https://docs.google.com/document/d/1yeYnVnSm3xKD-GdSWDeEiAInIrmEhyfMscgK_Ccih3w/edit)
- Dec: [tankless cost](https://docs.google.com/document/d/1uTwCw0N1vxI2R42tRZkTLzUdPGcaA51GP3atw_0bKqw/edit) · [vacant property](https://docs.google.com/document/d/1-bWiAcMWINhlH3mkPJOLxlmFEUgMPLxiEoC2yGr3QJg/edit) · [gas meter](https://docs.google.com/document/d/1v14_Q3lrkk97AwpHGDKWK3h3_q8F8sb8mvaoDi44Gk0/edit) · [slow hot water](https://docs.google.com/document/d/1Ufl_LC2IYpgHJDpi52Rk-c7UbIbbIIBoWHkE_v9AFak/edit)
- Masterlist: Vision tab rows 92-99, column E.
