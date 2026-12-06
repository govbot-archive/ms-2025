# Provenance: Mississippi 2025 Regular Session

This repo is the archive of one finished legislative session: **Mississippi 2025 Regular Session**
(OpenStates session id `2025`, 2025-01-07 to 2025-04-06). It holds only that session's folder:

    country:us/state:ms/sessions/2025/

| | |
|---|---|
| Bills | 3,811 |
| Bills with roll-call votes | 1,022 |
| Roll-call votes | 1,609 |
| Bills with extracted text | 3,706 |
| Checked against | OpenStates' bulk export (generated 2025-06-24): 3,811 bills and 1,609 roll-call votes; every bill and every vote (bill, date, chamber, yes and no counts) matches |
| Scraped | run [46284621106](https://github.com/govbot-archive/ms-2025-scraper/actions/runs/46284621106), 2026-11-29, on a GitHub-hosted runner: OpenStates' `ms` scraper, `bills` |
| Raw scrape | [`govbot-archive/ms-2025-scraper`](https://github.com/govbot-archive/ms-2025-scraper) @ [`6fa9edc6`](https://github.com/govbot-archive/ms-2025-scraper/tree/6fa9edc623ead14db96290579deee1f512310a27) |
| Formatted | run [46285915956](https://github.com/govbot-archive/ms-2025/actions/runs/46285915956), Govbot's formatter (`actions/format`) at [`c254de99`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a) |
| Moved here | 2026-12-06: this repo from `govbot-data/ms-2025`, the scraper repo from `govbot-openstates-scrapers/ms-2025-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#337](https://github.com/chihacknight/govbot/pull/337)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/ms-2025-scraper` and `govbot-data/ms-2025`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-11-29 throughout.
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
