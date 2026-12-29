# Straight Bussing data

Ground-truth arrivals of the UChicago campus shuttles, collected by the unofficial
[Straight Bussing](https://github.com/blobberus/straight-bussing) tracker, plus the RouteKnower methodology
for learning drive and arrival times from them. **Updated automatically every 30 minutes.**

**See the bus movement:** https://blobberus.github.io/straight-bussing-data/ (pick a day and a route; each line
is one bus trip moving stop to stop over time; hover or tap a point for the stop and time).

## What is here
| Path | What |
|---|---|
| `data/arrivals/<service day>/<route>.csv` | one row per bus arriving at a stop (GitHub shows each file as a table). A service day runs 4:00 AM to 3:59 AM Chicago time, so late-night trips stay with their evening. |
| `data/latest.csv` | the newest 200 arrivals, all routes |
| `data/index.json` | days, routes and counts (used by the viewer) |
| `data/network/` | route colors, stop names and stop order from the public GTFS schedule |
| `methodology/` | `RouteKnower.md` (the experiment plan, test protocol, data targets, experiment log), `experiments/routeknower/` (experiment write-ups), and the data / algorithm / backtest docs |
| `algorithm-test/` | a test bench for arrival-time prediction: Passio, the timetable, boosted trees and a neural network scored against the current accuracy goal on the public forecast tables (trained on earlier days, tested on later ones), what makes buses come later than shown, and the conclusion (`algorithm-test/README.md`, `CONCLUSION.md`). Run it with `python algorithm-test/run_all.py` |
| `index.html`, `viewer.js`, `viewer.css` | the viewer page |
| `scripts/sync.py`, `scripts/test_sync.py`, `.github/workflows/sync.yml` | the sync that keeps all of this current, and its test (run before every rebuild) |

**What each column means, in plain English:** [`methodology/docs/DATA-GUIDE.md`](methodology/docs/DATA-GUIDE.md)
(with a worked example row and spreadsheet recipes). The prediction goal (the 10% rule), how predictions are scored and
the plan to improve them: [`methodology/docs/GOAL-AND-METHOD.md`](methodology/docs/GOAL-AND-METHOD.md). Technical details: `methodology/docs/DATA.md` ("Schema"). Times are good to about +-10 s; `segment_s` is the time from
the previous detected stop; `passio_pred_epoch` is the official app's prediction made at least 2 minutes earlier.

**Correction (2026-11-11):** from Oct 29 to Nov 11, 2026 the per-day files and `data/latest.csv` had the 15 columns of
the prediction file instead of the 25 arrival columns (no `source`, `segment_s`, `dwell_s`, `passio_pred_epoch`, stop
coordinates ...), and about 4,300 rows too many: the sync read a rotated prediction file as arrivals. Fixed; every
file was rewritten on Nov 11. A copy downloaded in that time should be downloaded again (app repo
docs/DATA-COLLECTION-LOG.md, DC-026).

## How it stays current
The app repo collects arrivals around the clock (GitHub Actions every 30 minutes plus a local collector) into its
public `data` branch. This repo's `sync` workflow pulls that branch and the methodology files every 30 minutes, splits
the data by day and route, and commits only what changed. The methodology's source of truth stays in the app repo
(edit it there); this copy follows within the hour.

Unofficial; not affiliated with the University of Chicago. The feed holds vehicle positions and predictions only:
no rider data. Official service information: 773.702.8181.

## Latest
<!-- SYNC:BEGIN -->
_Last sync: 2026-12-29 06:22 UTC · 250,445 arrivals · 82 service days · newest arrival 2026-12-29 00:01:14 (Chicago time)_

| Service day | Arrivals | Routes | Files |
|---|---:|---:|---|
| 2026-12-28 | 3,866 | 12 | [data/arrivals/2026-12-28/](data/arrivals/2026-12-28) |
| 2026-12-27 | 735 | 4 | [data/arrivals/2026-12-27/](data/arrivals/2026-12-27) |
| 2026-12-26 | 604 | 4 | [data/arrivals/2026-12-26/](data/arrivals/2026-12-26) |
| 2026-12-25 | 559 | 4 | [data/arrivals/2026-12-25/](data/arrivals/2026-12-25) |
| 2026-12-24 | 4,273 | 12 | [data/arrivals/2026-12-24/](data/arrivals/2026-12-24) |
| 2026-12-23 | 4,305 | 12 | [data/arrivals/2026-12-23/](data/arrivals/2026-12-23) |
| 2026-12-22 | 4,393 | 12 | [data/arrivals/2026-12-22/](data/arrivals/2026-12-22) |
| 2026-12-21 | 4,353 | 12 | [data/arrivals/2026-12-21/](data/arrivals/2026-12-21) |
| 2026-12-20 | 708 | 4 | [data/arrivals/2026-12-20/](data/arrivals/2026-12-20) |
| 2026-12-19 | 786 | 4 | [data/arrivals/2026-12-19/](data/arrivals/2026-12-19) |
| 2026-12-18 | 4,318 | 12 | [data/arrivals/2026-12-18/](data/arrivals/2026-12-18) |
| 2026-12-17 | 4,363 | 12 | [data/arrivals/2026-12-17/](data/arrivals/2026-12-17) |
| 2026-12-16 | 3,853 | 12 | [data/arrivals/2026-12-16/](data/arrivals/2026-12-16) |
| 2026-12-15 | 4,258 | 12 | [data/arrivals/2026-12-15/](data/arrivals/2026-12-15) |

Routes on 2026-12-28:

| Route | Arrivals | File |
|---|---:|---|
| Apostolic/Drexel | 764 | [apostolic-drexel.csv](data/arrivals/2026-12-28/apostolic-drexel.csv) |
| Red Line/Arts Block | 567 | [red-line-arts-block.csv](data/arrivals/2026-12-28/red-line-arts-block.csv) |
| Downtown Campus Connector | 526 | [downtown-campus-connector.csv](data/arrivals/2026-12-28/downtown-campus-connector.csv) |
| Midway Metra | 424 | [midway-metra.csv](data/arrivals/2026-12-28/midway-metra.csv) |
| Friend Center/Metra | 353 | [friend-center-metra.csv](data/arrivals/2026-12-28/friend-center-metra.csv) |
| 53rd Street Express | 352 | [53rd-street-express.csv](data/arrivals/2026-12-28/53rd-street-express.csv) |
| Apostolic | 236 | [apostolic.csv](data/arrivals/2026-12-28/apostolic.csv) |
| East | 206 | [east.csv](data/arrivals/2026-12-28/east.csv) |
| Central | 133 | [central.csv](data/arrivals/2026-12-28/central.csv) |
| South | 122 | [south.csv](data/arrivals/2026-12-28/south.csv) |
| Drexel | 111 | [drexel.csv](data/arrivals/2026-12-28/drexel.csv) |
| North | 72 | [north.csv](data/arrivals/2026-12-28/north.csv) |
<!-- SYNC:END -->
