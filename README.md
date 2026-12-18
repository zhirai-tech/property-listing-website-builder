[English](README.md) | [简体中文](README.zh-CN.md) | [Personal Website](https://zhirai.cloud)

# Property Listing Website Builder

A lightweight property listing manager and one-click listing-site generator.

## Screenshots
![Admin properties](docs/evidence/02-admin-properties.png)
![Public listing desktop](docs/evidence/04-public-page-desktop.png)
![Public listing mobile](docs/evidence/12-public-page-mobile.png)

## Features
- Property entry with photos and videos
- Responsive public listing pages
- Static HTML export
- Map and multilingual support
- Reminder workflows

## Quick Start

```bash
pnpm install
cp .env.example .env
pnpm seed          # optional: 3 demo listings
pnpm start
```

- Admin: `http://127.0.0.1:3210/admin/`
- Health check: `http://127.0.0.1:3210/healthz`
- The demo password comes from `ADMIN_PASSWORD` in `.env` (sample value `admin12345`); change it for production.

## Requirements
- Node.js >= 24 (runs TypeScript with native type stripping; no build step)
- pnpm >= 9
- SQLite comes from Node's built-in `node:sqlite`; no separate database server is needed

## Known limitations
- SMTP delivery has not been tested against a real mail server; the default `console` adapter writes mail content to server logs.
- Surrounding-place data was not verified with real data; the public Overpass endpoint returned HTTP 406 in the test environment.
- Custom-domain verification was covered with an injectable DNS adapter, not against real public DNS.
- Demo photos are CC0 placeholders, not real property listings. Replace them with your own photos before publishing.
- Backups are local and unencrypted.
- Only four of the twelve optional interface languages have catalogue entries; the admin interface is Chinese-first.

See `README.zh-CN.md` §8 for the full list of known limitations and §9 for exFAT/pnpm environment notes.

## Verification
- `pnpm smoke` — end-to-end checks (login → create → upload → publish → public access → reminders → export → backup/restore → unpublish → delete).
- `pnpm test` — unit and integration tests.
- `pnpm typecheck` — TypeScript checks.
- `pnpm verify` — local verification flow.

These commands are documented in the repository; no test results are claimed here for the current snapshot.

## License
MIT License; retain LICENSE and NOTICE. Third-party components remain under their own licenses.

---

## Author & Contact

**ZHIRAI · 智睿科技 · 独立开发者**

- Personal website: [zhirai.cloud](https://zhirai.cloud)
- GitHub: [github.com/zhirai-tech](https://github.com/zhirai-tech)
- Technical support: [xtang3125@gmail.com](mailto:xtang3125@gmail.com)
- Business / cooperation: [zhirai@zhirai.cloud](mailto:zhirai@zhirai.cloud)
- Slogan: *Build Ideas Into Reality / 把想法变成现实*
- Copyright: © 2026 ZHIRAI. All Rights Reserved.
