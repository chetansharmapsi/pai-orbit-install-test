# pai-orbit install stats

_Updated 2026-12-08 by the `install-stats` workflow. Do not edit by hand._

📊 **Dashboard with charts:** https://chetansharmapsi.github.io/pai-orbit-install-test/install-stats/

## Downloads per coding agent (installs + updates)

Release-asset downloads, counted by GitHub: one per install or update run (a plain download of the asset also counts, so treat this as a trend signal).

| Agent | Last 7 days | Last 30 days | All time |
|---|---|---|---|
| Claude Code | 3 | 3 | 12 |
| Codex | 3 | 3 | 10 |
| Copilot | 3 | 3 | 10 |

## Repo clones (Cursor + team + bots, trend only, not exact)

GitHub doesn't say who cloned, so Cursor installs can't be separated from bots, team clones and Claude Code catalog refreshes. CI checkouts are removed.

| Date | Clones | Unique machines | CI removed |
|---|---|---|---|
| 12-05 | 27 | 13 | 0 |
| 12-04 | 17 | 6 | 5 |
| 12-03 | 15 | 10 | 0 |
| 12-02 | 24 | 12 | 0 |
| 12-01 | 1 | 1 | 0 |
| 11-30 | 22 | 11 | 0 |
| 11-29 | 12 | 7 | 0 |
| 11-28 | 14 | 9 | 0 |
| 11-27 | 11 | 6 | 0 |
| 11-26 | 12 | 7 | 0 |
| 11-25 | 13 | 6 | 0 |
| 11-24 | 9 | 6 | 0 |
| 11-23 | 2 | 2 | 0 |
| 11-22 | 25 | 13 | 0 |

Typical quiet day: ~7 unique machines (median of the last 14 days). Days well above this suggest real installs.

> ⚠️ Clone numbers not updated: GET repos/chetansharmapsi/pai-orbit-install-test/traffic/clones?per=day -> HTTP 401: {
  "message": "Bad credentials",
  "documentation_url": "https://docs.github.com/rest",
  "status": "401"
}
