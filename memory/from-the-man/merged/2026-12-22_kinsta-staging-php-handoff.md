# Kinsta Staging PHP Update — Handoff & Runbook (22 Dec 2026)

**Prepared by:** The Man (for Claude Code)
**Date:** 22 Dec 2026 (Asia/Manila, UTC+8)
**Scope:** Think Profits client sites on MyKinsta (including `mujo.com`, confirmed by Francis on 22 Dec 2026 as a Think Profits client; exclude "Mujo Education").

---

## Governance & Approval Notice
- **Andrew Silbernagel** replied on Slack: *"Yes, please go ahead, and the easiest way is to just push the Live sites to Staging once the updates are done so Staging stays up to date too. Also, I noticed mujo.com wasn't on the list. Can you double-check Mujo's Live and Staging PHP versions as well?"*
- **Important (Master Operating Rules — Rule 5):** Pushing Live → Staging overwrites Staging files and databases (irreversible for any unfinished work on Staging). Under Shawn Moore's Master Operating Rules, AI agents **cannot** execute client hosting/environment changes or irreversible Staging overwrites without **Shawn's own verifiable approval** (another team member's approval does not override Rule 5).
- This document is a **factual inventory and SOP runbook only**—no credentials are included, and it does not authorize bypassing Rule 5. Execution should either be done manually by a human (e.g., Francis) or wait for Shawn's verifiable approval.

---

## Verified Kinsta PHP Inventory (Read-Only Audit: 19 & 22 Dec 2026)

### 7 Sites Needing Staging Update
| Client Site | Domain | Live PHP | Live Auto-Updates | Live WP | Staging PHP | Action Needed |
| --- | --- | --- | --- | --- | --- | --- |
| Clearset | `clearsetvactruck.ca` | 8.5.14 | On | 7.2 | 8.2 | Backup Staging → Push Live to Staging → Verify PHP & Auto-Updates |
| Vision Plumbing | `visionplumbingandheating.com` | 8.5.14 | On | 7.2 | 8.2 | Backup Staging → Push Live to Staging → Verify PHP & Auto-Updates |
| Wiseworth | `wiseworth.com` | 8.5.14 | On | 7.2 | 8.2 | Backup Staging → Push Live to Staging → Verify PHP & Auto-Updates |
| John Sadler | `www.johnsadler.ca` | 8.5.14 | On | 7.2 | 8.2 | Backup Staging → Push Live to Staging → Verify PHP & Auto-Updates |
| Aloha Life Massage | `alohalifemassage.com` | 8.5.14 | On | 7.2 | 8.2 | Backup Staging → Push Live to Staging → Verify PHP & Auto-Updates |
| Jamie Davis | `www.jamiedavistowing.com` | 8.5.14 | On | 7.2 | 8.2 | Backup Staging → Push Live to Staging → Verify PHP & Auto-Updates |
| AANMC | `aanmc.org` | 8.5.14 | On | 7.2 | 8.3 (WP 6.9.12) | Backup Staging → Push Live to Staging → Verify PHP & Auto-Updates |

### 2 Sites Already Up to Date (No Action Needed)
| Client Site | Domain | Live PHP | Staging PHP | Notes |
| --- | --- | --- | --- | --- |
| Canada Intercambio | `canadaintercambio.com` | 8.4.29 (Auto-Updates On, WP 7.2) | 8.4 | Already on 8.4 |
| Mujo Learning Systems | `www.mujo.com` | 8.4.29 (Auto-Updates On, WP 7.2) | Mujo Staging (premium): 8.4.29 (Auto-Updates On, WP 6.9.12)<br>Free Staging: 8.4.29 (Auto-Updates On, WP 6.9.12) | Checked 22 Dec 2026; ignore "Mujo Education" per Francis |

---

## Step-by-Step MyKinsta Runbook (Per Site)

Repeat for each of the **7 sites** above:

1. **Sign in to MyKinsta** (`https://my.kinsta.com`) using authorized Think Profits access (never store credentials in markdown or memory files).
2. **Open the site and select the `Staging` environment.**
3. **Create a manual backup of Staging first:**
   - Go to **Backups → Manual → Back up now**.
   - Add a clear note (e.g., `Pre-Live-to-Staging push 2026-12-22`).
   - Wait for the backup to complete before overwriting Staging.
4. **Push Live to Staging:**
   - Switch to the **Live** environment (or use the environment switcher's **Push environment** action).
   - Select **Push environment → Push Live to Staging** (verify direction is **Live → Staging**, never Staging → Live).
   - Include **Files** and **Database**, and leave **Run Search and Replace** enabled so Live URLs rewrite cleanly to the Staging URL.
   - Wait for the push job to finish.
5. **Verify PHP version and Automatic PHP Updates on Staging:**
   - Switch back to **Staging → Tools → PHP**.
   - Confirm Staging is on the target patched PHP version matching Live (8.5.x). Note: pushing Live → Staging refreshes WordPress files/database, but MyKinsta may preserve the Staging environment's own PHP engine setting—if Staging is still on 8.2/8.3, click **Modify** to switch it to PHP 8.5 and enable **Automatic PHP updates**.
6. **Smoke-test the Staging site:**
   - Open the Staging URL in a browser and verify the homepage and one inner page load with HTTP 200 and no PHP fatal errors.
   - Check MyKinsta **Logs → error.log** if anything looks off.
7. **Log completion:**
   - Record before/after Staging PHP version, WP version, backup timestamp, and smoke-test result so Francis can reply to Andrew on Slack (`D06UCBZL42W`) with the completed list plus the `mujo.com` confirmation.
