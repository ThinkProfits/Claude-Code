# ThinkProfits shared memory — index

Durable facts and team rules, shared by everyone who uses this repo. One fact per file. Read the relevant file before client work. Add or update a file (and this index) whenever you learn something that the next person, or the next Claude session, will need.

## Clients and prospects
- [AANMC](aanmc-context.md): GSC access, Oct 2026 click-loss diagnosis, open questions
- [Jamie Davis Towing](jamie-davis-towing-context.md): site facts, Sept 2026 schema audit, get sign-off before H1/title/city-focus edits
- [John Sadler Plumbing & Heating](john-sadler-context.md): pointer only. Status in clients/john-sadler/CARD.md, full profile in CLIENT.md
- [John Sadler WP MCP edits](john-sadler-wp-mcp-edits.md): fragile host (pace writes), base64 raw-block same-length edits, CRLF limits, Yoast tool
- [Mujo](mujo-context.md): `wp-mujo` MCP test results (2026-10-08): what it can write (Rank Math schema via REST), watch-outs, suspicious plugin flag
- [Mujo textbook authors + ISBNs (sheet)](mujo-textbook-authors.xlsx): 38 titles, all variant ISBNs, authors from VitalSource (13/38 so far), data flags. Rebuild with `clients/mujo/authors-sheet/build_sheet.py`
- [SPIEDR](spiedr-context.md): Semrush project 2084675, tracking quirks, internal-linking gaps, `wp-spiedr` MCP
- [Vision WP MCP Elementor edits](vision-wp-mcp-elementor-edits.md): how to edit Elementor pages via `wp-vision`, plus the Elementor and Kinsta cache steps
- [CallRail phone number rule](callrail-phone-number-rule.md): Andrew's rule for every CallRail client: only the main number in text, `tel:` links and schema; never a tracking/pool number, not even as visible text
- [Vision WP revision history](vision-wp-revision-history.md): site times are UTC, Simple History purges after 60 days, pre-Nov 4 homepage = rev 37476, Vernon canonical fix not logged
- [Hotel Conchita](hotel-conchita-prospect.md): cold prospect, Website + Local SEO pitch

## Workflows and tools
- [Lovable build manager role](lovable-build-manager-role.md): Claude owns briefs, design calls and QA for Lovable page builds; verify, don't relay
- [From The Man (Grok Bot) inbox](from-the-man/README.md): notes from Francis's Grok Bot manager; at task start merge any new files into memory, then move them to `from-the-man/merged/`
- [Grok Bot team](grok-bot-team.md): The Man and its bots (incl. Analytics & Search Data, SEO & AI Briefing, Task Tracker), publishing chain, 06:00 PHT daily digest, golden rule ThinkProfits-only, Claude briefs in E:\GrokBot\tasks\open, Grok's tasks for Claude in tasks\for-claude, small Semrush lookups are Grok's, "Sir Andrew" rule, all-clients takeover is a later plan
- [Grok status 2026-12-01](grok-status-2026-12-01.md): digest merge for 11-26 to 12-01: outage, open approvals (own GBP posts not live, client drafts need reactions), Vision, Geraldine, Adaptive, MySaskFarm 404s; Claude-checked items marked
- [Grok status 2026-12-08](grok-status-2026-12-08.md): digest merge for 12-01 to 12-08: token-saving rules, Vision/Clear Set/MySaskFarm drafts held for Francis, GBP post-queue routine can't read GBP Manager's chat, open approvals
- [Grok status 2026-12-12](grok-status-2026-12-12.md): digest merge for 12-08 to 12-12 plus the Clear Set audit/brief: Rules v2.0, Clear Set items 1 and 3 fixed live by Claude (held items listed), W4 decisions, CTR research, Slack 2FA alert, open approvals
- [Grok status 2026-12-22](grok-status-2026-12-22.md): digest merge for 12-13 to 12-22: Kinsta backup security flag, industry rule A, Adaptive approval rules, Vision, Mujo is a client, open items
- [Grok status 2026-12-23](grok-status-2026-12-23.md): 12 Slack replies waiting for Send, 11 GBP drafts, Munro FAQ accordions, Aloha draft
- [WP MCP fixes 2026-12-23](wp-mcp-fixes-2026-12-23.md): Vision and Jamie Davis fixes live; Munro November blog fixed but its FAQ schema rebuild needs wp-admin; slug and link problems on other clients listed, not changed
- [Kinsta Staging PHP runbook](kinsta-staging-php-runbook.md): 7 client Staging sites still on old PHP; Live to Staging push overwrites Staging; not done
- [Project Ops setup](project-ops-setup.md): Shawn's 12-02 setup: Projects & Tasks Sheet is source of truth, Projects Manager Desk, one Grok room per client, humans decide bots execute
- [ThinkProfits site drafts by Grok](thinkprofits-site-drafts-grok.md): TP-3 blog refresh, TP-12, TP-15 approved but held; TP-9 waits on Shawn/Andrew; live-site rule breaks left for now
- [ThinkProfits own GBP](thinkprofits-own-gbp.md): GBP Manager posts direct Mon/Wed/Fri, 24 posts approved 2026-11-25, 50 unpriced services, wording rules
- [GBP brain/body split](gbp-brain-body-split.md): Claude researches and writes, Codex executes via handoff files in `gbp-handoffs/`
- [GBP audit quota blocked](gbp-audit-quota-blocked.md): gbp-audit MCP is hard-blocked at 0 req/min and needs a Cloud Console fix
- [Blog automation FAQ/accordion](blog-automation-faq-accordion-architecture.md): Make.com Google Doc to WordPress pipeline design
- [Google Ads Keyword Planner MCP](google-ads-keyword-planner-mcp.md): local server setup and account IDs
- [GSC MCP auth](gsc-mcp-thinkprofits-auth.md): signed in as the agency account; how to re-auth

## Standards (all clients)
- [Citations standard](citations-standard.md): free only, Canada first, skip VPN sites, one-try CAPTCHA rule (open question), house NAP format
- [Review replies are manual](review-replies-manual.md): bots never draft or post GBP review replies
- [Logins handling](logins-handling.md): francis@ logins for Clearset only, never touch logins_inventory.json, vault only
- [Monthly report replies](monthly-report-reply-standard.md): reply to every monthly report thread with short Done / Next bullets, never just "I'm on it" (Andrew, 2026-11-17)
- [Blog topic cannibalization check](blog-topic-cannibalization-check.md): check existing content before pitching topics
- [Blog fact-check standard](blog-fact-check-standard.md): source every fact against the exact passage, verify links and client claims, FAQ schema on everything, "published" must be live; match approved tone (Andrew, Oct-Dec 2026)
- [Client-facing blog drafts](client-facing-blog-drafts.md): draft + Google Doc hold only title/meta/slug/keywords + post; scope, image note, GBP/social, implementation notes go in internal-notes/.
- [People Also Ask research](paa-research-standard.md): always pull PAA questions into research and FAQs
- [Page-update doc format](page-update-doc-format.md): Current | Replacement side-by-side layout
- [Page additions merge into existing sections](page-additions-merge-into-existing-sections.md): no near-duplicate sections, keep Why Choose high, don't contradict the page, no em dashes or tracking numbers
- [Service page vs blog format](service-page-vs-blog-format.md): service pages are scannable conversion layouts
- [Core pages before niche pages](strategy-core-pages-before-niche.md): low-authority domains fix core pages first
- [Schema for non-medical therapy practices](schema-type-nonmedical-therapy-practices.md): LocalBusiness + ProfessionalService, not MedicalBusiness
