# Monitor Slice

This repo now includes the reusable monitor layer that was originally developed on HQ:

- `bin/piston-render-codex-monitor`
- `bin/piston-watch-codex-monitor`
- `systemd/user/piston-codex-monitor.service`

## What it does

- reads Codex rollout/thread data from the local Codex SQLite/session state
- reads run logs and structured summary sidecars from the local `runs` directory
- reads the rolling todo board
- publishes day-by-day HTML and JSON monitor pages into an output directory
- watches the relevant state paths and re-renders on changes

## Important knobs

- `BOT_CODEX_STATE_DB`
  - override the Codex SQLite state path
- `BOT_MONITOR_OUTPUT_DIR`
  - override the published HTML/JSON output directory
- `BOT_MONITOR_NAME`
  - override the neutral `Piston Monitor` page title and topbar identity
- `BOT_MONITOR_AVATAR`
  - override the optional favicon/avatar source image
- `BOT_MONITOR_FAVICON_NAME`
  - override the favicon filename written into the output directory
- `BOT_TODO_FILE`
  - override the todo board path
- `BOT_RUN_LOG_DIR`
  - override the run-log directory used for summary sidecars
- `BOT_MONITOR_MIN_INTERVAL_SECONDS`
  - minimum seconds between recent-day renders while files are changing; defaults to `1`

The shared runner now writes those sidecars as:

- `~/.local/state/piston/runs/<timestamp>-<mode>.summary.json`

That gives the monitor a structured `headline` source instead of relying only on rollout heuristics.

The watcher relies on those same defaults and watches the matching paths under `$HOME` unless you override them.

## Included, but still opinionated

The shared slice keeps the existing UI structure while using neutral Piston
paths and identity defaults:

- day index plus per-day pages
- timeline view
- rolling todo list
- grouped tool output

Creative exploration runs use ephemeral Codex sessions, so they have no session
rollout. The monitor publishes their retained summary sidecars as distinct
`dream` entries, including the final message and observed start/completion times.
These are summary records, not reconstructed tool transcripts.

Day JSON contains only the display-entry tree (not its duplicate raw entry
tree). Display strings are capped at 12,000 characters with explicit truncation
markers, and embedded data-URL binary is omitted. Full original run/session logs
remain local and unchanged; the browser does not provide on-demand full logs.
Day JSON is published by atomic replacement. Both index and day polling wait
five seconds after the previous fetch/body/refresh settles, including failures,
so slow responses do not accumulate concurrent requests.

That is useful enough to share as-is, even though it is not yet a polished generic theming/configuration layer.

The watcher performs one full render at startup and local-day rollover. During
an active day it scans only the current rollout suffix and rewrites only the
affected recent day, leaving historical pages untouched. It also drains file
events until the minimum interval expires, coalescing rapid write bursts. The
watch set deliberately excludes Codex's SQLite/WAL files: rollout creation and
writes already cover visible session changes, while database housekeeping can
otherwise trigger renders with no new monitor content.

## Not included yet

- a more formal packaging/bootstrap story for the published HTML directory itself
- a configurable theme system
- a repo-agnostic abstraction over Codex thread semantics
