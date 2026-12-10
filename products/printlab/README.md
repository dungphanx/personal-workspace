**English** · [Tiếng Việt](README.vi.md)

# PrintLab

A platform for 3D-printer users: a parametric model library, 3D preview and customisation, STL download, G-code generation, printing over USB or the network, accounts, sharing, comments, stars and a catalogue of popular models. Snapshot 2026-12-10.

## Architecture

```
web / mobile app ─► website (Next.js) ─┬─ /backend ─► API (Go, GraphQL + REST) ─┐
                                        └─ /auth    ─► identity service (Go) ────┴─► MongoDB
```

| Component | Role | Stack |
| --- | --- | --- |
| API | GraphQL for app features, REST for STL/G-code files, model crawler | Go |
| Identity service | Reusable sign-in: email/password, Google, Ethereum wallet; short-lived JWTs with rotating refresh tokens, public JWKS | Go |
| Website | Library, 3D studio, model page, printer, share, favourites; Vietnamese + English, light/dark | Next.js, React, three.js |
| Mobile app | Library, favourites, network printers, account | Flutter |
| Deploy | Docker Compose, Kubernetes manifests, Terraform | |

The identity service is product-neutral and is reused by [Evergrove](../evergrove/README.md).

## Features and status

| Feature | Status |
| --- | --- |
| Parametric templates sliced to G-code on the server (spiral vase, ribbed planter, wave lampshade); five more generated in the browser | Done |
| Save designs; upload/download STL and G-code | Done |
| Network printers (OctoPrint, Klipper/Moonraker): status, send, print | Done |
| USB printing from the browser (Web Serial), with a simulated printer | Done (web only) |
| Share models with a licence, comments, stars, favourites | Done |
| Popular-models catalogue from Thingiverse and MyMiniFactory | Built; MyMiniFactory needs an OAuth app with a public HTTPS address |
| Sign-in with email, Google, Ethereum wallet | Done (mobile: no wallet yet) |
| CI with checks, coverage gate, images built on release tags | Done |
| Delivery workflow (spec → PR → AI review → merge → release tag) | Released 2026-11-13 |
| Website UX/UI polish | Released 2026-11-15 (website v0.1.0) |
| Getting-started guide for first-time printer owners | Released 2026-11-21 |
| Export a customised model as 3MF for your own slicer | Released 2026-11-21 (website v0.2.0) |
| Tested print profiles per printer and filament; richer studio parameters | Released 2026-11-22 (website v0.3.0, API v0.1.0) |
| Print history and cost per print | Released 2026-11-22 (print queue dropped 2026-11-28) |
| In-product guide and printer setup wizard | Released 2026-11-22 |
| Remixes and "I made this" posts; filament spool tracking | Released 2026-11-22 |
| Catalogue seeded from Model Crawler exports, with licences | Released 2026-11-25 (website v0.3.1, API v0.2.0) |
| Public on existing hosting, with moderation of reported posts | Live since 2026-11-26, with uptime alerts and daily backups |
| Model pages in search and shared previews; phone notifications for finished or failed prints; help when a print fails | Released 2026-11-27 and 2026-11-28 |
| Step-by-step guides (shorter, picture-first), one guide per filament, Vietnamese and English addresses, first hand-picked collection (Christmas), crawlable library with richer link previews, faster model pictures, favicon | Released 2026-11-28 to 2026-11-29 (website up to v0.14.0) |
| "Before you print" summary on model pages; one logo and share image; list-page data for search; email confirmation before posting | Released 2026-11-30 (website up to v0.18.0) |
| Collections the owner edits without a code change; community build logs; privacy page and which content brings visitors; monthly digest; reliable account emails | Released 2026-12-01 to 2026-12-02 (website up to v0.23.0) |
| About page and answers for AI assistants, so people find PrintLab by name; still covers for animated pictures; catalogue grown to 710 trending models | Released 2026-12-05 (website v0.24.0) |
| Figure cutter: cuts a figure into printable parts that glue back together, with wrist and ankle cuts and Anycubic printers; "All models" in the menu | Released 2026-12-06 to 2026-12-07 (website up to v0.28.0) |
| Forgot password on the website and in the mobile app; sign-in limits count each visitor; a one-minute video on how to use the figure cutter (Vietnamese voice-over, English captions) | Released 2026-12-07 to 2026-12-08 (website up to v0.31.0, mobile app v0.1.1) |
| Server parts (API and image service) moved to the latest Go release | Released 2026-12-09 (API v0.13.0) |
| **Public environment** (single small cloud node, Kubernetes, automatic HTTPS, deploy from released images) | Later, once there are users |

## Open items

Since 2026-11-28 PrintLab focuses on content (models, guides, learning material, community posts, search) instead of printer control: the printer makers' own apps already handle printing well. Shipped printer features stay and get fixes, but no new work.

- Now: the owner's end-to-end print test of the figure cutter (US-90); a design service that keeps creating and improving printable models on existing hosting (US-89, 48-hour trial done; building blocks and a picture judge merged 2026-12-09); the monthly figure for visits from search, readable from early January (US-76).
- Next: MyMiniFactory models (US-4).
- Done since 2026-11-30: "Before you print" summary (US-81), one brand (TASK-77), email confirmation (US-41), collections edited without a code change (US-78), build logs (US-80), which content brings visitors (US-83), monthly digest (US-82), wrist and ankle cuts (US-92), Anycubic printers in the cutter (US-93), a video on how to use the cutter (US-96); the public-environment items (US-66, TASK-42, TASK-3).
- Later: the cloud environment. Deferred: user-published parametric models (US-33), the mobile app in the stores (US-43).
- Closed: the print queue (US-35) and direct printing to closed-firmware printers (US-30).

Plan and prioritised backlog: [plan.md](plan.md).
