**English** · [Tiếng Việt](README.vi.md)

# Kim Quoc

Website and back office for Kim Quoc, a roller-shutter installation and repair business. Snapshot 2026-12-10.

- **Stack:** a single Node server with no external libraries and built-in SQLite; runs in Docker.
- **Status:** live.

## Features

| Area | Features |
| --- | --- |
| Customer site | Services, price list, FAQ, hotlines, Zalo and Facebook links, booking / quote request form, search-engine and social-preview metadata |
| Back office | Orders (status, technician, appointment, quote), day calendar, technicians, warranties, stock of motors and parts, price list, shop settings; phone-friendly |
| Sign-in | Single access code or a one-time code generated at start-up; 30-day signed session; lockout after repeated failures |

## Delivered

Working process, two hotlines + Facebook, rename to Kim Quoc, one-time-code login, code clean-up, code-based login, guide fixes, README, SEO (sitemap, robots, social cards, structured data, caching), advanced SEO (canonical site address, no-index for private pages, proper 404 page, redirects, service catalogue in structured data, compression), site address passed to the production deployment, branch coverage about 95%, promo clip scripts, security headers (no embedding in other sites, HSTS), automatic database backups, a limit on booking-form submissions, a page per service with FAQ structured data, service pre-selected in the form when coming from a service page, a health check with an outside monitor that emails the owner when the site is down, and a recovery guide. Main branch of the code repository protected; first restore test of a backup copy passed; where customers come from and how they get in touch (2026-12-10).

## Open items

- Submit the sitemap to Google Search Console; refresh cached social previews.
- Phone notification for every new booking (US-57): live since 2026-12-08; the owner turns it on and tests it on the real phones.
- Returning customers' history and warranties that end soon (US-58): live since 2026-12-08; owner check with real orders.
- Where customers come from and how they get in touch (US-105): live since 2026-12-10; the owner checks the customer-sources page on real figures after a few days.
- Regular restore tests of the database backups (MONITOR-45; first passed 2026-12-10).

Plan and prioritised backlog: [plan.md](plan.md).
