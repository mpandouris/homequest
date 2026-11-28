# HomeQuest: specification

HomeQuest is a Home Assistant custom integration that adds **history, points, a leaderboard, a weekly
report, reminders, a chore rota and personal-list copies** on top of
[Better ToDo](https://github.com/Timmes123/ha-better-todo).

Better ToDo stays the task engine: lists, schedules, its card and the `todo.*` entities used by the
phone widget. HomeQuest runs in the same Home Assistant process, reads Better ToDo's data directly,
and records **who did what**.

- Domain: `homequest`
- Repository: private GitHub repo while in development, public when it is published to HACS
- Minimum HA: 2026.11 · Minimum Better ToDo: 1.2.0

---

## 1. Goals

1. A trustworthy **change history**: who added, edited, completed, uncompleted, skipped, deleted,
   reassigned or ticked a subtask, on which list. It can be filtered by person and by list type.
2. A **points system** with a leaderboard, streaks, levels and a weekly report, in the spirit of
   family-task-card.
3. Move the current YAML helpers, scripts and automations (reminders, rota, mirror) into one
   integration with a single settings screen. Then delete the YAML.
4. Publishable quality: config flow, translations, tests, hassfest and HACS validation passing.

## 2. Non-goals

- Replacing Better ToDo's task engine, card or scheduling.
- Real per-list privacy. Home Assistant has no per-entity permissions, so "personal" means *shown
  to its owner*, not *hidden from admins*.
- A native Android/iOS widget. The phone widget remains HA's standard to-do widget.

---

## 3. Architecture

```
Better ToDo (unchanged)                 HomeQuest
───────────────────────                 ─────────────────────────────────────────────
manager (tasks, lists) ◄── read ─────── Watcher: diff snapshots + capture "who"
websocket API ◄─────────── wrap ─────── User capture (connection.user / context.user_id)
todo.* entities                         Ledger store (.storage/homequest.history / .points)
better_todo_item_* events ─────────────►Event handlers
                                        Engines: points · reminders · rota · mirror · report
                                        Entities: sensors, switches, selects, numbers
                                        WS API + Lovelace cards (served by the integration)
```

### 3.1 Getting the data
- Get Better ToDo's manager from `hass.data["better_todo"]` (exact key verified at setup). Read the
  full task objects from it, including `schedule`, `interval`, `subtasks`, `rotation` and `history`.
- If the manager can't be found (for example after a Better ToDo update), raise a **Repair issue**
  and fall back to `better_todo.get_tasks` (reduced features: no subtasks or recurrence in the mirror).

### 3.2 Knowing who did it
Better ToDo 1.2.0 does not report who made a change, except for completions done through its card.
HomeQuest fills the gaps in layers:

| Source of change | How HomeQuest gets the user |
|---|---|
| Better ToDo card (websocket `better_todo/*`) | Wraps the registered WS handlers and stores `connection.user` in a `contextvar` for the call |
| `todo.*` entity (widget, voice, HA To-do panel) | `context.user_id` of the service call / state change |
| HomeQuest notification buttons | `mobile_app_notification_action` event context → user |
| Automations, schedules | `system` |
| Unknown | `null`, shown as "someone" |

The watcher compares task snapshots before and after each change (and on a 60 s safety tick) to
produce the change **type** and **diff**. This also catches edits and deletes, for which Better ToDo
fires no events.

Upstream: open a PR to Better ToDo that fires `better_todo_item_updated / _deleted / _uncompleted /
_skipped / _subtask_toggled` with `user_id` and passes the context in `todo.py`. When a Better ToDo
version that includes it is detected, HomeQuest prefers those events and turns off its WS wrapping.

### 3.3 Storage
- `.storage/homequest.history`: ring buffer of change entries, retention configurable
  (default 90 days, max 10 000 entries).
- `.storage/homequest.points`: append-only points ledger (awards, revocations, manual adjustments).
  Totals are derived from it, never stored as the only source of truth.
- `.storage/homequest.state`: snoozes, mirror links (copy id ↔ source id), rota state, report
  bookkeeping. **Snoozes survive restarts.**

---

## 4. Data model

### 4.1 History entry
```json
{
  "id": "01J…",                 // ULID
  "ts": "2026-11-28T19:02:11+00:00",
  "user_id": "5d3b…", "person": "person.marinos", "actor": "Marinos",   // nullable
  "source": "card | entity | notification | automation | homequest | unknown",
  "action": "created | updated | completed | uncompleted | skipped | deleted | assigned | subtask_done | subtask_undone",
  "task_id": "78459a…", "title": "Hoovering",
  "list_id": "3cd0…", "list": "Shared Chores", "list_kind": "shared | personal",
  "changes": { "due_date": ["2026-11-28", "2026-11-29"], "assigned_to": [["person.marinos"], ["person.lauren_taylor"]] },
  "points": 10                   // set when the action moved points
}
```
Changes made by HomeQuest itself (mirror copies, rota swaps) are recorded with `source: homequest`
and hidden from the History card by default (there's a toggle to show them).

### 4.2 Points ledger entry
```json
{ "id": "01J…", "ts": "…", "person": "person.lauren_taylor", "delta": 10,
  "reason": "completed | revoked | adjusted | bonus", "task_id": "…", "title": "…",
  "history_id": "01J…", "by": "person.marinos" }
```

---

## 5. Points rules

- **Who gets the points: the assignee(s)** (the user's decision).
  - With several assignees, each assignee gets the full points.
  - If the task is unassigned, the person who completed it gets the points. If that's unknown, nobody does,
    and the history shows "unclaimed".
  - If someone other than the assignee completes it, the history entry says "*X completed it for Y*" and
    the points still go to Y.
- **How many:** a default per list type (settings), overridden per task by a `+N` tag
  (e.g. `+20`) or the points field in the task dialog (§10).
- **Unticked:** the matching award is revoked (a ledger entry with a negative delta). Unticking and then
  re-ticking within the same occurrence never double-awards.
- **Copies on personal lists** never award points themselves. Completing a copy completes the source,
  and the source awards.
- **Skipped** occurrences award nothing.
- **Streak:** consecutive days with ≥1 completed task per person, in HA's time zone. Best streak is kept.
- **Levels:** thresholds on all-time points, with emoji badges (configurable list, default
  `💪 😝 ⭐ 🔥 💥 👑 🏆`).
- **Week:** Monday 00:00 to Sunday 23:59 local time.

## 6. Weekly report

- Sent Sunday 19:00 by default (day and time configurable) to every linked phone, and also kept as a
  persistent notification.
- Contents: per person, points this week, tasks done, streak, and change vs last week. The winner gets 🏆,
  and the most-done chore is listed. Tapping it opens the Tasks dashboard.
- Also available as the service `homequest.send_weekly_report` (with a `dry_run` option that returns the text).

---

## 7. Reminders (ported from the YAML scripts)

Same behaviour as today, built into the add-on:

| Task | Reminder |
|---|---|
| Date + time | `due − first reminder offset` (default 60 min) |
| Date only | at **Remind at** time (default 18:00) on the day |
| Overdue | daily at Remind at time until done |
| Weekly period task | Sat + Sun at Remind at time if still open |
| Monthly period task | last 3 days at Remind at time if still open |
| No date | never |

- One notification per task (`tag: homequest-<task_id>`), with **✅ Done** and **⏰ Snooze N**. Tapping it opens
  the Tasks view (configurable path).
- Recipients: the assignees. Unassigned tasks go to the owner of a personal list, or to everyone for a shared list.
- When a task is completed anywhere, its notification is cleared on every phone.
- Copies on personal lists are never notified.
- An optional **quiet hours** window (new). Reminders that fall inside it are held until it ends.

## 8. Rota (ported)

- A task joins the rota with the tag `daily-rota` / `weekly-rota` / `monthly-rota`. Later, also via a
  rota field in the task dialog.
- Hand-over at the configured time (default 07:30): daily every day, weekly on Mondays, monthly on the 1st.
  The pool is everyone linked in HomeQuest.
- A push to the new person: "🔄 You're on *X* this week". Recorded in history as `assigned`, with source `homequest`.
- Never rotates copies on personal lists, and never fights Better ToDo's own per-completion **Rotate**.
  If both are set, HomeQuest's rota is skipped and a Repair issue explains why.

## 9. Personal-list copies (ported, now with full detail)

- A switch turns this on. Shared lists are the lists marked *shared* in HomeQuest settings
  (default: lists whose name starts with "Shared").
- An assigned task that is currently actionable (`open / due / overdue / period_open`) gets a copy on each
  assignee's personal list.
- The copy matches **everything except the assignee**: title, due date and time, reminders, tags (+`shared`),
  priority, notes, location, visible-from, type, schedule and the 🔁 badge, and **subtasks in both
  directions** (tick a subtask on either side and it's ticked on both).
- The link is stored in `homequest.state` (no `src:` marker in the notes any more).
- Ticking the copy completes the source. Reassigning moves the copy. When the source is done or not yet
  due, the copy is removed. Switching the feature off removes all copies.

## 10. Task dialog additions (frontend)

Served by the integration (`add_extra_js_url`), replacing today's `data:` resource:
- Reminders hidden until a due date is set. Removing the date clears the reminders. A yellow note when there's a
  date but no time.
- A **Points** field (number, defaults to the list default) that writes the `+N` tag.
- It checks Better ToDo's dialog API at load time and turns itself off with a console warning if the API has changed.

---

## 11. Entities

| Entity | Purpose |
|---|---|
| `sensor.homequest_<person>_points` | Spendable / all-time points. Attributes: week, month, streak, best_streak, level, tasks_week |
| `sensor.homequest_leaderboard` | State = this week's leader. Attribute `ranking` for week / month / all |
| `sensor.homequest_last_change` | Latest history entry (for automations) |
| `switch.homequest_reminders` | Pause or resume reminders |
| `switch.homequest_rota` | Pause or resume the rota hand-over |
| `switch.homequest_mirror` | Personal-list copies on or off |
| `select.homequest_remind_at` | Daily reminder time (30-min steps) |
| `number.homequest_snooze_minutes` | Snooze length (15–240) |

## 12. Services

`homequest.adjust_points` (person, delta, reason) · `homequest.send_weekly_report` (dry_run) ·
`homequest.run_reminders` (at, dry_run) · `homequest.rotate_now` (cadence) · `homequest.sync_mirror` ·
`homequest.get_history` (person, list_kind, list, action, since, limit; returns a response) ·
`homequest.purge_history` (before).

## 13. Events

`homequest_change` (every history entry) · `homequest_points` (every ledger entry) ·
`homequest_level_up` · `homequest_weekly_report`.

## 14. WebSocket API (for the cards)

`homequest/history/list` (filters + paging) · `homequest/history/subscribe` ·
`homequest/points/summary` (period) · `homequest/config/get|set`.

## 15. Cards (served by the integration)

- `custom:homequest-history-card`: a timeline grouped by day, with filter chips **Person** (All / each person)
  and **List** (All / Shared / Personal / each list), an action filter, and a "show automatic changes" toggle.
  Each entry looks like: "🧹 **Lauren** completed **Hoovering** on Shared Chores · +10 · 19:02".
- `custom:homequest-leaderboard-card`: podium plus a list, period tabs (week / month / all), streaks, levels,
  progress to the next level.
- `custom:homequest-settings-card`: the current Reminder settings panel (tiles + collapsible "How it works"),
  driven by HomeQuest's entities.

## 16. Configuration

- **Config flow:** confirms Better ToDo is installed, then links each HA person to a notify service
  (phone), with auto-suggestions from `mobile_app` devices whose tracker belongs to that person.
- **Options:** shared vs personal lists (and the owner of each personal list); points defaults; weekly
  report day and time; reminder rules (default lead, weekend reminder for weekly tasks, quiet hours);
  rota time; history retention; dashboard path for notification taps.

---

## 17. Moving off the current YAML setup

When HomeQuest is installed, a Repair issue offers to take over. Taking over:
1. Copies the current settings (`input_select.task_reminder_time`, `input_number.task_snooze_minutes`,
   the switch states, phone mapping) into HomeQuest options.
2. Converts the mirror copies' `src:` notes into stored links.
3. Turns off, and after confirmation deletes, `script.task_*`, `script.chore_rota_hand_over`,
   `automation.tasks_*`, `automation.chore_rota_nightly_check`, `input_boolean.mirror_to_personal_lists`,
   the `input_select` / `input_number` helpers and the `data:` Lovelace resource.
4. Swaps the dashboard's settings section for `homequest-settings-card`.

The old setup keeps working until this is confirmed.

---

## 18. Milestones

| Version | Scope | Done when |
|---|---|---|
| **0.1 History + points** | Repo, CI, config flow, Better ToDo access, user capture, watcher, history store, points ledger and rules, person sensors, `get_history` / `adjust_points`, history card | On Marinos' HA: every action type from card, widget, voice and notification appears in History with the right person and list. Points go to the assignee and come back off when unticked. Unit tests pass. |
| 0.2 Leaderboard + report | Leaderboard sensor and card, streaks, levels, weekly report | Sunday report arrives on both phones with correct numbers. Dry run matches the card. |
| 0.3 Take over the YAML | Reminders, rota and mirror engines, settings entities and card, task-dialog module, the migration in §17 | All YAML removed. Same behaviour as before plus subtasks and recurrence in copies. Snoozes survive a restart. |
| 0.4 Publish | Translations (en), docs, brand icons, release zip, public repo, HACS default PR, Better ToDo upstream PR | `hacs/action` and `hassfest` green, installable from Marketplace. |

## 19. Repository layout

```
homequest/
├─ custom_components/homequest/
│  ├─ __init__.py  manifest.json  config_flow.py  const.py
│  ├─ bettertodo.py      # manager access, WS wrapping, snapshots
│  ├─ watcher.py         # diff → history entries
│  ├─ store.py           # history / points / state stores
│  ├─ points.py  report.py  reminders.py  rota.py  mirror.py
│  ├─ sensor.py  switch.py  select.py  number.py
│  ├─ websocket.py  services.py  services.yaml  repairs.py
│  ├─ translations/en.json
│  └─ frontend/homequest-cards.js   # built bundle, served by the integration
├─ frontend/             # card sources (Lit + TypeScript, built with Rollup)
├─ tests/                # pytest-homeassistant-custom-component
├─ hacs.json  README.md  SPEC.md  LICENSE
└─ .github/workflows/    # hassfest, hacs, pytest, release
```

## 20. Testing

- Unit tests: points rules (assignee, multiple assignees, unassigned, completed by someone else, untick and re-tick,
  skip, copies), history diffing for each action, week boundaries and DST, reminder schedule table (§7),
  rota rotation order, mirror sync matching every field, and that a second sync changes nothing.
- Integration tests with a fake Better ToDo manager.
- A manual checklist on the real HA for each milestone (card, widget, voice, notification buttons, two users).

## 21. Risks

| Risk | Mitigation |
|---|---|
| Better ToDo internals change (manager, WS handlers, dialog code) | Check versions at setup, Repair issue, fall back to services; upstream PR so we stop depending on internals |
| Wrapping WS handlers breaks Better ToDo | Wrapper only reads `connection.user` and calls through. If it throws, unwrap and log |
| Points disputes after edits | Ledger is append-only, plus `adjust_points` with reason, and history shows every change |
| History growth | Retention limit and purge service |

## 22. Open questions

1. With several assignees, should each get full points (current spec) or should they split them?
2. Should rewards (spend points on treats, like family-task-card) be in scope, and if so, from which version?
3. Which list types get which default points (e.g. Shopping 5, Chores 10, personal 0)?
4. Weekly report day and time: Sunday 19:00 OK?
