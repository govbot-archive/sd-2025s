# Provenance: South Dakota 2025 First Special Session

This repo is the archive of one finished legislative session: **South Dakota 2025 First Special Session**
(OpenStates session id `2025s`, 2025-09-03 to 2025-09-10). It holds only that session's folder:

    country:us/state:sd/sessions/2025s/

| | |
|---|---|
| Bills | 2 |
| Files | 6 |
| Bills with roll-call votes | 2 |
| OpenStates' count when copied | 2 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/sd-legislation-scraper`](https://github.com/govbot-history/sd-legislation-scraper) |
| Source commit | [`6049b200a2c48a1482792afa01dc3df867340de1`](https://github.com/govbot-history/sd-legislation-scraper/tree/6049b200a2c48a1482792afa01dc3df867340de1) (2025-12-29T08:33:33+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/sd/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`c254de996cd164a123d0a7739968c4c5d13cc50a`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (300 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
