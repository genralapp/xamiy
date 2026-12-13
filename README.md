# XAMİY

XAMİY is a bilingual Arabic/English platform for personal and business finance management.

- **Official website:** https://xamiy.com/
- **Repository:** https://github.com/xamiy1/xamiy
- **Hosting:** GitHub Pages

## Overview

The application combines personal, shop, and business finance tools in a responsive interface. Features include transaction tracking, budgets, goals, reports, calculators, account preferences, recurring transactions, and data backup/restore.

Arabic uses right-to-left (RTL) layout; English uses left-to-right (LTR). Existing visual identity, navigation, and application behavior are maintained as project requirements.

## Repository layout

```text
.
├── index.html
├── README.md
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/
    │   └── app.css
    └── js/
        └── app.js
```

## Development

This is a static web application and currently has no build step. Open `index.html` for a basic preview. For browser storage and secure-context APIs, serve the repository with a local HTTP server or use GitHub Pages.

Asset paths are relative to the site root. The custom domain serves the application from `/`.

## Data and privacy

The current implementation uses browser local storage for application data. Export a backup before clearing browser data or changing devices. Do not commit real user records, passwords, access tokens, or API secrets.

Test backup restoration with disposable sample data before relying on it for important records.

## Recurring transactions

Recurring schedules support daily, weekly, monthly, and yearly frequencies. Generation is handled by the client when the app is opened or active; it is not a server-side scheduler.

## Search engine optimization

The public root page includes a descriptive title and meta description, canonical URL, Open Graph and Twitter metadata, and WebApplication structured data. `robots.txt` references `sitemap.xml`. The sitemap currently lists the public root URL only; add other genuinely public, indexable pages if they are introduced later.

Do not expose private account data or authenticated content to search crawlers. Keep the canonical URL aligned with the production domain.

## Release and maintenance rules

- Preserve the XAMİY visual identity, navigation, and existing features.
- Review the latest `main` branch before each change.
- Test affected functionality, Arabic/English switching, RTL/LTR, and responsive layouts.
- Do not change DNS, GitHub Pages, HTTPS, or production deployment configuration without explicit approval.
- Do not publish untested changes. Record the actual tests and known limitations.

## License

No open-source license is currently declared. All rights remain with the project owner unless a license is added.
