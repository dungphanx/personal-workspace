**English** · [Tiếng Việt](progress.vi.md)

# Progress overview

Snapshot **2026-12-10**. Details on each product page.

## At a glance

| Product | Stage | Recently done | Open |
| --- | --- | --- | --- |
| [PrintLab](../products/printlab/README.md) | Built; public since 2026-11-26; content-first since 2026-11-28 | Server parts moved to the latest Go release; building blocks and a picture judge for the design service merged, the judge stays off until a trial picks a model (2026-12-09); forgot password on the website and in the mobile app, sign-in limits that count each visitor, a one-minute video on how to use the figure cutter (2026-12-07 to 2026-12-08); a figure cutter with wrist and ankle cuts, Anycubic printers in its list, "All models" in the menu (2026-12-06 to 2026-12-07); brand search and answers for AI assistants, catalogue grown to 710 trending models (2026-12-05); before that print summaries, one brand, email confirmation, editable collections, build logs, content figures and a monthly digest (2026-11-30 to 2026-12-02) | Owner's end-to-end print test of the figure cutter (US-90); design service that creates models on its own (US-89, trial run done, building blocks merged); monthly search figure from early January (US-76); MyMiniFactory models (US-4) |
| [Evergrove](../products/evergrove/README.md) | Working prototype + platform skeleton | Platform: first seven ADRs. Prototype: 3D visits, password reset, directions, real-time with fallback | Choose which codebase carries the product forward; prototype source-control remote |
| [Kim Quoc](../products/kim-quoc/README.md) | Live | Where customers come from and how they get in touch (US-105) live, main branch protected, first restore test of a backup copy passed (2026-12-10); outside monitor emails the owner when the site is down; before that health check and recovery guide, security headers, DB backups, service pages with FAQ | Owner tests the phone alert on real phones (US-57, live with returning customers US-58 since 2026-12-08); owner reviews the customer-sources page on real figures (US-105); Search Console |
| [Hoang Bao Kim](../products/hoang-bao-kim/README.md) | Live | Tab bar fixed, refreshed promo clip, automated worker tests, security headers, quote-form rate limit; deposits and balances of confirmed weddings, profit per wedding, a by-month contacts view and the worker split into modules merged (2026-12-08), not yet live; weekly database backup with a restore test, first automatic run on 2026-12-13 | Put US-60, US-61, US-47 and TASK-62 live when automatic deploys resume on 2026-12-12, then check them on real data; review the QR code on business cards (TASK-18); Search Console setup (owner) |
| [Model Crawler](../products/model-crawler/README.md) | Internal tool | Private shared remote, CI checks, export to the PrintLab catalogue, weekly scheduled refresh that follows trending models (2026-12-05), a daily alert when that refresh fails or shrinks (2026-12-08) | Access for MakerWorld files and MyMiniFactory (after PrintLab's public environment) |
| [Hollies](../products/hollies/README.md) | MVP built; web app published | The typefaces from the design, a full Settings screen with an About section, browser tests fixed (2026-12-10); own time and habit categories, categories on Today (2026-11-27 to 2026-11-28); before that health habits, recovery mode, phone notifications, backup and restore | Try the native apps on real phones, then store builds; make the user guide public; habit targets (owner) |

## Timeline

| Date | Event |
| --- | --- |
| 2026-11-13 | PrintLab split into components with a delivery workflow; Evergrove prototype designed and built; PrintLab public-environment spec written |
| 2026-11-14 | Hoang Bao Kim: SEO, labor tracking, business cards deployed; own domain live; share image and FAQ. Kim Quoc: domain, one-time-code login, rename, SEO. This hub created |
| 2026-11-15 | Hoang Bao Kim: faster mobile pages, IndexNow, contact tracking, self-hosted fonts. Kim Quoc: advanced SEO and production site-address fix. PrintLab: website v0.1.0 (UX/UI polish). Evergrove prototype hardened. Hollies started: scaffold to evening check-in |
| 2026-11-16 | Hollies: morning, weekly review, nudges, user guide, web app, rename to Hollies, UX fixes, counters and PIN lock. Hollies added to this hub |
| 2026-11-17 | Hollies: counters fixed on the web; tests run in a real browser in CI. Kim Quoc: coverage and promo clip merged. Hoang Bao Kim: refreshed promo clip |
| 2026-11-18 | Evergrove platform: first seven ADRs. Hoang Bao Kim: tab bar fixed, worker tests, security headers. Model Crawler under local version control |
| 2026-11-19 | Hoang Bao Kim: quote-form rate limit |
| 2026-11-20 | Kim Quoc: security headers, backups, booking-form limit, service pages with FAQ, service pre-selected in the form. New PrintLab stories researched (US-29 to US-36) |
| 2026-11-21 | PrintLab: getting-started guide, 3MF export (website v0.2.0). Evergrove prototype: 3D visits, bowing gestures, other visitors |
| 2026-11-22 | PrintLab: print profiles, richer parameters, print history and cost, in-product guide, remixes, filament spools (website v0.3.0, API v0.1.0) |
| 2026-11-24 | Hollies: reliability fixes, real app identifier, counters in the score, recovery mode, weight log, what is improving, phone notifications. Model Crawler on a private shared remote. New work items for every product (US-41 to US-52) |
| 2026-11-25 | PrintLab: catalogue seeded from Model Crawler exports (website v0.3.1, API v0.2.0). Model Crawler: CI checks and a weekly scheduled refresh. Kim Quoc: health check and recovery guide for the site-down alert |
| 2026-11-26 | Hollies: back up to a file and restore on any device. Kim Quoc: outside monitor live with email alerts. Evergrove: codebase comparison and recommendation posted on TASK-5. New work items for Kim Quoc, Hoang Bao Kim and Model Crawler (US-57 to MONITOR-63) |
| 2026-11-27 | PrintLab: moderation of reported posts, model pages in search and shared previews, phone notifications when a print finishes or fails. New PrintLab content items (US-75 to US-83). Hollies: categories as data |
| 2026-11-28 | PrintLab turns content-first: help when a print fails, favicon, step-by-step guides then shorter picture-first guides, one address per language, Christmas collection. Hollies: own categories, categories on Today, automatic checks green again |
| 2026-11-29 | PrintLab: crawlable library and richer link previews, faster model pictures, one guide per filament (PLA, PETG, TPU, ABS/ASA); site verified in a search console with the sitemap submitted |
| 2026-11-30 | PrintLab: "Before you print" summary on model pages, one logo and share image, list-page data for search, email confirmation before posting or commenting. Design service starts a 48-hour trial run |
| 2026-12-01 | PrintLab: collections the owner edits without a code change, community build logs, a privacy page and which content brings visitors, a monthly digest; the public-environment items close (US-66, TASK-42, TASK-3) |
| 2026-12-02 | PrintLab: digest sign-up live; account emails are sent reliably, with a clear message and an alert when one fails |
| 2026-12-05 | PrintLab: catalogue grows from 108 to 710 trending models; still covers for animated pictures; an About page and answers for AI assistants so people find PrintLab by name. Model Crawler: the weekly refresh follows trending models (US-91) |
| 2026-12-06 | PrintLab: figure cutter, which cuts a figure into printable parts that glue back together |
| 2026-12-07 | PrintLab: wrist and ankle cuts (US-92), Anycubic printers in the cutter (US-93), "All models" in the menu; forgot password on the website and in the mobile app; sign-in limits count each visitor separately (website v0.30.0, first mobile app release) |
| 2026-12-08 | PrintLab: a one-minute video on how to use the figure cutter, Vietnamese with a voice-over and English with captions, on the cutter guide (US-96, website v0.31.0). Model Crawler: a daily check alerts the owner when the weekly refresh fails or shrinks (MONITOR-63). Hoang Bao Kim: deposits and balances of confirmed weddings on one calendar (US-60) and the worker split into modules (TASK-62), both merged, going live on 2026-12-12 when automatic deploys resume; plan for profit per wedding (US-61). Kim Quoc: phone alert for new bookings (US-57) and returning customers with warranties that end soon (US-58), both live the same evening; where customers come from (US-105) in review. Hoang Bao Kim, evening: profit per wedding (US-61) and the by-month contacts view (US-47) merged, also going live on 2026-12-12; QR code on business cards built (TASK-18). These three syncs |
| 2026-12-09 | PrintLab: server parts on the latest Go release; building blocks and a picture judge for the design service merged, the judge stays off until a trial picks a model (US-89). Hoang Bao Kim: weekly database backup with a restore test merged (TASK-59) |
| 2026-12-10 | Kim Quoc: where customers come from (US-105) live; main branch protected (TASK-12); first restore test of a backup copy passed (MONITOR-45). Hoang Bao Kim: weekly backup scheduled, first automatic run on 2026-12-13. Hollies: the typefaces from the design (US-108), a full Settings screen with groups and an About section (US-109), browser tests fixed (BUG-110). This sync |

## Decisions waiting for the owner

1. Evergrove: which codebase carries the product forward (comparison and recommendation on TASK-5: the Node prototype).
2. PrintLab: run the end-to-end print test of the figure cutter (US-90); try "forgot password" once with your own account; register the site with more search engines and open PrintLab profiles that link back (brand search); later, timing of the cloud environment once there are users (US-2).
3. Hoang Bao Kim: QR code on business cards.
4. Hollies: habit targets and study details.
