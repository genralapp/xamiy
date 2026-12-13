# XAMİY

**XAMİY** is a bilingual (Arabic/English) platform for personal and business finance management.

- Official website: https://xamiy.com/
- GitHub repository: https://github.com/xamiy1/xamiy
- Hosting: GitHub Pages

## Product overview

XAMİY brings personal, shop, and business finance tools into one responsive interface. The application includes transaction tracking, budgets, goals, reports, calculators, account preferences, recurring transactions, and data backup/restore.

The interface supports Arabic (RTL) and English (LTR), responsive layouts, and configurable appearance options.

## Project structure

```text
.
├── index.html
├── README.md
├── robots.txt
├── sitemap.xml
├── manifest.webmanifest
└── assets/
    ├── css/app.css
    ├── js/app.js
    └── icons/
```

## Development

This is a static web application with no current build step. Open `index.html` for a basic visual review. For browser storage, service workers, and secure-context APIs, serve it through a local HTTP server or GitHub Pages.

Keep asset paths relative so the site works at the project preview path and on the custom domain.

## Data and privacy

The application stores account data in browser-local storage in the current implementation. Export a backup before clearing browser data or moving to another device. Never commit real user data, passwords, access tokens, or API secrets.

Test backup restoration with disposable sample data before relying on it for important records.

## Recurring transactions

Schedules support daily, weekly, monthly, and yearly frequencies. Generation runs when the application is opened or active; it is not a server-side scheduler. Review generated entries and test date boundaries before using the feature for bookkeeping.

## SEO

The public landing page includes a canonical URL, crawler directives, Open Graph and Twitter metadata, and WebApplication structured data. `robots.txt` points to the sitemap. Keep private or authenticated data out of public crawlable pages.

## Release and change policy

- Preserve the XAMİY visual identity, navigation, and existing features.
- Review the current `main` version before making changes.
- Test affected functionality, Arabic/English switching, RTL/LTR, and responsive layouts.
- Do not publish to `main` or change DNS, GitHub Pages, or HTTPS settings without explicit approval.
- Document limitations and test results honestly.

## License

No open-source license is currently declared. All rights remain with the project owner unless a license is added.
