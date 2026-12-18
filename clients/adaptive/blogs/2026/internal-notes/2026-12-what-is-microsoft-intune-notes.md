# Internal notes: What Is Microsoft Intune, and Are You Already Paying for It?

Never upload this file to the client Google Doc.

## 1. Scope and masterlist row

**Scope:** Informational explainer (national, Canada) for business owners, not admins: what Microsoft Intune is, what it does (device list, security rules, blocking non-compliant devices, Autopilot setup, lost-laptop lock/locate/wipe, selective wipe on personal phones), which Microsoft 365 business plans include it (Business Premium = Intune Plan 1; Basic/Standard = Basic Mobility and Security only), when it's worth turning on, and how it supports cyber insurance controls. Ends with a local section (Vancouver, Burnaby, Fraser Valley), CTA and 6 FAQs.

**Masterlist row:** Adaptive, December 2026, "What Is Microsoft Intune, and Are You Already Paying for It?" Main keyword: microsoft intune. Secondary: what is microsoft intune.

**Files:**
- Draft: `clients/adaptive/blogs/2026/2026-12-what-is-microsoft-intune.md` (about 1,976 words H1 through FAQ; intro 104 words)
- Video script: `clients/adaptive/blogs/2026/2026-12-what-is-microsoft-intune-video-script.md` (about 550 spoken words, about 4 minutes)

## 2. Image note

