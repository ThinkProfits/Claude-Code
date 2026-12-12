---
name: callrail-phone-number-rule
description: Andrew's standing rule for every client site with CallRail - only the main number in copy, links and schema, never a tracking/pool number, not even as visible text
metadata:
  type: feedback
---

**Rule (Andrew, #clearset 2025-11-22 and 2026-11-10; Francis confirmed it applies to all clients on 2026-12-12):**

- The site only ever contains the client's **main number**, and every mention is a `tel:` link to it.
- CallRail swaps that main number on the live page for each visitor.
- **Never hard-code a CallRail tracking or pool number**, in visible text, in `tel:` links or in schema.
  - **Visible text counts.** If the text shows a tracking number and the link dials the main number, the text never swaps, and the visitor sees two numbers.
  - **Schema and citations** use the main number only, because CallRail can't swap numbers inside schema.
- A number seen on the live site (or in a screenshot) may be a swapped pool number. Never copy a number from the rendered page into content. Take it from the client file.
- **Exception:** a widget the client set up on purpose with a CallRail number (e.g. Sean's mobile call bar on Clearset, per Andrew 2026-12-12). Leave it in place and report the conflict; don't change it.

**Why:** hard-coded tracking numbers break the dynamic swap and credit calls to the wrong source, which skews the call reports Andrew uses for SEO and PPC.

**How to apply:**
- Before publishing any page, blog, GBP post or schema, check every phone number against the client file's main number.
- Main numbers:
  - Vision: 250-470-9552 (`clients/Vision/CLIENT.md`)
  - Clearset: (778) 825-1032 (`clients/clearset/CLIENT.md`)
- When auditing, read the raw server HTML (before CallRail's script runs), not the rendered page.
- Known Vision tracking numbers found hard-coded: 778-760-1221, 778-946-6884, 778-402-9661, 778-760-2066. The last one was fixed on the emergency and Vernon pages on 2026-12-12.
- **Open question for Andrew:** for a second location's own LocalBusiness schema, use that location's GBP number or the main number? Vision's Vernon schema has the Vernon GBP number, (236) 599-6737. Ask Andrew before changing it.

Related: [[vision-wp-mcp-elementor-edits]], [[vision-wp-revision-history]].
