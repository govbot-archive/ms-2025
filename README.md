# Mississippi legislature: 2025 Regular Session (2025)

**A finished legislative session, archived.** 2025-01-07 to 2025-04-06 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped once after the session ended (2026-11-29), when Govbot moved to one
repo per session (Nov 2026). It was `govbot-data/ms-2025` until it moved here; its git history is that
scrape and the text extraction after it. Nothing here is scraped again. Corrections are made as visible
commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape it was built from | [govbot-archive/ms-2025-scraper](https://github.com/govbot-archive/ms-2025-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- 105 bills have no text: the SN records (Senate nominations, SN 1 to SN 105) have no bill text to extract.

## Layout
`country:us/state:ms/sessions/2025/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first scraped it (2026-11-29 for every action here: the session was scraped once, after it ended).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
