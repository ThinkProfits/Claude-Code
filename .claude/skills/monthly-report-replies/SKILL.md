---
name: monthly-report-replies
description: Use when replying to ThinkProfits clients' monthly report reviews in Slack: the automated synopsis and action-item threads Andrew's report processor posts in each client channel (#clearset, #johnsadler, #firestorm_spiedr and others) a few days after the Semrush reports go out around the 7th. Triggers include "reply to the monthly reports", "do the December report replies", "summarize the reports in Slack", "go through the report threads", or one client's report thread.
---

# Monthly report replies

Every client's monthly report review in Slack gets a short reply from Francis: what the report showed, what has been done about it, what's next and who owns it. Andrew, Shawn and Andrew's Claude bots read these replies to track follow-ups, so a reply has to make sense to someone who hasn't opened the report.

Standing rule: `memory/monthly-report-reply-standard.md` (Andrew, Weekly Team Check-in 2026-11-17). Full history and the November 2026 run: `automations/HANDOFF-monthly-report-replies-2026-11-19.md`.

## The reply

Each reply has these parts, in this order (Done only when there is confirmed work):

```
<Month> report (<previous month> data), quick summary:
• What stood out: <1-3 real numbers from this month's review, with MoM or YoY change>
• <optional: one line correcting the review, if a figure or claim in it is wrong>
Done:
• <SEO work already shipped because of this or the last report: page name or link + date>
Next:
• <planned SEO action> (<owner>, <date or month, e.g. "by Dec 12" or "Dec-Jan">)
• <work that runs past next month's report, on its own line: "3 new city pages, a 2-3 month project" (Francis, Dec-Feb)>
```

What goes in each part:

- **What stood out:** numbers copied from this month's review thread or the PDF it links. If the review gets something wrong (a campaign that doesn't exist, a page that isn't really down), the correction line says so, and the wrong figure is not repeated as fact.
- **Done:** only work you can point to: a repo file, a dated CARD.md "Last activity" entry, a live page you checked, a Slack message. When two sources disagree (CARD says done, CLIENT says "confirm done"), the item goes in Questions, not Done. When none of the work can be confirmed, the reply has no Done section.
- **Next:** every line names an action, an owner and a date or month (not "this week", which goes stale if the draft waits). Owner is Francis unless the work belongs to Andrew or Shawn. Work that needs the client's approval first stays out of Next until they approve; put it in Questions.
- **Scope:** organic SEO, content, GBP, local and technical. Paid work (Google Ads, PPC, LSA, Display) belongs to Andrew's side and is left out of the reply, even when the review has a PPC section.
- **Client blockers** (access, approvals, missing photos) go in the client's CARD.md. The reply describes ThinkProfits work only.
- **Voice:** Canadian English, plain words the client can follow (they may be in the channel), each client's wording rules from its CLIENT.md. Actions only, no promised rankings or results.

The draft that Francis sees is the final text. It has no `[confirm: ...]` placeholders and no notes to Francis inside it. Anything unconfirmed goes in a separate "Questions" list under the draft, not in the reply.

## Steps

1. **Start this month's log** at `automations/monthly-report-replies-<YYYY-MM>.md`, with a table: client, channel, thread ts, status. Copy the client list from the last month's log or the handoff table.
2. **Find the threads** with the Slack connector: search each client channel for the report review posted since about the 7th. Search, don't guess channel names. Spiedr's channel is `#firestorm_spiedr`, Vision's is `#vision-plumbing`. The review ("Automated Report Review" from Andrew) is a reply inside a Slackbot report-file post from a day or so earlier, so `slack_read_channel` won't list it: find it with `slack_search_public_and_private` (include bots, date filter). The reply goes in that Slackbot post's thread: record the parent ts as the thread ts.
3. **Note any client with no review** this month (in November: Adaptive, Estate Options, Geraldine Hampton, ThinkProfits, On Guard). List them in the log and in your summary to Francis. Andrew's checker should catch missed reports, but say so anyway.
4. **For each client, read before you write:**
   - the whole review thread, including any replies already there
   - `clients/<client>/CARD.md` (status, open items) and `CLIENT.md` (rules, the "Monthly report trend" section)
   - last month's reply: `clients/<client>/slack-reply-draft-<YYYY-MM>-report.md`, or the log. "Next" items from last month are either Done now or still Next.
   - work since the last report: repo commits and files for that client, Slack threads
5. **Draft** in the format above. Save it as `clients/<client>/slack-reply-draft-<YYYY-MM>-report.md` (thread ts at the top, then the reply text, then any Questions).
6. **Show Francis each draft in chat** (client, channel, thread ts, the reply text, then Questions) **and wait for his OK before posting.** A Slack post is a message sent on his behalf, so approval covers one message only. He may edit, skip or hold a client (in November he skipped Aloha Life Massage). Post exactly the approved text as a thread reply (`thread_ts` = the review's ts).
7. **After posting**, for that client:
   - add the month's key numbers to the "Monthly report trend" section of `CLIENT.md`, one line: `- <Mon YYYY> (<Month> report): <numbers>. Reply posted <date>.`
   - update `CARD.md` if Next changed what's open
   - mark the row in this month's log as Posted with the link, or as Skipped/Held with the reason
8. **Finish with a summary to Francis:** posted, skipped, held, missing reviews, and any long fixes that now need follow-up.

## Common mistakes (from the November 2026 run)

| What went wrong | What the reply does instead |
|---|---|
| A first post included Ads lines and had to be deleted | Paid lines are left out of the draft before Francis sees it |
| Drafts carried `[confirm: ...]` lines into review | Unconfirmed items go in a Questions list under the draft; the reply text stays clean |
| Done listed work whose status nobody could confirm (MVP, AANMC, Jamie Davis) | Done holds confirmed work only; no Done section when nothing is confirmed |
| A reply went into an older thread instead of this month's review | Check the thread ts against this month's review before posting |
| "I'm on it" replies with no detail (the reason this exists) | Every Next line names the action, owner and timing |

## Later

Once the replies have run smoothly for a few months, this could become a scheduled task around the 9th that drafts every reply and hands them to Francis for approval. Agree that with Andrew first, since it builds on his report automation.
