# Changelog

User-visible changes to ToDemiDo. Only released versions get their own section —
the patch level in between is a merge counter, not a statement about the change.

## [1.3.0] — 2026-07-19

### Added
- **Intraday recurring tasks** — series can now repeat *every X hours*, not just on a
  day grid. You pick the interval and a start time; after check-off the next occurrence
  appears X hours later and a local reminder nudges you. Deliberately **point-free**:
  these are habit nudges (drink water, stretch), so they can't flood the scoring economy.
- **Colour accent in the Live Activity** — the chosen accent now also tints the focus
  phase on the Lock Screen and in the Dynamic Island. Break and over-estimate keep their
  own state colours.

### Changed
- **The colour accent now applies app-wide** — including every sheet (settings, profile,
  lists, archive, friends) and all selection states, which previously fell back to the
  system default.

### Fixed
- **Shared focus sessions no longer count yesterday's leftovers.** A task planned for
  yesterday but still marked as focused used to inflate the session progress bar after
  midnight; it now drops out automatically, as it already did in solo focus.
- **The "over your estimate" state now appears mid-session.** If you locked the phone
  before crossing your estimate and crossed it while away, the Live Activity never
  flipped. It now switches on its own at the right moment — without push notifications.

## [1.2.0] — 2026-07-18

### Added
- **Public focus sessions** — a host can open a running session to friends, who then see
  it and join without an invitation. The first opening sends a push, switchable per
  friendship and direction.
- **Inbox on the home screen** — notifications are reachable from the tasks tab, not just
  from the friends tab.

## [1.1.0] — 2026-07-16

### Added
- **App badge** for unread notifications.
- **Welcome onboarding** before sign-in — five slides, one per tab.
- **Launch screen** on cold start, so restoring a saved session no longer flashes the
  sign-in form first.

### Changed
- Display name tightened to **ToDemiDo**.
- Assigning a task straight from quick capture no longer interrupts typing.

## [1.0.x] — 2026-07

First released versions, covering the foundation: tasks with subtasks, notes, due dates
and estimates; shopping lists with per-store grouping and on-device location reminders;
the friend system with sharing and delegating; focus sessions with a Live Activity; and
the competition point system with its weekly leaderboard.
