---
name: blog-fact-check-standard
description: Andrew's Oct-Dec 2026 blog review lessons that apply to every client - source every fact against the exact passage, verify links, client claims, FAQ schema and that "published" posts are really live
metadata:
  type: feedback
---

Andrew's review of the Jamie Davis Towing drafts and Munro & Crawford's client feedback (Slack, 2026-10-28 and 2026-10-29) exposed problems that apply to every client blog, not just those two.

1. **Source every external fact, linked on first mention, and open the source to confirm it says exactly that** (right publisher, right year, right figure). Drafts had invented stats and links to pages that didn't contain the claim.
2. **Check every internal link against the live sitemap and write it as a full absolute URL.** Drafts had malformed `http:///` links and guessed slugs for pages that don't exist.
3. **Never invent client experience or capabilities.** No made-up first-person anecdotes ("every fall we tow…"), and no service, equipment or phone number that isn't confirmed by the live site or the client.
4. **No overstated absolutes, and don't trust the client's old posts as a source.** Check every claim before reusing it.
5. **Time-sensitive figures** (fines, rates, limits, dates) say "at the time of writing" and link the official source.
6. **Question headings only for the main search queries. Never repeat a heading question in the FAQ. The FAQ is always the last section.**
7. **Every deliverable lists meta title, meta description (under 155 characters), slug and primary keyword.**
8. **Match the tone the client has already approved.** Munro & Crawford rejected three casual drafts in a row after earlier, more formal posts had gone over well. Before drafting, read the client's last few *approved* posts and the voice rules in CLIENT.md section 8. Don't apply a generic conversational house style.
9. **Check the claim against the exact part of the source** (added 2026-12-01). A loading link is not enough: SPIEDR drafts attributed details to the wrong FireSmart zone and the wrong fire-danger class. Resolve `[CLIENT TO CONFIRM]` items against the live site first.
10. **Secondary keywords get a cannibalisation check too**, not just the topic: search the sitemap for existing posts targeting each one before using it (SPIEDR, 2026-12-01).
11. **Proper FAQ schema on every post and page, for every client** (Andrew, 2026-12-01). Use the site's schema-aware accordion (Easy Accordion with schema on, or Elementor Toggle with FAQ schema). Coded `FAQPage` JSON-LD is fine only if every answer edit updates the code too. Confirm the live page outputs it.
12. **"Published" means the public URL loads.** Jamie Davis posts were marked Published with a WordPress preview link but never went live (2026-12-01). Check logged-out, log the real permalink, then post to GBP (every GBP the client has).

13. **Post-publish check for every client blog** (Andrew, December 2026; relayed in Grok's 2026-12-23 brief). Before calling a post done, confirm on the live page:
    - The slug does not start with `blog-` when the URL already has `/blog/`. If it went live wrong, change it, add a 301 and update internal links.
    - No link starts or ends with a space inside the `<a>` tag (it shows as an underlined gap). Google Docs exports cause this.
    - A real blog category is set, not Uncategorized, and the layout matches the client's other posts.
    - No AI-generated image without Andrew's approval. None at all for Jamie Davis.
    - The live page has exactly one valid FAQPage, and its questions match the visible FAQ.

**Why:** Andrew had to fix all four Jamie Davis posts before sending them to the client, and Munro & Crawford rejected the Notary vs Lawyer blog for tone. Each correction costs Andrew review time and client goodwill.

**How to apply:** run this as a checklist on every client blog before handoff. Per-client detail lives in section 8 of `clients/jamie-davis/CLIENT.md`, `clients/munro-crawford/CLIENT.md` and `clients/spiedr/CLIENT.md`. Related: [[blog-topic-cannibalization-check]], [[paa-research-standard]].
