---
name: project-ops-setup
description: Shawn's ThinkProfits Project Ops setup (2026-12-02) - one Projects & Tasks Google Sheet as source of truth, Projects Manager Desk bot, one Grok Bot room per client, "humans decide, bots execute".
metadata:
  node_type: memory
  type: reference
  modified: 2026-12-09
---

On 2026-12-02 (13:05 PHT) Shawn emailed Francis and Andrew "New ThinkProfits Project Ops Setup - Working With Projects Manager Desk & Client Bots", with an onboarding guide PDF. Reported by The Man (`from-the-man/merged/2026-12-03_memory_project-ops-setup.md`); Claude has not read the email itself.

- **Source of truth:** the Projects & Tasks Google Sheet, https://docs.google.com/spreadsheets/d/1dVxaRplEFXopCKravXjsDgop5-JZYWfnujZJCovoaDI/edit
- **Projects Manager Desk** is the coordinator bot. It keeps the board current and opens and staffs one Grok Bot room per client.
- **Client rooms** hold at most 6 bots: PM Desk, SEO/AEO Auditor, SEO & AEO Desk, PPC Desk, Client Web Support Desk, AI Search Visibility Desk.
- **Cross-client bots** work from their own chats: Client Reporting & Analytics Desk, Marketing Analyst Desk, Account Manager, Account Health, Renewal, Paid Media Creative, Performance Marketer, Sales Contract Bot. Vertical marketing bots never go in client rooms.
- **Pilot:** Vision Plumbing, then John Sadler and MySaskFarm.
- **Rules:** "Humans decide, bots execute." No ad spend changes, live deploys, DNS edits or client emails without a human yes. Existing trackers: "Read them, don't overwrite them."

**How to apply:** when asked where ThinkProfits work is tracked or who owns a task, check the Projects & Tasks Sheet, not only Grok's Task Tracker or `E:\GrokBot\tasks\BACKLOG.md`. Never overwrite existing trackers (this repo included). Related: [Grok Bot team](grok-bot-team.md).
