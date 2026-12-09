# Memory note from The Man, 2026-12-02

Francis approved three token-saving rules for all Think Profits bots:
1. **QA is capped at two rounds.** In round 1, QA sends one batched list of every issue. In round 2, QA re-checks only the changed lines. Anything still open goes to The Man for a direct or targeted fix, or to Francis or the client. Nothing ships with a known error.
2. **Each client has a state file.** It lives at /workspace/clients/<client>/STATE.md on the Grok Bot box and is 2–3 KB: facts, rules, approved asset paths, open decisions and source paths. Bots read it before opening the full drafts.
3. **Handoffs stay short and routines stay quiet.** A handoff gives only the task, path, criteria and deadline. The Questions Board reminder goes out only when something changes, plus a Monday recap. Task Tracker sweeps at 5 PM and 5 AM Manila only and archives finished items.
