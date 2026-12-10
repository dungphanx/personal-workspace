**English** · [Tiếng Việt](plan.vi.md)

# PrintLab – plan

Snapshot 2026-12-10. Requirements live in the linked issues; this page only orders them. Product page: [README.md](README.md).

## Vision

The place to find, learn and share 3D printing: good models, clear guides and a helpful community.

## Direction (2026-11-28)

PrintLab focuses on content: models, guides, learning material, community posts and search. It stops investing in printer control, because the printer makers' own apps and slicers already handle printing well. Printer features that have shipped (USB and network printing, notifications, spools, print history) stay and get fixes, but no new work.

## Goals

- The first place beginners look for a model or an answer about 3D printing
- Search brings most new visitors to guides, collections and model pages
- Every deployment traceable to a released version

## Non-goals

- New printer-control features (queues, direct printing to closed-firmware printers, remote printer settings)
- High availability or multi-region before there are users
- Re-hosting third-party model files

## Milestones and backlog

### Now: tools and steady content (no milestone yet)

| Priority | Item |
| --- | --- |
| Owner | [US-90](https://github.com/dungphanx/personal-workspace/issues/90) Cut a figure into printable parts that glue back together (released 2026-12-06; waits for the owner's end-to-end print test) |
| P1 | [US-89](https://github.com/dungphanx/personal-workspace/issues/89) A design service keeps creating and improving printable models on existing hosting, at no cost (48-hour trial done: 41 designs passed the checks; building blocks and a picture judge merged 2026-12-09, the judge stays off until a trial picks a model) |
| P1 | [US-76](https://github.com/dungphanx/personal-workspace/issues/76) Search engines find and rank guides and collections (all groundwork done; the monthly figure for visits from search is read in early January, then the story closes) |

### [M1 – Public environment](https://github.com/dungphanx/personal-workspace/milestone/1)

| Priority | Item |
| --- | --- |
| Done | [US-66](https://github.com/dungphanx/personal-workspace/issues/66) Public on existing hosting at no extra monthly cost (live since 2026-11-26, closed 2026-12-01) |
| Done | [TASK-3](https://github.com/dungphanx/personal-workspace/issues/3) Tag releases for components that have none (2026-12-01) |
| Done | [TASK-42](https://github.com/dungphanx/personal-workspace/issues/42) Monitor and back up the public environment (uptime alerts, daily backups on two disks, restore tested) |
| Done | [US-67](https://github.com/dungphanx/personal-workspace/issues/67) Owner reviews reported posts and restores or removes them |
| Later | [US-2](https://github.com/dungphanx/personal-workspace/issues/2) Cloud environment, once there are users |

### [M2 – Popular catalogue](https://github.com/dungphanx/personal-workspace/milestone/2)

| Priority | Item |
| --- | --- |
| P1 | [US-4](https://github.com/dungphanx/personal-workspace/issues/4) Popular MyMiniFactory models in the catalogue (more models to browse) |
| Done | [US-20](https://github.com/dungphanx/personal-workspace/issues/20) Catalogue seeded from Model Crawler exports (website v0.3.1, API v0.2.0) |

### Later (no milestone yet)

| Priority | Item |
| --- | --- |
| Deferred | [US-33](https://github.com/dungphanx/personal-workspace/issues/33) User-published parametric models (richer studio parameters are done) |
| Deferred | [US-43](https://github.com/dungphanx/personal-workspace/issues/43) Mobile app in the app stores (today the app is mostly printer control) |

### Done or closed

| Status | Item |
| --- | --- |
| Done | [US-96](https://github.com/dungphanx/personal-workspace/issues/96) A short video on how to use the figure cutter (2026-12-08) |
| Done | [US-93](https://github.com/dungphanx/personal-workspace/issues/93) Anycubic printers in the figure cutter (2026-12-07) |
| Done | [US-92](https://github.com/dungphanx/personal-workspace/issues/92) Wrist and ankle cuts when cutting a figure (2026-12-07) |
| Done | [US-82](https://github.com/dungphanx/personal-workspace/issues/82) Monthly digest of new models and guides (sign-up live 2026-12-02) |
| Done | [US-83](https://github.com/dungphanx/personal-workspace/issues/83) Owner sees which content brings visitors, with a privacy page (2026-12-01) |
| Done | [US-80](https://github.com/dungphanx/personal-workspace/issues/80) Makers publish build logs and tips (2026-12-01) |
| Done | [US-78](https://github.com/dungphanx/personal-workspace/issues/78) Hand-picked collections, edited without a code change (2026-12-01) |
| Done | [US-41](https://github.com/dungphanx/personal-workspace/issues/41) New accounts confirm their email before posting (2026-11-30) |
| Done | [TASK-77](https://github.com/dungphanx/personal-workspace/issues/77) One brand: favicon, logo and default share image (2026-11-30) |
| Done | [US-81](https://github.com/dungphanx/personal-workspace/issues/81) "Before you print" summary on model pages (2026-11-30) |
| Done | [US-75](https://github.com/dungphanx/personal-workspace/issues/75) Step-by-step guides, then shorter and picture-first (2026-11-28) |
| Done | [US-79](https://github.com/dungphanx/personal-workspace/issues/79) One guide per filament: PLA, PETG, TPU, ABS/ASA (2026-11-29) |
| Done | [US-29](https://github.com/dungphanx/personal-workspace/issues/29) Export a customised model as 3MF (website v0.2.0) |
| Done | [US-31](https://github.com/dungphanx/personal-workspace/issues/31) Tested print profiles per printer and filament (website v0.3.0) |
| Done | [US-32](https://github.com/dungphanx/personal-workspace/issues/32) Remixes and "I made this" photos |
| Done | [US-34](https://github.com/dungphanx/personal-workspace/issues/34) Filament spool tracking |
| Done | [US-36](https://github.com/dungphanx/personal-workspace/issues/36) Getting-started guide and printer setup wizard in the product |
| Done | [US-68](https://github.com/dungphanx/personal-workspace/issues/68) Model pages in search and shared previews |
| Done | [US-69](https://github.com/dungphanx/personal-workspace/issues/69) Phone notification when a print finishes or fails |
| Done | [US-70](https://github.com/dungphanx/personal-workspace/issues/70) Likely causes and fixes when a print fails |
| Closed | [US-35](https://github.com/dungphanx/personal-workspace/issues/35) Print history and cost done; print queue dropped (2026-11-28) |
| Closed | [US-30](https://github.com/dungphanx/personal-workspace/issues/30) Direct printing to closed-firmware printers: not planned (2026-11-28) |

## Risks

- Content needs steady writing time; without new guides and collections the site stalls
- Monthly cloud cost creeps up as usage grows
- External sources change their APIs or terms

## Open decisions

- Whether guides are written only by the owner or also by contributors (owner, US-75)
- Whether designs from the design service are published automatically or reviewed first (owner, US-89)
- Timing of the cloud environment (owner, US-2; after there are users)
