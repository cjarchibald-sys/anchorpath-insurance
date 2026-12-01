# AnchorPath Insurance Services: website reference for Claude

Read this first in any session about this site. It describes how the site is built and the rules it operates under. It also records decisions the owner has already made; don't reopen these unless the owner asks.

## The business and the owner

- **AnchorPath Insurance Services** is an independent, California-licensed Medicare insurance agency at anchorpathinsurance.com.
- **Agents:** Chris (Christopher Archibald, CA license #4543885) and Helga (Helga Saito-Archibald, CA license #4549646).
- **Contact (call-recording lines):** Chris (408) 650-8107, Helga (408) 694-5404, Monday–Friday, 9 a.m.–5 p.m. Pacific. Stored as `site.agents[].phone`. chris@anchorpathinsurance.com and helga@anchorpathinsurance.com.
- **Response promise:** "within one business day".
- **Location:** San Jose, California. **Never publish a street address**, on the site or in any document linked from it.
- **FMO:** Spark Advisors. CMS compliance wording comes from them.
- **Audience:** Medicare beneficiaries 65 and older, many with low vision, reduced dexterity or hearing loss. Treat usability for older adults as a priority.
- **Working with the owner, Chris:** he isn't a developer. Explain things in plain language. Act as a candid, independent advisor: give a recommendation, flag risks and weak assumptions, and don't just agree. Stop at the approval points he sets.

## Architecture (summary)

```
Browser ──▶ Vercel CDN (static React app) ──▶ /api/schedule-request (serverless) ──▶ Resend ──▶ lead inbox
GitHub repo ──push──▶ Vercel builds: main = production, other branches = preview URLs
```

| Layer | Technology |
|---|---|
| UI | React 19 single-page app; React Router v6 (`BrowserRouter`); `react-helmet-async` for page titles and meta tags |
| Build | Vite 8. `vite.config.js` defines `__SITE_LIVE__` and runs the launch guard |
| Styling | One plain stylesheet, `src/styles.css`, with brand tokens on `:root`. **No Tailwind** (only the old `main`-branch Coming Soon code uses it) |
| Fonts | Self-hosted via `@fontsource`: Atkinson Hyperlegible (body, 18px base) and Source Serif 4 (headings). No Google Fonts |
| Hosting | Vercel. Team "archiesvibeprojects", project `anchorpath-insurance` (`prj_Yx2tHB3xBXHl0OWcSmvJKrd0ScBh`, team `team_zbmBAjF0OmQMcVch9EpbWDSm`) |
| Form backend | `api/schedule-request.js`, a Vercel serverless function (see "Contact form" below) |
| Email delivery | Resend, sending from the verified domain anchorpathinsurance.com |
| Analytics | `@vercel/analytics`: cookieless page views plus events (CTA, call clicks, form start/complete/error) |
| Source control | GitHub `cjarchibald-sys/anchorpath-insurance` |
| Database / CMS | **None.** Content lives in code, and leads exist only as emails |

`vercel.json` sets `trailingSlash: true`, redirects (`/about`, `/contact`, `/medicare-plans`), the single-page-app rewrite (everything except `/api/` goes to `index.html`) and security headers (HSTS, CSP, `frame-ancestors 'none'`, Permissions-Policy).

## File map

- `src/site.config.js`: **the single source of truth** for identity, contact details, license numbers, the TPMO disclaimer, privacy facts and `accessibilityReviewed`. Change these values here and nowhere else.
- `src/content/pages.js`: per-page record with a `reviewed` date (the owner's fact-check). It's internal only and never shown on the site.
- `src/content/consent.js`: consent text, `CONSENT_VERSION`, form options and warnings. Bump `CONSENT_VERSION` whenever the wording changes.
- `src/content/validateLead.js`: form validation, shared by the browser form and the server function.
- `src/content/links.js`: official external links (Medicare, SSA, HICAP, CDI and others).
- `src/components/`:
  - `SiteHeader.jsx`: menus and drop-downs.
  - `SiteFooter.jsx`: holds `LegalIdentity` (the Cal. Ins. Code §1726 block) and `TpmoDisclaimer`.
  - `ui.jsx`: `ExtLink`, `TelLink`, `CtaLink`, `PageHero`, `ReviewNote`, `CtaBand` and others.
  - `EduPage.jsx`: the shared educational page shell.
  - `Layout.jsx`: skip link, and moves focus to the page heading on each route change.
  - `Diagrams.jsx`, `Seo.jsx`, `Breadcrumbs.jsx`, `BackToTop.jsx`.
- `src/routes/`: one file per page.
  - Home, MedicareBasics, CoverageChoices, Turning65, RetiringAfter65, AlreadyOnMedicare, CaliforniaResources.
  - Faq, Resources, MeetUs, Schedule.
  - LicensingDisclosures, Privacy, Accessibility, Terms, NotFound.
  - Prelaunch: the Coming Soon page shown in production before launch.
- `public/`: photos (`images/`), logos (`logo/`), favicons, `robots.txt`, `sitemap.xml`.
- `ACCESSIBILITY_AUDIT.md`: WCAG 2.1 AA audit, its findings and the post-fix results.

## Launch gating

- **`__SITE_LIVE__`** is true locally and on Vercel previews. In production (`VERCEL_ENV=production`) it is false unless `VITE_PUBLIC_LAUNCH=true`. When it's false, the app renders only `Prelaunch`.
- **Spark's approval is the launch gate** (owner decision 2026-11-18). Code can't check it: never launch a site until the owner confirms Spark has approved that site.
- **The launch guard** (in `vite.config.js`) makes a build with `VITE_PUBLIC_LAUNCH=true` fail while any of these is unresolved:
  - `principalPlaceOfBusiness` in `site.config.js`, or either count in `site.tpmoCounts` (from the Spark TPMO Disclaimer Tool);
  - `phoneRecordsCalls` in `site.config.js` is false (every published agent number must record calls);
  - `privacy.effectiveDate` or `privacy.leadRetention`;
  - `public/robots.txt` still containing `Disallow: /`.
- **Launch steps (planned for October 5, 2026), done only on the owner's explicit go-ahead:**
  1. Merge the launch branch into `main`.
  2. The owner re-enters the real Resend key as Production `RESEND_API_KEY`, marked Sensitive. It's currently set to `DISABLED_UNTIL_LAUNCH`.
  3. Set `VITE_PUBLIC_LAUNCH=true` in Production.
  4. Open `robots.txt` to search engines.
  5. Redeploy.

## Contact form (`/schedule/` → `api/schedule-request.js`)

- The server repeats the browser's validation.
- **Spam filtering:** a hidden "website" field that only bots fill in, plus a minimum fill-time check.
- It rejects any submission whose `consentVersion` doesn't match the current consent wording.
- It emails the lead through Resend. **Environment variables:** `RESEND_API_KEY`, `LEAD_TO_EMAIL` (comma-separated) and `FROM_EMAIL`. Never write their values into code or docs.
- **Responses:** 200 delivered (or silently filtered as spam), 400 invalid, 409 consent wording changed, 503 not configured, 502 Resend failure.
- The logs record only "delivered" plus the message ID, never the person's details.

## Compliance rules (non-negotiable)

- **Minimal footprint for compliance work.** Don't refactor, restyle, rename or "improve" anything that wasn't asked for. Cite the requirement behind every compliance change (for example 42 CFR 422.2267(e)(41) or Cal. Ins. Code §1726).
- **Never invent** license numbers, phone numbers, carrier names, plan counts or legal text. Use a visible `TODO` placeholder and tell the owner.
- **TPMO disclaimer** (`TpmoDisclaimer` in `SiteFooter.jsx`, counts in `site.tpmoCounts`): Spark's PY2027 wording, **verbatim**; never paraphrase it. It appears in the footer of every page (including Schedule), on Licensing & Disclosures, in the FAQ and on Prelaunch.
- **§1726 identity block** (`LegalIdentity`): name, license numbers, state of domicile and principal place of business, all in **one font size**.
- **Never alter** compliance copy without the owner's sign-off: the TPMO disclaimer, license language, the "California-licensed independent insurance agent" wording, consent text, or carrier-provided notices. If a fix would touch them, flag it instead.
- **Deploy to Vercel previews only. Never merge to `main` or touch production without the owner's explicit approval.**
- **Never add accessibility overlay widgets** such as accessiBe or UserWay.

## Decisions already made (don't reopen unless asked)

| Date | Decision |
|---|---|
| 2026-09-30 | Disclose city and state only (San Jose, California); never a street address. |
| 2026-09-30 | No do-it-yourself tools (Plan Finder, HICAP nudges) and no "compare every option yourself" box. |
| 2026-10-01 | **Privacy:** effective date October 1, 2026. Lead retention: "10 years after our last contact with you". Section title: "How Long Do We Keep Your Information?". The page is titled "Privacy Policy". |
| 2026-10-01 | **Medicare.gov is plain text, not a link** (CMS doesn't require a link). The footer has no "Official Medicare help" column. The only Medicare.gov links kept are the authorization-form link in the FAQ and the California Medicare Resources page. |
| 2026-10-01 | **No visible "Last reviewed" dates** on pages, and no "Last accessibility review" line. The dates are still recorded internally in `pages.js` and `site.accessibilityReviewed` and still gate the launch. |
| 2026-10-03 | **TPMO disclaimer, confirmed by the owner:** "We do not offer every plan available in your area. Any information we provide is limited to those plans we do offer in your area. Please contact Medicare.gov or 1–800–MEDICARE to get information on all of your options." Claude flagged that this matches the pre-2024 CMS wording; the owner is getting written confirmation from Spark Advisors for CY2027. |
| 2026-10-05 | **Call recording:** (408) 365-4412 and Helga's (408) 596-3508 are direct lines that don't record calls. CMS requires recording MA/Part D marketing, sales and enrollment calls (42 CFR 422.2274(g)), and California requires all-party notice (Penal Code §632). Don't publish any non-recording number. |
| 2026-10-07 | **Recorded phone lines published:** Chris (408) 650-8107 and Helga (408) 694-5404, confirmed by the owner as CMS-compliant recording lines. Both appear wherever the site offers a phone number (`AgentPhones` in `ui.jsx`); the old single `site.phone` is gone. `phoneRecordsCalls: true`. |
| 2026-12-01 | **Carrier submission (Spark, Ashley Smith):** the carriers need an editable Word document with the URL and SMID at the top, a user-flow description, screenshots, and all site text typed out including the form; plus time period (year round), start/end dates, distribution area and method. Owner answers: year round; start on carrier approval, end December 31, 2027; California, all 58 counties; public website, business cards/email signatures, and links sent by email or text on request. **SMID is now `MULTIPLAN_AnchorPathWebsite_M`** (`site.smid`), replacing MULTI-PLLZpvtSwpY; only one SMID appears. Ashley's 2026-12-01 email first named it "Senior Life Matters" by mistake; the owner confirms the submission is filed under AnchorPath, not Senior Life Matters. Still on hold until the carrier outcome. |
| 2026-11-24 | **Hold for carrier review (Spark, Ashley Smith):** Spark's review is complete, but Spark has sent the site to carriers. Each carrier either classifies it as a communication piece (no carrier review or CMS filing needed) or reviews it as marketing, in which case it then goes to the agency's other carriers too. **Do not publish `launch-full-site` until Spark confirms the carrier outcome**, even with the owner's go-ahead. Any carrier-requested change means editing the content and getting a new Spark review. |
| 2026-11-24 | **Full marketing site approved by Spark:** Spark (Ashley Smith) approved the full site (`a11y-audit` at 3ec28b0, SMID MULTI-PLLZpvtSwpY) after the 2026-11-20 revisions: Annual Enrollment Period labels; SMID in the footer (§3); Federal Contracting Statement in the footer (§4.4); Spark's model permission-to-contact wording verbatim plus "This consent lasts for 12 months from the date you submit this form." and both agents listed above the checkbox (§4.14/4.15), `CONSENT_VERSION` 2026-11-20-1. Launch branch `launch-full-site` = approved content (SMID later changed to MULTIPLAN_AnchorPathWebsite_M, 2026-12-01) + open `robots.txt`; it contains `main` (merged with the "ours" strategy) so `main` can fast-forward to it. Launch only on the owner's go-ahead and after the owner re-enters the Production `RESEND_API_KEY`. Any content change after approval needs a new Spark review. |
| 2026-11-18 | **Information site approved and launched:** Spark (Ashley Smith) approved the information site on 2026-11-18. With the owner's go-ahead it replaced the Coming Soon page: `main` fast-forwarded to `info-site`, `robots.txt` opened with the sitemap, `VITE_PUBLIC_LAUNCH=true` set in Production. The full marketing site (`a11y-audit`) is still under Spark review and must not replace it until Spark approves that site. |
| 2026-11-18 | **Launch gating:** Spark's review and approval is the gating factor to go live. Page fact-check dates (`pages.js`) and the manual accessibility review date (`site.accessibilityReviewed`) are optional records and no longer block a launch build. Claude noted the owner attested to reviewing the materials in the Spark form. |
| 2026-11-18 | **TPMO counts from the Spark TPMO Disclaimer Tool:** 11 organizations, 304 products (corrected the same day from 10 and 300 after the owner found a missed carrier). Exact tool wording, used verbatim on both sites: "We do not offer every plan available in your area. Currently we represent 11 organizations which offer 304 products in your area. Please contact Medicare.gov or 1-800-MEDICARE to get information on all of your options." (The reviewer's note used a comma, "Medicare.gov, 1-800-MEDICARE"; the tool's "or" is used and the difference was flagged to Spark.) Update `site.tpmoCounts` whenever contracts change. |
| 2026-11-18 | **Spark review feedback (both sites):** (1) every agent phone number is followed by its own full sentence "Dialing this number will connect you with a licensed insurance agent." (Spark confirmed: never a combined "Dialing either number…" version, even where both numbers appear together), in addition to the existing "licensed insurance agent" labels; (2) TTY 711 (`site.tty`) and the days and hours appear with every number. `AgentPhones` and `AgentPhone` in `ui.jsx` render number, TTY, hours and notice together. (3) TPMO disclaimer replaced with Spark's PY2027 wording: "We do not offer every plan available in your area. Currently we represent [N] organizations which offer [N] products in your area. Please contact Medicare.gov, 1-800-MEDICARE to get information on all of your options." Counts live in `site.tpmoCounts` and must come from the **Spark TPMO Disclaimer Tool**; they are null (visible placeholder, launch blocked) until the owner supplies them. This supersedes the 2026-10-03 owner-confirmed wording. Also fixed audit F5 (logo link name, WCAG 2.5.3). |
| 2026-10-07 | **Spark guide fixes (Spark Advisors Marketing Material Requirements Guide, June 2026):** "licensed insurance agent" label beside every agent phone number (§4.21); SEP disclaimer in the footer (§4.8); benefits-across-plans (§4.6) and verbatim out-of-network (§4.23) disclaimers on Medicare Basics and Your Coverage Choices; Medicare Advantage Open Enrollment Period (Jan 1–Mar 31) references removed from Medicare Basics and Already on Medicare (§6.2). Disclaimer text lives in `src/content/disclaimers.js`. Still open: TPMO wording with counts (§4.1), Federal Contracting Statement (§4.4), product scope in the consent (§4.15), required form fields (§4.15), SMID (§3), and Spark/carrier/CMS approval before launch (§2). Full review: https://claude.ai/code/artifact/0c889651-b17b-463c-8d3b-2a45ea7ccab8 |
| 2026-10-05 | **Schedule page sidebar:** removed the second copy of the TPMO disclaimer and the sentence "Both are independent, California-licensed insurance agents, not Medicare." The disclaimer still appears in the footer on the Schedule page. |
| 2026-10-03 | **Accessibility:** fixed audit items F1 (gold focus outline on dark backgrounds), F2 (Escape returns focus to the menu button), F3 (Email/Phone grouped with "at least one is required") and F13 (accessibility reports go to email or phone, never the Schedule form). Items F4–F12 are deferred. CMS doesn't require WCAG; the motivation is California's Unruh Act, the ADA, possible Section 504/1557 obligations via carrier contracts, and the audience. |

## Information site (branch `info-site`, 2026-10-27)

While the full marketing site (`a11y-audit`) waits for Spark/carrier/CMS approval, a smaller **communication (non-marketing) site** is built on branch `info-site` to replace the Coming Soon page.

- **Pages:** Home, Meet Chris & Helga, Contact (`/contact/`), Licensing & Disclosures, Privacy, Accessibility, Terms. Everything else returns the 404 page.
- **No plan, benefit, cost, drug, enrollment-period or "coverage review" content**, so Spark's guide §1 doesn't classify it as marketing. No contact form: phone (labeled "licensed insurance agent", §4.21) and email only. The serverless form endpoint, consent and validation code are removed on this branch.
- **Kept:** footer §1726 identity block, non-affiliation statement, TPMO disclaimer (CMS requires it on TPMO websites), educational-limits notice. The SEP disclaimer was removed because the site doesn't advertise.
- **Privacy Policy** rewritten for no form (calls and email only); the owner-approved retention section is unchanged apart from "messages you send us" replacing "form submissions".
- **Don't add** educational Medicare pages, a form or plan wording here without the owner's approval and a new Spark review; that would make it marketing.
- **Submitted to Spark** as Communication Material(s). `a11y-audit` stays frozen while Spark reviews the full site.

## Branches (as of 2026-10-03)

- `main`: production. Since 2026-11-18 it is the Spark-approved **information site** (same as `info-site`).
- `launch-full-site`: the Spark-approved full marketing site (2026-11-24), ready to replace the information site on `main` at the owner's go-ahead.
- `claude/blissful-dirac-8vhwa0`: the main site build.
- `compliance-cy2027`: the site plus the CY2027 compliance work. **This is the launch candidate.**
- `a11y-audit`: built from `compliance-cy2027`; adds the audit report, the four accessibility fixes and this file. Bring it into `compliance-cy2027` before launch.
- **Preview address pattern:** `https://anchorpath-insurance-git-<branch>-archiesvibeprojects.vercel.app`. Long branch names are shortened.

## Commands and checks

- `npm run dev`: local development server.
- `npm run build`: production build into `dist/`.
- `npm run preview`: serve the build locally.
- `npm run lint`: ESLint. Must pass before every commit.
- **Before pushing a page or layout change:** run axe-core through Playwright (tags `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`) on every route at 320, 768 and 1280px. Check for no sideways scrolling and exactly one `h1` per page. Install these test tools outside the repo unless the owner approves adding dev dependencies.
- **Routes:**
  - Content pages: `/`, `/medicare-basics/`, `/medicare-coverage-choices/`, `/turning-65/`, `/retiring-after-65/`, `/already-on-medicare/`, `/california-medicare-resources/`, `/faq/`, `/resources/`, `/meet-chris-and-helga/`, `/schedule/`.
  - Legal and other pages: `/licensing-disclosures/`, `/privacy/`, `/accessibility/`, `/terms/`, plus the 404 page.

## Still open before launch

- Spark review, carrier review and CMS filing of the website before launch (Spark guide §2), plus the open Spark-guide items listed in the 2026-10-07 decision.
- The owner's go-ahead, then the launch steps above.
