<p align="center">
  <img src="assets/icon.png" alt="ToDemiDo app icon" width="140">
</p>

<h1 align="center">ToDemiDo</h1>

<p align="center">
  <strong>An ADHD-friendly task tracker for iPhone and Apple Watch</strong> — built around
  frictionless capture, a distraction-free focus mode, and doing things <em>together</em> with friends.
</p>

> **Current version: 1.5.0** · in active development
> This repository is a public showcase. The source code is kept in a private repository.

## The idea in one paragraph

Most task apps assume you already know what to do and simply forgot. ToDemiDo assumes the harder
part is **starting** — so capturing a thought costs one field (only the title is required),
planning a day is a deliberate act separate from deadlines, and finishing something is rewarded
immediately with confetti, points and a streak. Where other apps nag, this one tries to make the
next step small enough to take — and Demi, a little mochi, keeps you company without ever judging
your day. It is built for a single person's real use, in German and English,
and it is deliberately **online-first** rather than a sync-conflict engine.

## What's in the app today

- **Tasks** — only the title is mandatory, so a thought can be captured instantly. Deliberately few
  priorities (*Ruhig · Wichtig · Dringend*), plus subtasks, notes, due dates, time estimates and
  optional location reminders. Completed work moves to an archive. With Apple Intelligence, the
  app suggests small first steps for a big task and turns a quick sentence into a task, entirely
  on the device.
- **Day plan, not just deadlines** — *when something is due* and *when you will do it* are two
  different fields. A day-budget bar makes over-planning visible; there is deliberately **no
  rollover**, so unfinished work doesn't silently pile up into a debt heap.
- **Recurring tasks** — day-based series ("every X days", "on weekdays") and, since 1.3.0,
  intraday ones ("every X hours") for habit nudges. Each occurrence is its own task, so every
  completion earns its reward and keeps streaks intact.
- **Focus** — a distraction-free Pomodoro timer with a **Live Activity** on the Lock Screen and in
  the Dynamic Island, including an "over your estimate" state. Focus sessions can also be **shared**:
  a room with a common timer where friends see each other's progress as numbers only, never contents.
- **Apple Watch** — a focus timer on your wrist with Demi in the middle of the ring. It runs on the
  watch itself, so it keeps going without your iPhone nearby.
- **Widgets** — Demi, today's progress and your next task on the Home Screen and Lock Screen.
- **Shopping** — separate shopping lists, items grouped by **store**, recurring items, and
  location-based reminders when open items are near a store. The geofencing runs entirely on-device;
  location data never leaves the phone.
- **Competition** — a fair, cheat-resistant point system. Your own tasks give a small capped point;
  tasks assigned by a friend give priority-weighted points that the assigner can contest for 42 hours.
  Weekly reset, leaderboard among friends, mutual progress sharing.
- **Friends, sharing & delegating** — friendships by request/accept (not by typing arbitrary
  e-mail addresses), blocking, sharing a single task or a whole list, and assigning a task so it
  leaves your list and reminds only the person responsible.
- **Streaks & milestones** — consecutive days with at least one completed task, celebrated at
  thresholds with confetti and a card. Deliberately hard: a missed day resets it.
- **Privacy & safety** — everything you type (task titles and notes, steps, list names, stores,
  items and places) is encrypted on your device, and sharing still works. Until older app versions
  are retired, a plain copy is kept alongside; it is then deleted in one step. Optional two-factor
  sign-in, deleting your account in the app, and reporting or blocking people.
- **Personalisation** — light/dark appearance and a colour accent as two independent axes, a Demi
  look (including Pride and Trans) and your own app icon colours for light and dark mode. German
  and English throughout.
- **Made for the iPhone Duo** — unfolded, lists and details sit side by side; half-folded on a
  table, the focus timer stands on top with the controls below the fold.

## How it is built

- **Client:** Swift / SwiftUI for iOS and watchOS, with a WidgetKit extension for the Live
  Activity and the widgets. On-device features use Apple's Foundation Models.
- **Encryption:** content is encrypted on the device with per-task and per-list keys, and shared
  through keys wrapped for each recipient. The old plaintext columns stay only until the last
  older app version is retired.
- **Backend:** [Supabase](https://supabase.com) (PostgreSQL) — online-first and the single source of
  truth, with Row Level Security, RPCs, Realtime updates and Edge Functions for push. There is no
  offline edit queue, only a small display cache for a fast cold start.
- **Scoring integrity:** points live in an append-only ledger with per-day and per-friend caps, so
  the competition can't be farmed; recurring series are structurally limited to one scoring
  completion per day.
- **Design decisions** are recorded as ADRs, and the domain vocabulary lives in a glossary — both in
  the private repository.

## Versions

See [CHANGELOG.md](CHANGELOG.md) and the [Releases](../../releases) tab.

---

*ToDemiDo is a personal project, shown publicly — but not open source.*
