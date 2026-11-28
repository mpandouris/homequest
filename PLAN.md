# HomeQuest: build plan

How we get from nothing to a published HomeQuest without breaking anyone's Home Assistant, Better ToDo
or phone. What gets built is in [SPEC.md](SPEC.md). This file covers the **order**, the **checks**
and the **compatibility rules** every change must follow.

---

## 1. Compatibility contract

These are promises. CI enforces them, and a release that breaks one is a bug.

| Area | We support | How we keep it |
|---|---|---|
| **Home Assistant** | **2025.8.0** (Better ToDo's minimum) → current stable → dev | `hacs.json` `"homeassistant": "2025.8.0"`. CI runs tests on the minimum, stable and dev. We use only public HA APIs available in 2025.8. Anything newer goes behind a version check with a fallback. |
| **Python** | 3.13 (HA 2025.8–2025.12) and 3.14 (HA 2026.x) | CI on both. No 3.14-only syntax. `from __future__ import annotations` everywhere. |
| **Install method** | HA built-in **Marketplace** (2026.11+) **and** classic **HACS** (older HA) | One repo layout that both accept. `hacs.json` + GitHub release zip. Validated by `hacs/action` and `hassfest`. |
| **Better ToDo** | **1.2.0** and later 1.x | All Better ToDo access goes through one adapter (`bettertodo.py`) that checks the version and features at setup. Unknown version: keep going with features turned off and show a Repair issue. Never crash. Never write to Better ToDo's storage directly, only through its manager methods and services. A nightly CI job runs against Better ToDo's latest release. |
| **HA install types** | OS, Supervised, Container, Core | No add-on/Supervisor APIs. No extra system packages. No Python requirements unless unavoidable (pure-Python, pinned). |
| **Hardware** | Raspberry Pi / HA Green / x86 | No polling heavier than a 60 s safety check. Work is driven by events. History writes are batched (Store `async_delay_save`). |
| **Frontend** | HA frontend of each supported core version. Evergreen browsers, Android WebView, iOS WKWebView | Cards bundle their own Lit (no reliance on HA's internal elements). CSS uses HA theme variables only, with fallbacks for anything newer than 2023 (e.g. `color-mix`). Works in **sections** and **masonry** views, light and dark. Card editors use HA's public `ha-form`. |
| **Better ToDo dialog add-on** | Better ToDo card 1.2.x | Checks for `_wireTaskDialog` / `_dialog.draft` at load. If anything is missing it turns itself off with a console warning and the dialog works as stock. Removed once Better ToDo has a supported way to extend the dialog (asked for in the upstream PR). |
| **Phones** | HA Companion **Android and iOS** | Notifications send both `clickAction` (Android) and `url` (iOS). `tag` is used for replace and clear on both. Actions use `action` and `title` only (the subset common to both). Tested on Android (both of us) and the iOS simulator / docs. |
| **Users and people** | 1…n people, a person without a phone, people added or removed later | Person ↔ phone mapping lives in options. Missing phone: skipped quietly. Removed person: history kept and shown as the stored name. |
| **Time** | Any HA time zone, DST changes, 12/24 h | All times are aware datetimes in HA's time zone (`dt_util`). Week start is an option (default Monday). Tests cover the DST weekends. |
| **Language** | English at launch, translatable | Every string is in `translations/en.json`. No hard-coded UI text in Python. Cards read HA's language for date formats. |
| **Our own data** | Every earlier HomeQuest version | Storage files have `version` / `minor_version` with migrations (`Store` migrate func). Config entry `VERSION` / `MINOR_VERSION` with `async_migrate_entry`. Each release's tests load the previous release's fixture files. Downgrades are not supported but don't corrupt data (unknown fields kept). |
| **Existing YAML setup** | Runs alongside until the user confirms the takeover | Both running together must not double-notify. HomeQuest stays passive (history and points only) until the takeover is confirmed. |
| **Uninstall** | Clean | Removing the integration leaves Better ToDo untouched. Its own `.storage/homequest.*` files are deleted only if the user agrees in the removal dialog. History export (JSON) is available before that. |

**Versioning:** SemVer. `0.x` while in development. From `1.0` on, breaking changes (removed entities,
services or options) only in a major version, announced one minor release earlier through a Repair issue.

---

## 2. Phases

Every phase ends with: all tests passing on both Python versions and both HA versions, installed on
Marinos' HA, the manual checklist done, and a tagged release.

### Phase 0: groundwork (≈1 session)
1. Private GitHub repo `homequest` (your account) with the description and topics we agreed. Licence MIT.
2. Read-only copy of Better ToDo 1.2.0 in `../ha-better-todo` (reference only, never installed from there).
3. Skeleton: `manifest.json` (domain, version 0.0.1, `dependencies: ["better_todo"]`,
   `after_dependencies: ["mobile_app"]`, `iot_class: calculated`, `integration_type: service`),
   `hacs.json`, empty config flow, `translations/en.json`.
4. Tooling: `ruff` + `mypy` (HA settings), `pytest-homeassistant-custom-component` pinned per HA
   version, `pre-commit`.
5. CI (GitHub Actions): `hassfest`, `hacs/action`, lint, tests in a matrix of
   {HA 2025.8 + py3.13, HA stable + py3.14, HA dev + py3.14 (allowed to fail, alerts us)}, and a nightly run against Better ToDo's latest release.
6. **Getting it onto your HA (needs your choice):**
   - **A. Samba share add-on** (recommended): you install it and set a password. I copy
     `custom_components/homequest` over `\\192.168.0.35\config` with a script (`make deploy`), then restart HA.
   - **B. Studio Code Server terminal:** `git pull` from the private repo with a read-only deploy key.
   - **C. Wait until the repo is public** and use Marketplace "Add from link" (only at Phase 4).
7. Fake Better ToDo manager for tests, built from the reference copy's data shapes (lists, tasks, subtasks,
   schedules, period tasks).

**Done when:** an empty HomeQuest installs on your HA through the config flow, and CI is green on the whole matrix.

### Phase 1: v0.1 history + points
| # | Work | Compatibility notes |
|---|---|---|
| 1.1 | `bettertodo.py` adapter: find the manager, read lists and tasks, check version and features, fall back to `better_todo.get_tasks` | Version table in code. Unknown version: Repair issue, reduced mode |
| 1.2 | Find out who made each change: wrap `better_todo/*` WS handlers (contextvar), read `context.user_id` from `todo.*` service calls, map notification-action users | Wrapper only adds behaviour. If wrapping fails, log once and continue without it |
| 1.3 | Watcher: snapshot before and after each change plus a 60 s safety check, then diff into history entries (all 9 actions in SPEC §4.1) | Diff ignores unknown fields, so newer Better ToDo fields don't cause spurious "updated" entries |
| 1.4 | Stores: `homequest.history` (retention), `homequest.points` (append-only), `homequest.state` | `version: 1`, migration hooks in place from day 1 |
| 1.5 | Points rules (SPEC §5, **to the assignee**), revoke on untick, `+N` tag | Pure functions, unit-tested without HA |
| 1.6 | Entities: `sensor.homequest_<person>_points`, `sensor.homequest_last_change` | Stable `unique_id`s (person entity id + key) so renames never create duplicates |
| 1.7 | Services: `get_history` (response), `adjust_points`, `purge_history` | `services.yaml` + translations. Response-only services need HA ≥ 2023.7 (fine) |
| 1.8 | WS API `homequest/history/list|subscribe` + **History card** (person and list filter chips) | Card works in sections and masonry, phone width, light and dark |
| 1.9 | Options: people ↔ phones, shared vs personal lists, points defaults, retention | Defaults read from the current setup when it's found |

**Manual checklist:** add, edit, tick, untick, skip, delete, reassign and tick a subtask from the **card**, **phone widget**,
**voice/Assist**, **HA To-do panel** and a **notification button**, as **both users**. Each one appears
once with the right person, list and points.

### Phase 2: v0.2 leaderboard + weekly report
- Leaderboard sensor and **Leaderboard card** (week / month / all, streaks, levels).
- Streaks and levels, with a `homequest_level_up` event.
- Weekly report (push + persistent notification + `send_weekly_report` with `dry_run`).
- Compatibility: week boundaries follow the week-start option and the time zone, with DST tests. The report text
  comes from translations.

### Phase 3: v0.3 move the YAML setup into the add-on
- Reminders, rota and mirror engines (SPEC §7–9), with snoozes saved to storage.
- Entities replacing the helpers (`switch`, `select`, `number`) and the **Settings card**.
- Task-dialog module served by the integration (`add_extra_js_url`), with its feature checks.
- **Takeover via a Repair flow (SPEC §17):** copy the settings, convert the `src:` links, turn off and
  then delete the YAML scripts, automations and helpers, remove the `data:` resource, update the dashboard.
- Compatibility: until the takeover, HomeQuest's engines stay **off**, so nothing is notified twice. After it,
  the old entity ids stay available for one release as aliases where possible (or a Repair lists what changed).

### Phase 4: v0.4 → 1.0 publish
- English docs (README, screenshots), brand icon, CHANGELOG.
- Release workflow: tag, then a zip asset (`homequest.zip`) and a GitHub release.
- Make the repo **public** (you). Install through Marketplace "Add from link" on your HA as the final check.
- PR to `hacs/default` (you send it). PR to Better ToDo for attributed events and a dialog extension point (you send it).
- When the Better ToDo PR ships: HomeQuest prefers the official events and turns off its WS wrapping for
  that version and newer.

---

## 3. Test matrix

| | HA 2025.8 / py3.13 | HA stable / py3.14 | HA dev / py3.14 |
|---|---|---|---|
| Unit (rules, diff, schedules, DST) | ✅ required | ✅ required | ⚠️ alert |
| Integration (fake Better ToDo) | ✅ required | ✅ required | ⚠️ alert |
| Against Better ToDo latest | — | 🌙 nightly | — |
| hassfest + HACS validation | ✅ required | ✅ required | — |
| Storage migration fixtures (all earlier versions) | ✅ required | ✅ required | — |
| Manual on your HA (Android ×2) | per phase | | |
| iOS notification payload (snapshot test + docs) | ✅ | | |

## 4. Release checklist (every version)
1. CHANGELOG entry (with any **breaking** or **migration** notes at the top).
2. `manifest.json` version bumped. `hacs.json` minimum HA checked.
3. CI green on the whole matrix.
4. Installed over the previous version on your HA. Restart. History and points still intact.
5. Tag and publish the release (zip asset).

## 5. Decisions needed before Phase 0
1. How to deploy to your HA while the repo is private: **A Samba** (recommended) / B Studio Code Server / C wait until public.
2. OK to create the **private repo on your GitHub account** now (I'll use `gh`; you'll be asked to approve)?
3. Open questions from SPEC §22 (points split, rewards, default points, report time). These can wait until Phase 1.5 / Phase 2.