- Use real photos only (Adaptive office, team, client-style desks or Ian's own screen recordings). No AI-generated images, no stock photos of hooded hackers.
- Any screenshot of the Intune admin centre must be from a demo or Adaptive's own tenant, with client names and device names blurred.
- Placements are in the draft (device list, remote lock screen, new laptop sign-in). A fourth option if needed: a still from Ian's video for the companion post.

## 3. GBP post

Lost a work laptop? Microsoft Intune lets you lock it, find it and wipe the company data remotely, and if your business is on Microsoft 365 Business Premium, you're already paying for it. Our new post explains what Intune does in plain language, which Microsoft 365 plans include it, and how it helps with your cyber insurance renewal. Read it, or ask us a question at 604-357-3456.

Button: Learn more, linking to the blog URL (add UTM: `?utm_source=google&utm_medium=organic&utm_campaign=gbp-post`).

## 4. Social posts

**Facebook:** If your office is on Microsoft 365 Business Premium, there's a security tool in your subscription that most businesses never switch on. Microsoft Intune can lock a lost laptop, wipe company data off a former employee's phone and help you prove your cyber insurance answers. Here's what it does in plain language: [blog URL] #Microsoft365 #Cybersecurity

**Instagram:** You might already be paying for Microsoft Intune. It's included in Microsoft 365 Business Premium, and it's the tool that makes a lost work laptop a lot less dramatic. Full explainer at the link in our bio. #MicrosoftIntune #Microsoft365 #BurnabyBusiness

**LinkedIn (Adaptive is B2B, recommended):** Most business owners have never heard of Microsoft Intune, but if you're on Microsoft 365 Business Premium, you already own it. We wrote a plain-language guide to what it does, which plans include it, and how it supports the device questions on your cyber insurance renewal. [blog URL] #Microsoft365 #CyberInsurance

## 5. Implementation notes

- **Schema:** FAQPage for the 6 FAQs, using the site's schema-aware accordion (the live cyber insurance post uses `<details>`/`<summary>` accordions; match that and confirm FAQ schema outputs on the live page). Article/BlogPosting with author Ian Sutherland (the live cyber insurance post shows a "ThinkProfits SEO" byline while its schema credits Ian; set the visible byline to Ian on this one). If the video is embedded, add VideoObject with `uploadDate`.
- **Slug:** /latest/what-is-microsoft-intune/ (matches the /latest/ pattern).
- **Title tag (59):** What Is Microsoft Intune? Are You Paying for It? | Adaptive. **Meta (154):** in the draft. Rank Math focus keyword: microsoft intune.
- **Links (all checked 2026-12-18, all 200 unless noted):**
  - Internal (7 distinct): microsoft-365-consulting-vancouver, cybersecurity-services-in-vancouver, cyber insurance requirements post, microsoft-365-business-plans-apps, should-employees-use-personal-devices-for-work, antivirus-edr, contact.
  - **Contact link:** `https://www.beadaptive.ca/contact/` currently 301-redirects to the homepage. The live posts and service pages all use this URL for "Ask us a question", so I kept it for consistency. The website audit (2026-12-18) already flags `/contact/` redirect links; once that's fixed, this updates with it.
  - External (2): Microsoft Learn, Intune in Business Premium (m365bp-devices-enrollment); Microsoft Learn, Basic Mobility and Security overview. Open in new tab with `rel="noopener noreferrer"`.
  - After publishing: add a link to this post from `microsoft-365-business-plans-apps` (Intune line) and from the cyber insurance post (EDR or device section).
- **Cannibalization check (done 2026-12-18):** crawled all 82 URLs in post-sitemap.xml for "Intune". Four mention it: `should-employees-use-personal-devices-for-work` (9 mentions, BYOD policy focus, Intune is supporting), `microsoft-365-business-plans-apps` (2, plan comparison and pricing), `m365-price-increase-jul-2026` (1), `what-does-move-to-the-cloud-even-mean` (1). None targets "microsoft intune" or "what is microsoft intune". This post links to the first two as the deeper reads. The Microsoft 365 Vancouver service page has an "Intune and device management" section; this post links up to it and doesn't compete (informational vs commercial). Secondary keyword check: no post targets "what is microsoft intune".
- **Pricing deliberately left out.** Ian's live plans post lists CAD prices (Business Premium, Intune standalone, etc.). Per the brief, no prices here; the draft links to that post for cost. Note: that post's prices are unsourced; worth re-checking at the next refresh.
- **Removed / softened during fact-check:** no claim that Intune is EDR (it isn't; Business Premium's EDR comes from Defender for Business, and Adaptive's cybersecurity page names Huntress); no claim that Basic/Standard can't wipe devices (Basic Mobility and Security can retire and factory-reset enrolled devices); "locate" limited to "supported devices"; Autopilot limited to laptops "registered to your company"; no statistics used.
- **Brand checks passed:** zero em/en dashes, no emoji, "business owners" only, no "small business"/"SMB", no Google Workspace, no competitor MSPs, no prices, no "month to month". CTA is "Ask us a question" + tel link 604-357-3456. "No locked-in term" not used (terms didn't come up).
- **Video script:** uses the airport analogy and the "feature you already pay for" angle. It refers viewers to the plans post rather than a video, because I couldn't confirm Ian has a plans video.
- **Approval:** Ian approves all drafts. Andrew reviews first. Run the blog-review-prompt in a fresh chat before sending.

## 6. [IAN TO CONFIRM]

1. **"It's often already in their Microsoft 365 subscription, paid for every month and never switched on."** This is in the intro. It's a soft claim from Ian's own plans post ("You're paying for 30 apps. Your team uses 5"), not a stat. OK to keep as your experience?
2. **Lost-laptop recovery:** "In many cases they're working again the same day" with Autopilot plus OneDrive. Is that true for your clients?
3. **Rollout:** "we roll it out in stages, starting with a few test devices." Is that how you deploy Intune?
4. **Services sentence:** "we deploy Intune, set up compliance policies, push out applications and apply Microsoft's recommended security settings." This is taken from your Microsoft 365 page. Still accurate?
5. **Airport analogy extension:** "Intune isn't the screening itself, but it can install the protection on every laptop and flag any device where it isn't running." Does that fit how you use Intune with Huntress?
6. **Cyber insurance link:** the draft says Intune can require MFA before enrolment and block sign-ins from non-compliant devices (needs Conditional Access, which comes with Entra ID P1 in Business Premium). Do you configure this as standard for Business Premium clients?
7. **Video:** do you have a Loop video (the brief references it), and should the script link a specific earlier video on Microsoft 365 plans?

## 7. Sources checked (2026-12-18)

| Claim | Source | Passage checked |
|---|---|---|
| Intune definition, cloud-based, platforms (Android, iOS/iPadOS, Linux, macOS, Windows), MDM vs MAM, wipe if lost or stolen, selective wipe of org data | https://learn.microsoft.com/en-us/intune/fundamentals/what-is-intune (updated 2026-07-01) | Opening definition; "How Intune is used: MDM, MAM, or both" |
| "Business Premium includes Microsoft Intune Plan 1"; MDM remote wipe; MAM removes org data from managed apps; Autopilot sets up PCs; compliance policies; MFA required for enrolment via Conditional Access | https://learn.microsoft.com/en-us/microsoft-365/admin/security-and-compliance/m365bp-devices-enrollment (updated 2026-10-30) | First paragraph; MDM/MAM bullets; Step 2 (Autopilot); Step 5 |
| Basic/Standard include Basic Mobility and Security, "a subset of Microsoft Intune"; it can retire and factory-reset; Intune only: macOS, MAM, Autopilot, remote lock, locate, BitLocker key recovery; Business Premium "includes Defender for Business and Intune" | https://learn.microsoft.com/en-us/microsoft-365/admin/security-and-compliance/m365b-devices-basic-mobility-security-overview (updated 2026-10-30) | Opening paragraph; "Comparison of Basic Mobility and Security and Microsoft Intune" table |
| 300-user cap across the whole Business family; Premium = Standard + Defender for Business + Defender for Office 365 P1 | https://learn.microsoft.com/en-us/microsoft-365/business-premium/microsoft-365-business-faqs (updated 2026-12-15) | "Is there a limit to how many ... licenses" |
| Intune licence needed per managed user/device; E3/E5 bundles include Intune; add-on plans exist | https://learn.microsoft.com/en-us/intune/fundamentals/licensing (updated 2026-10-12) | "Microsoft Intune plans"; "License requirements" |
| Five insurer controls; airport analogy | https://www.beadaptive.ca/latest/cyber-insurance-requirements-in-canada-5-controls-insurers-check-and-how-to-answer-the-application-questionnaire/ | Controls H3s; EDR section |
| Adaptive Intune services, Business Premium positioning, phone, "Ask us a question" | https://www.beadaptive.ca/microsoft-365-consulting-vancouver/ | Intune and device management section; CTA |
| Founded 2006, Burnaby office | clients/adaptive/CARD.md; contact schema (258, 4664 Lougheed Hwy, Burnaby, BC V5C 5T5) | |
| Not used, background only | Canadian Centre for Cyber Security ITSAP.10.035 (configure devices securely, patch, secure mobile devices) | Could be added as an external link if Andrew wants a Canadian source |
