# Changelog

User-visible changes to ToDemiDo. Only released versions get their own section —
the patch level in between is a merge counter, not a statement about the change.

## [1.6.0] — unreleased

### Added
- **Demi collects coins for what you get done.** One for every finished task (up to 20
  a day), every focus phase you see through to the end — on iPhone, iPad or Apple
  Watch — and every shopping list you tick off completely, plus five for each streak
  milestone and a daily coin you collect with a tap when you drop by. A coin hops over
  to Demi each time. Deliberately reward-only: coins never
  expire, nothing is ever taken away, and Demi never goes hungry or sad on a slow day.
- **A kiosk for Demi.** Swap coins for fourteen accessories, from a bow to a magic wand,
  and twenty-nine pieces for Demi's room, from a guitar to a fireplace. Everything has a fixed
  price and stays on the shelf — no random rewards, no limited-time offers, no real
  money. Try anything on first to see it on Demi or in the room, even before you have
  the coins.
- **Demi wears what you pick, everywhere.** Beanie, glasses, scarf and the rest show
  up in the app, in widgets, in the Live Activity and on Apple Watch.
- **Demi has a room.** Furnish it with a bed, a tea table, a desk, plants, wallpaper
  and floors. The room follows Demi's mood: asleep in bed when everything is done, tea
  on a focus break, at the desk while you focus. Long-press Demi above your task list
  to drop by — after dark, it's evening in there too.
- **Demi keeps you company while you focus.** During a focus session you see Demi's
  room instead of the timer ring, and if you leave your device untouched for a while,
  the room becomes a standby screen with the time on top — a tap brings you back. Now
  and then Demi does something small with what you've furnished: waters the plant,
  reads a book, plays the guitar on a break. You choose the delay, or turn standby off,
  in Settings.
- **Little moments in Demi's room.** Feed the goldfish, roast a marshmallow by the
  fireplace, watch for shooting stars through the telescope, or dance to a record with
  headphones on. Every accessory has its own small move, from a slipping crown to a
  balloon that tries to float away. Demi hops over to wherever it's headed: into bed,
  behind the desk or into the beanbag.
- **One switch turns it all off.** "Coins and Demi's room" in Settings hides coins,
  kiosk and room on all your devices. Coins keep collecting quietly, so nothing is lost
  if you switch it back on.

## [1.5.0] — 2026-12-09

### Added
- **End-to-end encryption.** Everything you type — task titles and notes, steps, list
  names, stores, items and places — is now encrypted on your device, and sharing with
  friends still works. Until older app versions are retired, a plain copy is kept
  alongside; it is then deleted in one step. Two-factor sign-in, deleting your account
  right in the app, and reporting or blocking people come with it.
- **ToDemiDo on Apple Watch.** A focus timer on your wrist with Demi in the middle of the
  ring. It runs on the watch itself, so it keeps going without your iPhone nearby, and
  the Live Activity gets its own view in the Smart Stack.
- **Meet Demi.** A new look built around Demi, a little mochi who reacts to your day
  without ever judging it: in the app, in new widgets for your next task and for today,
  and in the app icon, with your own colors for light and dark mode — plus a Pride and a
  Trans Demi.
- **On-device help with big tasks.** With Apple Intelligence, Demi suggests small first
  steps for a task and turns a quick sentence like "call the dentist tomorrow at 9" into
  a task. It all happens on your device.
- **Notifications your way.** Turn each kind on or off, get pushes in your device's
  language, and hear about it when someone adds to a shared shopping list.

### Changed
- **Made for the iPhone Duo.** Unfolded, lists and details sit side by side; half-folded
  on a table, the focus timer stands on top with the controls below the fold.

## [1.4.0] — 2026-07-24

### Added
- **Your own streak is finally visible — and milestones are celebrated.** Until now
  the flame only showed up next to *friends*; your own streak was nowhere in the app.
  It now sits in your profile, and hitting 3, 7, 14, 30, 50, 100, 200 or 365 days
  brings up a card with the number and a burst of confetti. The streak stays strict on
  purpose: no freezes, no grace days, no jokers — daily means daily.
- **Due dates can show up in your calendar.** Turn it on and each due task appears as a
  short entry in a separate "ToDemiDo" calendar, which you can hide or show like any
  other. Off by default, and the app only ever reads its own calendar — to clear away
  entries for tasks you have finished. Your other appointments are never touched.
- **Planned start times become real time blocks.** Give a task a start time and an
  estimate, and the calendar reserves that stretch. Checking the task off leaves the
  block in place with a ✓ instead of deleting it, so the day still reads back honestly
  afterwards.
- **You can reset and change your password.** A forgotten password now sends a six-digit
  code you type straight into the app — no link to chase through a browser, and it works
  even when the mail arrives on another device. Changing your password lives in
  Settings under Account.

### Changed
- **Streak days now end at midnight Central European Time, not UTC.** Finishing something
  at 1 a.m. used to count towards the previous day in summer. Your flame may shift by a
  single day once, and then stays honest.

### Fixed
- **The "over your estimate" state now also appears if you were on a break.** Locking
  your phone during a break and crossing your estimate while away used to leave the Live
  Activity stuck on the break look. It now switches over on its own.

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
