---
name: kinsta-staging-php-runbook
description: Pending update of 7 client Kinsta Staging environments to the Live PHP version (Andrew approved 2026-12-22, not done). Inventory, and the warning that a Live to Staging push overwrites Staging.
metadata:
  type: project
---

As of 2026-12-22 (Grok's report, not checked by Claude). Full step-by-step runbook: `from-the-man/merged/2026-12-22_kinsta-staging-php-handoff.md`.

- **Live sites:** all patched, no action. PHP 8.5.14 on Clearset, Vision Plumbing, Wiseworth, John Sadler, Aloha Life Massage, Jamie Davis, AANMC; 8.4.29 on Canada Intercambio and Mujo.
- **Staging behind (7):** Clearset, Vision Plumbing, Wiseworth, John Sadler, Aloha, Jamie Davis on 8.2; AANMC on 8.3. PHP 8.2 reaches end of life 12-31.
- **Andrew's instruction:** push Live to Staging. Nothing has been pushed.
- **Warning:** a Live to Staging push overwrites Staging files and database. Take a manual Staging backup first. Changing the version under Tools → PHP alone does not wipe Staging content.
- **Approval:** Grok bots need Shawn's own approval (their Rule 5). Claude should not run it without Francis's explicit go in chat for each environment.
