# Property Listing Website Builder

Self-hosted property listing manager that generates a shareable listing site in one click.

<p>
  <a href="https://zhirai.cloud/#work/property-listing-website-builder"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> Project page: https://zhirai.cloud/#work/property-listing-website-builder · [Releases](https://github.com/zhirai-tech/property-listing-website-builder/releases) · [中文文档](README.zh-CN.md)

Enter a property in the admin: photos, video, price, area, surroundings, then generate a listing page you can send out.

Static HTML export, maps, i18n and reminder flows. The database is Node's built-in node:sqlite, so no separate database service.

![Property Listing Website Builder](docs/evidence/25-admin-desktop.png)

## Features

- Listings with photos and video
- Responsive public listing page
- Static HTML export
- Maps and i18n
- Reminder flows

## Requirements

| Item | Requirement |
| --- | --- |
| Platforms | Web / Node.js 24+ |
| Stack | Node.js / SQLite / TypeScript |
| Node.js | >= 24 (native type stripping runs TS with no build step) |
| pnpm | >= 9 |
| Database | Node's built-in node:sqlite, no server needed |

## Install

1. **Install and initialise**

   ```bash
   pnpm install
   cp .env.example .env
   pnpm seed          # optional: 3 demo listings
   pnpm start
   ```

2. **Open the admin** — http://127.0.0.1:3210/admin/ , health check at /healthz.

3. **Change the default password** — The demo password comes from ADMIN_PASSWORD in .env (example value admin12345) and must be changed before going live.

## Usage

- Runs on: Web / Node.js 24+
- The demo password comes from ADMIN_PASSWORD in .env (example value admin12345) and must be changed before going live.

## FAQ

**Q: Does email really send?**

SMTP has not been verified against a real mail server; the default console adapter only writes the message to the server log.

**Q: Can I ship the demo photos?**

No, those are CC0 placeholders; replace them with your own shots before publishing.

**Q: Known limitations?**

Nearby places are unverified (public Overpass returned 406 in the test environment), custom domain verification was only tested with an injectable DNS adapter, backups are local and unencrypted, and only 4 of the 12 optional UI languages have strings.

## Changelog

| Version | Date |
| --- | --- |
| — | 2026-12-22 |
| — | 2026-12-10 |

Full history and assets: [Releases](https://github.com/zhirai-tech/property-listing-website-builder/releases).

## Known issues

- SMTP has not been verified against a real mail server.
- Sample photos are CC0 placeholders; replace them before publishing.
- Only 4 of the 12 optional UI languages have strings.

## License

MIT — see [LICENSE](LICENSE).

## Author & Contact

ZHIRAI Studio · <https://zhirai.cloud> · [All works](https://zhirai.cloud/#works)

## More documentation

- [STANDARD.md](STANDARD.md)
- [docs/HOW_TO_VERIFY.md](docs/HOW_TO_VERIFY.md)
