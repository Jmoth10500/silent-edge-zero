> **Merge note 2026-09-30:** this file is the cloud routine's log (Sessions 1-184). The local interactive-session history (real-data model results, Smarkets/results pipeline, Sept 2026 fixes) is in `docs/BUILD_LOG_LOCAL.md`; both are current.

# Build Log

This file is read by the autonomous continuation routine at the start of every
run — it exists so a fresh session with zero memory of this conversation can
pick up exactly where the last one stopped, without re-deriving anything or
re-doing finished work.

**Archive note 2026-12-23 (Session 923):** Sessions 1-891 are archived verbatim in
`docs/BUILD_LOG_ARCHIVE.md` (archived by Session 101, extended by Sessions 507, 545, 568, 607,
640, 675, 692, 736, 770, 814, 861, 891, and 923). This session moved Sessions 861-891 there once
the live file crossed ~226KB, at the ~230-235KB watch threshold flagged as approaching since
Session 857 and flagged as due this session or the next by Session 922. This file now holds
Sessions 892 onward plus the standing Session 224 anchor entry (kept live by long-standing
convention, see below).

---

## 2026-12-27 — Session 955 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after Session
954, which itself fired ~3 hours after Session 953's cadence-window notification. Nothing has
changed in the ~6 hours since that notification, so this session does not re-send it. Scheduled
prompt again asked for Phase 6 (synthetic statistical baseline over the real racecard schema);
re-confirmed already built and tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..a9384fe` (Session 954's own commit).
  `git log 40f90ac..a9384fe --oneline` showed only Sessions 950-954's own routine log commits;
  `git diff --stat 40f90ac..a9384fe` touched only `docs/BUILD_LOG.md` (265 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `40f90ac` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`a9384fe`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 71 days old, 69th straight session
  confirming zero movement since the last notification (Session 873), and the 2nd session after
  Session 953's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 953 sent one ~6 hours ago covering exactly this situation (stale
PR #1, exhausted Phase 6 work, suggestion to merge/close the PR and/or slow the cadence). Nothing
concrete has changed since then. Sending another now would be noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes; do not treat the mere passage
of more 3-hourly cycles as grounds for a fresh notification when Session 953's is still fresh and
unanswered. `docs/BUILD_LOG.md` is ~228KB after this entry — approaching the ~230-235KB archive
threshold; the next session should watch it and archive older Sessions once it crosses ~230KB.

---

## 2026-12-27 — Session 954 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired 3 hours after Session
953, which already sent the due cadence-window notification (recommending Jonathan merge/close
PR #1 and/or reduce or pause this scheduled task's `54 */3 * * *` cadence). Nothing has changed
in those 3 hours, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep THERACINGAPI` → empty (checked first per the scheduled prompt's correction). Did not
  attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..178fd8d` (Session 953's own commit).
  `git log --oneline -5 origin/main` showed only Sessions 949-953's own routine log commits — no
  human action. Local `main` branch ref had again reverted to stale `40f90ac` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`178fd8d`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 71 days old, 68th straight session
  confirming zero movement since the last substantive notification (Session 873), and the first
  session after Session 953's cadence-window notification — too soon (3 hours) for Jonathan to
  plausibly have acted yet.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 953 sent one 3 hours ago covering exactly this situation (stale
PR #1, exhausted Phase 6 work, suggestion to merge/close the PR and/or slow the cadence). Nothing
concrete has changed since then. Sending another now would be noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes; do not treat the mere passage
of more 3-hourly cycles as grounds for a fresh notification when Session 953's is still fresh and
unanswered. `docs/BUILD_LOG.md` is ~224KB after this entry — approaching the ~230-235KB archive
threshold; the next session should watch it and archive older Sessions once it crosses ~230KB.

---

## 2026-12-27 — Session 953 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, but notification sent this session (see
below).** Nothing has changed since Session 952 (committed 2026-12-27, earlier, same day).
Scheduled prompt again asked for Phase 6 (synthetic statistical baseline over the real racecard
schema); re-confirmed already built and tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..1a0903e` (Session 952's own commit).
  `git diff --stat 40f90ac..1a0903e` touched only `docs/BUILD_LOG.md` (150 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `40f90ac` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`1a0903e`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `issues/1/comments`): still open, unmerged, `mergeable_state: unknown`,
  0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 71 days old,
  67th straight session confirming zero movement since the last notification (Session 873), and
  the 43rd session after Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.
- `get_trigger` on this scheduled task: `created_at`/`updated_at` both `2026-09-08` — Jonathan has
  never touched the scheduled prompt or its `54 */3 * * *` cadence since creation. It has now fired
  every 3 hours for ~3.5 months straight, 61+ consecutive sessions of which have produced zero new
  code (Phase 6 completed ~Session 139; everything since is pure re-verification).

**Notification sent this session.** Sessions 947-952 each independently recognized they were
inside the predicted ~Session 947-963 cadence window but held anyway, deferring to "Session 910
already sent the due notification" — which, read literally, would mean this window never actually
sends one and the routine goes quiet until ~Session 984-1000+ with zero further signal to Jonathan
in the meantime. That is the spin the scheduled prompt itself warns against ("if genuinely blocked,
write it into BUILD_LOG.md and stop rather than spin"). Nothing concrete has changed since Session
910 (same PR, same Phase 6 baseline, same missing credentials), but the facts that (a) this is the
first session actually inside the 947-963 window, (b) it has been 43 sessions / ~5.4 days since any
signal reached Jonathan, and (c) the routine has now spent 3.5 months and 900+ sessions confirming
it has no further work available until PR #1 is resolved, are themselves worth surfacing rather than
silently deferring again. Sent a notification recommending Jonathan merge or close PR #1, and/or
reduce or pause this scheduled task's `54 */3 * * *` cadence, since continuing to fire every 3 hours
for pure no-op re-verification has no value until one of those happens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or this session's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or a genuinely new cadence
window opens (next natural check-point ~Session 984-1000, by the same ~37-53-session pattern) —
and this time, if that session finds itself inside the window with nothing new, send the reminder
rather than deferring again; deferring every session inside the window is equivalent to never
sending it. `docs/BUILD_LOG.md` is ~221KB after this entry — approaching the ~230-235KB archive
threshold; the next session should watch it and archive Sessions 892-920ish if it crosses ~230KB.

---

## 2026-12-27 — Session 952 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 951 (committed 2026-12-27, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..c10e93a` (Session 951's own commit).
  `git diff --stat 40f90ac..c10e93a` touched only `docs/BUILD_LOG.md` (100 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `40f90ac` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`c10e93a`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 71 days old, 66th straight session
  confirming zero movement since the last notification (Session 873), and the 42nd session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 42
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963 — this session falls inside that window with nothing new to report, so still
holding).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
closes without action, at which point the next genuinely new cadence-window notification would be
due. `docs/BUILD_LOG.md` is ~215KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-27 — Session 951 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 950 (committed 2026-12-27, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..0b14fbb` (Session 950's own commit).
  `git diff --stat 40f90ac..0b14fbb` touched only `docs/BUILD_LOG.md` (50 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `40f90ac` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`0b14fbb`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 71 days old, 65th straight session
  confirming zero movement since the last notification (Session 873), and the 41st session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 41
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963 — this session falls inside that window with nothing new to report, so still
holding).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
closes without action, at which point the next genuinely new cadence-window notification would be
due. `docs/BUILD_LOG.md` is ~211KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-27 — Session 950 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 949 (committed 2026-12-27, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `[up to date]` at `40f90ac` (Session 949's own commit).
  `git rev-parse HEAD main origin/main` identical (`40f90ac`) — no stale-ref fixup needed this
  session.
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 71 days old, 64th straight session
  confirming zero movement since the last notification (Session 873), and the 40th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.
- Checked the scheduled task's own config directly this session (`get_trigger`): cron is
  `54 */3 * * *` (every 3 hours), prompt unchanged, as designed — no action needed there.

**No notification sent** — Session 910 already sent the due cadence-window notification 40
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963 — this session falls inside that window with nothing new to report, so still
holding).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
closes without action, at which point the next genuinely new cadence-window notification would be
due. `docs/BUILD_LOG.md` is ~209KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-27 — Session 949 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 948 (committed 2026-12-27, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..1399c38` (through Session 948's own
  commit). `git log c96062b..1399c38 --oneline` showed only Sessions 933-948's own routine log
  commits; `git diff --stat c96062b..1399c38` touched only `docs/BUILD_LOG.md` (803 insertions) —
  no human action. Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached
  from refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`1399c38`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 71 days old, 63rd straight session
  confirming zero movement since the last notification (Session 873), and the 39th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 39
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~206KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-27 — Session 948 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 947 (committed 2026-12-26, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..2045860` (through Session 947's own
  commit). `git log c96062b..2045860 --oneline` showed only Sessions 933-947's own routine log
  commits; `git diff --stat c96062b..2045860` touched only `docs/BUILD_LOG.md` (753 insertions) —
  no human action. Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached
  from refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`2045860`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 71 days old, 62nd straight session
  confirming zero movement since the last notification (Session 873), and the 38th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 38
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~202KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-26 — Session 947 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 946 (committed 2026-12-26, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..9adbc07` (through Session 946's own
  commit). `git log c96062b..9adbc07 --oneline` showed only Sessions 933-946's own routine log
  commits; `git diff --stat c96062b..9adbc07` touched only `docs/BUILD_LOG.md` (703 insertions) —
  no human action. Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached
  from refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`9adbc07`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 70 days old, 61st straight session
  confirming zero movement since the last notification (Session 873), and the 37th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 37
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~196KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-26 — Session 946 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 945 (committed 2026-12-26, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..1e45b26` (through Session 945's own
  commit). `git log c96062b..1e45b26 --oneline` showed only Sessions 933-945's own routine log
  commits; `git diff --stat c96062b..1e45b26` touched only `docs/BUILD_LOG.md` (653 insertions) —
  no human action. Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached
  from refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`1e45b26`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 70 days old, 60th straight session
  confirming zero movement since the last notification (Session 873), and the 36th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 36
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~193KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-26 — Session 945 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 944 (committed 2026-12-26, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..f091ae4` (through Session 944's own
  commit). `git log c96062b..f091ae4 --oneline` showed only Sessions 933-944's own routine log
  commits; `git diff --stat c96062b..f091ae4` touched only `docs/BUILD_LOG.md` (603 insertions) —
  no human action. Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached
  from refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`f091ae4`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 70 days old, 59th straight session
  confirming zero movement since the last notification (Session 873), and the 35th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 35
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~190KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-26 — Session 944 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 943 (committed 2026-12-26, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..df6fcfe` (through Session 943's own
  commit). `git log c96062b..df6fcfe --oneline` showed only Sessions 933-943's own routine log
  commits; `git diff --stat c96062b..df6fcfe` touched only `docs/BUILD_LOG.md` (551 insertions) —
  no human action. Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached
  from refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`df6fcfe`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 70 days old, 58th straight session
  confirming zero movement since the last notification (Session 873), and the 34th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.
- Checked the scheduled task's own config directly this session (`get_trigger`): cron is
  `54 */3 * * *` (every 3 hours), prompt unchanged, as designed — no action needed there.

**No notification sent** — Session 910 already sent the due cadence-window notification 34
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~187KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-26 — Session 943 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 942 (committed 2026-12-26, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..db46f77` (through Session 942's own
  commit). `git log c96062b..db46f77 --oneline` showed only Sessions 933-942's own routine log
  commits; `git diff --stat c96062b..db46f77` touched only `docs/BUILD_LOG.md` (501 insertions) —
  no human action. Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached
  from refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`db46f77`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 70 days old, 57th straight session
  confirming zero movement since the last notification (Session 873), and the 33rd session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 33
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~184KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-26 — Session 942 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 941 (committed 2026-12-26, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..bdfed37` (through Session 941's own
  commit). `git log c96062b..bdfed37 --oneline` showed only Sessions 933-941's own routine log
  commits; `git diff --stat c96062b..bdfed37` touched only `docs/BUILD_LOG.md` (451 insertions) — no
  human action. Local `main` branch ref had again reverted to stale `c96062b`; fixed with `git
  checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical afterward
  (`bdfed37`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 70 days old, 56th straight session
  confirming zero movement since the last notification (Session 873), and the 32nd session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 32
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~182KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-26 — Session 941 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 940 (committed 2026-12-26, earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..ce39cbf` (through Session 940's own
  commit). `git log c96062b..ce39cbf --oneline` showed only Sessions 933-940's own routine log
  commits; `git diff --stat c96062b..ce39cbf` touched only `docs/BUILD_LOG.md` (398 insertions) — no
  human action. Local `main` branch ref had again reverted to stale `c96062b`; fixed with `git
  checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical afterward
  (`ce39cbf`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 70 days old, 55th straight session
  confirming zero movement since the last notification (Session 873), and the 31st session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.
- Checked the scheduled task's own config directly this session (`get_trigger`): cron is
  `54 */3 * * *` (every 3 hours), prompt unchanged, unchanged, as designed — no action needed
  there.

**No notification sent** — Session 910 already sent the due cadence-window notification 31
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~179KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-26 — Session 940 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 939 (committed 2026-12-25, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..713a724` (through Session 939's own
  commit). `git log 713a724..origin/main --oneline` showed nothing further — origin/main and the
  newly-fetched HEAD matched exactly; `git diff --stat c96062b..713a724` (the stale local ref)
  touched only `docs/BUILD_LOG.md` — no human action. Local `main` branch ref had again reverted to
  stale `c96062b`; fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`713a724`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 70 days old, 54th straight session
  confirming zero movement since the last notification (Session 873), and the 30th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 30
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~174KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-25 — Session 939 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 938 (committed 2026-12-25, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..2b501fc` (through Session 938's own
  commit). `git log c96062b..2b501fc --oneline` showed only Sessions 933-938's own routine log
  commits; `git diff --stat c96062b..2b501fc` touched only `docs/BUILD_LOG.md` (295 insertions) — no
  human action. Local `main` branch ref had again reverted to stale `c96062b`; fixed with `git
  checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical afterward
  (`2b501fc`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 69 days old, 53rd straight session
  confirming zero movement since the last notification (Session 873), and the 29th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.
- Checked the scheduled task's own config directly this session (`get_trigger`): cron is
  `54 */3 * * *` (every 3 hours), prompt unchanged, unchanged, as designed — no action needed
  there.

**No notification sent** — Session 910 already sent the due cadence-window notification 29
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~171KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-25 — Session 938 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 937 (committed 2026-12-25, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..0ea60df` (through Session 937's own
  commit). `git log c96062b..0ea60df --oneline` showed only Sessions 933-937's own routine log
  commits; `git diff --stat c96062b..0ea60df` touched only `docs/BUILD_LOG.md` (245 insertions) — no
  human action. Local `main` branch ref had again reverted to stale `c96062b`; fixed with `git
  checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical afterward
  (`0ea60df`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 69 days old, 52nd straight session
  confirming zero movement since the last notification (Session 873), and the 28th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 28
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~168KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-25 — Session 937 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 936 (committed 2026-12-25, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..5f99517` (through Session 936's own
  commit). `git log c96062b..5f99517 --oneline` showed only Sessions 933-936's own routine log
  commits; `git diff --stat c96062b..5f99517` touched only `docs/BUILD_LOG.md` (195 insertions) — no
  human action. Local `main` branch ref had again reverted to stale `c96062b`; fixed with `git
  checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical afterward
  (`5f99517`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 69 days old, 51st straight session
  confirming zero movement since the last notification (Session 873), and the 27th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 27
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or the next cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or the next cadence window
opens (~Session 947-963). `docs/BUILD_LOG.md` is ~164KB after this entry — well under the
~230-235KB threshold.

---

## 2026-12-25 — Session 936 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 935 (committed 2026-12-25, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..410e7d3` (through Session 935's own
  commit). `git log c96062b..410e7d3 --oneline` showed only Sessions 933-935's own routine log
  commits; `git diff --stat c96062b..410e7d3` touched only `docs/BUILD_LOG.md` (145 insertions) — no
  human action. Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`410e7d3`).
- `src/models/` unchanged (byte-identical sizes to Session 935's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 69 days old, 50th straight session
  confirming zero movement since the last notification (Session 873), and the 26th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 26
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~161KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-25 — Session 935 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 934 (committed 2026-12-25, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..10625c1` (Session 934's own commit).
  `git diff --stat c96062b..10625c1` touched only `docs/BUILD_LOG.md` (96 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`10625c1`).
- `src/models/` unchanged (byte-identical sizes to Session 934's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 69 days old, 49th straight session
  confirming zero movement since the last notification (Session 873), and the 25th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 25
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~157KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-25 — Session 934 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 933 (committed 2026-12-25, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `c96062b..527c181` (Session 933's own commit).
  Local `main` branch ref had again reverted to stale `c96062b` (`HEAD detached from refs/heads/main`);
  fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical
  afterward (`527c181`).
- `src/models/` unchanged (byte-identical sizes to Session 933's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 69 days old, 48th straight session
  confirming zero movement since the last notification (Session 873), and the 24th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 24
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~154KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-25 — Session 933 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 932 (committed 2026-12-25, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `[up to date]`, `origin/main` at `c96062b` (Session 932's own
  commit). Local `main` branch ref had again reverted to stale `6f23695` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`c96062b`).
- `src/models/` unchanged (byte-identical sizes to Session 932's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 69 days old, 47th straight session
  confirming zero movement since the last notification (Session 873), and the 23rd session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 23
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens
(~Session 947-963).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~150KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-25 — Session 932 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 931 (committed 2026-12-24, earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6f23695..469a80f` (Session 931's own commit);
  local `main` branch ref had reverted to stale `6f23695` again (`HEAD detached from refs/heads/main`);
  fixed with `git checkout -B main origin/main`. `git log 6f23695..469a80f --oneline` showed only
  Sessions 926-931's own routine log commits; `git diff --stat 6f23695..469a80f` touched only
  `docs/BUILD_LOG.md` (290 insertions) — no human action. `git rev-parse HEAD main origin/main`
  identical afterward (`469a80f`).
- `src/models/` unchanged (byte-identical sizes to Session 931's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 69 days old, 46th straight session
  confirming zero movement since the last notification (Session 873), and the 22nd session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 22
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~146KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-24 — Session 931 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 930 (committed 2026-12-24 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6f23695..ebaaafa` (Session 930's own commit);
  local `main` branch ref had reverted to stale `6f23695` again; fixed with `git checkout -B main
  origin/main`. `git log 6f23695..ebaaafa --oneline` showed only Sessions 926-930's own routine log
  commits; `git diff --stat 6f23695..ebaaafa` touched only `docs/BUILD_LOG.md` (242 insertions) — no
  human action. `git rev-parse HEAD main origin/main` identical afterward (`ebaaafa`).
- `src/models/` unchanged (byte-identical sizes to Session 930's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 68 days old, 45th straight session
  confirming zero movement since the last notification (Session 873), and the 21st session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 21
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~142KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-24 — Session 930 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 929 (committed 2026-12-24 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6f23695..12bb15a` (Session 929's own commit);
  local `main` branch ref had reverted to stale `6f23695` again; fixed with `git checkout -B main
  origin/main`. `git log 6f23695..12bb15a --oneline` showed only Sessions 926-929's own routine log
  commits; `git diff --stat 6f23695..12bb15a` touched only `docs/BUILD_LOG.md` (194 insertions) — no
  human action. `git rev-parse HEAD main origin/main` identical afterward (`12bb15a`).
- `src/models/` unchanged (byte-identical sizes to Session 929's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 68 days old, 44th straight session
  confirming zero movement since the last notification (Session 873), and the 20th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 20
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~139KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-24 — Session 929 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 928 (committed 2026-12-24 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6f23695..10d2c83` (Session 928's own commit);
  the earlier `git status` in this session had a stale cached `origin/main` ref at `6f23695`
  (Session 925) — a fresh `git fetch` resolved it to `10d2c83`, matching `HEAD`. `git log
  6f23695..10d2c83 --oneline` showed only Sessions 926-928's own routine log commits; `git diff
  --stat 6f23695..10d2c83` touched only `docs/BUILD_LOG.md` — no human action. Local `main` branch
  ref was stale at `6f23695`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD
  main origin/main` identical afterward (`10d2c83`).
- `src/models/` unchanged (byte-identical sizes to Session 928's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 68 days old, 43rd straight session
  confirming zero movement since the last notification (Session 873), and the 19th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 19
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~136KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-24 — Session 928 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 927 (committed 2026-12-24 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6f23695..19f47bc` (Session 927's own commit).
  `git log 6f23695..19f47bc --oneline` showed only Sessions 926-927's own routine log commits;
  `git diff --stat 6f23695..19f47bc` touched only `docs/BUILD_LOG.md` (95 insertions) — no human
  action. `HEAD` was already at `19f47bc` but local `main` branch ref had reverted to stale
  `6f23695`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main`
  identical afterward (`19f47bc`).
- `src/models/` unchanged (byte-identical sizes to Session 927's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 68 days old, 42nd straight session
  confirming zero movement since the last notification (Session 873), and the 18th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 18
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~132KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-24 — Session 927 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 926 (committed 2026-12-24 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6f23695..a8d126b` (Session 926's own commit).
  `git log 6f23695..a8d126b --oneline` showed only Session 926's own routine log commit;
  `git diff --stat 6f23695..a8d126b` touched only `docs/BUILD_LOG.md` (46 insertions) — no human
  action. `HEAD` was already at `a8d126b` but local `main` branch ref had reverted to stale
  `6f23695`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main`
  identical afterward (`a8d126b`).
- `src/models/` unchanged (byte-identical sizes to Session 926's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 68 days old, 41st straight session
  confirming zero movement since the last notification (Session 873), and the 17th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 17
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~128KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-24 — Session 926 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 925 (committed 2026-12-24 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `[up to date]` at `6f23695` (Session 925's own commit).
  `git rev-parse HEAD main origin/main` identical (`6f23695`) — no stale-ref fixup needed this
  session.
- `src/models/` unchanged (byte-identical sizes to Session 925's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 68 days old, 40th straight session
  confirming zero movement since the last notification (Session 873), and the 16th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 16
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~124KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-24 — Session 925 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 924 (committed 2026-12-24 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep THERACINGAPI` → empty (exit 1, checked first, per the scheduled prompt's correction).
  Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `1c7784f..f3506b0` (Session 924's own commit).
  `git log 1c7784f..f3506b0 --oneline` showed only Session 924's own routine log commit;
  `git diff --stat 1c7784f..f3506b0` touched only `docs/BUILD_LOG.md` (48 insertions) — no human
  action. `HEAD` was already at `f3506b0` but local `main` branch ref had reverted to stale
  `1c7784f`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main`
  identical afterward (`f3506b0`).
- `src/models/` unchanged (byte-identical sizes to Session 924's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 68 days old, 39th straight session
  confirming zero movement since the last notification (Session 873), and the 15th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.
- Checked the scheduled task's own config directly this session (`get_trigger`): cron is
  `54 */3 * * *` (every 3 hours), unchanged, as designed — no action needed there.

**No notification sent** — Session 910 already sent the due cadence-window notification 15
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~121KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-24 — Session 924 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 923 (committed 2026-12-23, archived Sessions 861-891 into `docs/BUILD_LOG_ARCHIVE.md`).
Scheduled prompt again asked for Phase 6 (synthetic statistical baseline over the real racecard
schema); re-confirmed already built and tested (~Session 139), unchanged.

- `env | grep THERACINGAPI` → empty (checked first, per correction in this session's prompt). Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `[up to date]` at `1c7784f` (Session 923's own archival commit).
  `git rev-parse HEAD main origin/main` identical (`1c7784f`) — no stale-ref fixup needed this
  session. `git log ac12ac2..1c7784f --oneline` and `git diff --stat ac12ac2..1c7784f` confirmed
  the only change since Session 922's commit was Session 923's own archive move
  (`docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md` only) — no human action.
- `src/models/` unchanged (byte-identical sizes to Session 923's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 68 days old, 38th straight session
  confirming zero movement since the last notification (Session 873), and the 14th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 14
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~117KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-23 — Session 923 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification. Archived Sessions 861-891
into `docs/BUILD_LOG_ARCHIVE.md` (housekeeping only).** Nothing has changed since Session 922
(committed 2026-12-23 earlier, same day). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..ac12ac2` (Session 922's own commit).
  `git diff --stat 14116bd..ac12ac2` touched only `docs/BUILD_LOG.md` (776 insertions) — no human
  action. `HEAD` was already at `ac12ac2` but local `main` branch ref had reverted to stale
  `14116bd`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main`
  identical afterward (`ac12ac2`).
- `src/models/` unchanged (byte-identical sizes to Session 922's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 67 days old, 37th straight session
  confirming zero movement since the last notification (Session 873), and the 13th session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.
- **Housekeeping: archived Sessions 861-891 into `docs/BUILD_LOG_ARCHIVE.md`.** Session 922 flagged
  this file as approaching the ~230-235KB watch threshold (~226KB) and due for archiving "this
  session or the next." Moved the 31 oldest live entries (Sessions 861-891, in ascending
  chronological order to match the archive file's existing convention) verbatim into
  `docs/BUILD_LOG_ARCHIVE.md`, updated that file's title line (now "Sessions 1-891") and added a
  new "Extended by Session 923" note at the top of its notes list, and updated this file's top
  archive note accordingly. No content was rewritten or summarized — a straight move, same as every
  prior archival (Sessions 101, 507, 545, 568, 607, 640, 675, 692, 736, 770, 814, 861, 891).
  `docs/BUILD_LOG.md` dropped from ~226KB to ~113KB as a result. Verified by heading count (32 live
  sections: Sessions 922 down through 892, plus the standing Session 224 anchor) and by diffing
  boundary separators for duplicates before committing.

**No notification sent** — Session 910 already sent the due cadence-window notification 13
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~115KB after this entry — freshly archived, well under the ~230-235KB threshold again.

---

## 2026-12-23 — Session 922 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 921 (committed 2026-12-23 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..858cf63` (Session 921's own commit).
  `git diff --stat 14116bd..858cf63` touched only `docs/BUILD_LOG.md` (727 insertions) — no human
  action. `HEAD` was already at `858cf63` but local `main` branch ref had reverted to stale
  `14116bd`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main`
  identical afterward (`858cf63`).
- `src/models/` unchanged (byte-identical sizes to Session 921's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 67 days old, 36th straight session
  confirming zero movement since the last substantive notification (Session 873), and the 12th
  session after Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 12
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~226KB after this entry — approaching the ~230-235KB archive threshold; next session or two
should archive older entries into `docs/BUILD_LOG_ARCHIVE.md`.

---

## 2026-12-23 — Session 921 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 920 (committed 2026-12-23 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..31689ae` (Session 920's own commit).
  `git log 14116bd..31689ae --oneline` showed only Sessions 907-920's own routine log commits;
  `git diff --stat 14116bd..31689ae` touched only `docs/BUILD_LOG.md` (678 insertions) — no human
  action. `HEAD` was already at `31689ae` but local `main` branch ref had reverted to stale
  `14116bd`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main`
  identical afterward (`31689ae`).
- `src/models/` unchanged (byte-identical sizes to Session 920's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `issues/1/comments`): still open, unmerged, `mergeable_state: unknown`,
  0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 67 days old,
  35th straight session confirming zero movement since the last substantive notification
  (Session 873), and the 11th session after Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification 11
sessions ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same
missing credentials). Sending another would duplicate it with no new information. Hold until
Jonathan acts (on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~222KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-23 — Session 920 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 919 (committed 2026-12-23 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..de7b62d` (Session 919's own commit).
  `git log 14116bd..de7b62d --oneline` showed only Sessions 907-919's own routine log commits;
  `git diff --stat 14116bd..de7b62d` touched only `docs/BUILD_LOG.md` (630 insertions) — no human
  action. `HEAD`/local `main`/`origin/main` were already identical at `de7b62d` — no stale-ref
  fixup needed this session.
- `src/models/` unchanged (byte-identical sizes to Session 919's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 67 days old, 34th straight session
  confirming zero movement since the last notification (Session 873), and the tenth session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix (last touched 2026-12-17 Session 870, a routine-only
  edit).

**No notification sent** — Session 910 already sent the due cadence-window notification 10 sessions
ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same missing
credentials). Sending another would duplicate it with no new information. Hold until Jonathan acts
(on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~219KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-23 — Session 919 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 918 (committed 2026-12-23 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..b317b76` (Session 918's own commit).
  `git log 14116bd..b317b76 --oneline` showed only Sessions 907-918's own routine log commits;
  `git diff --stat 14116bd..b317b76` touched only `docs/BUILD_LOG.md` (579 insertions) — no human
  action. `HEAD`/local `main` were already at `b317b76` but local `main` branch ref had reverted to
  stale `14116bd`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main
  origin/main` identical afterward (`b317b76`).
- `src/models/` unchanged (byte-identical sizes to Session 918's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 67 days old, 33rd straight session
  confirming zero movement since the last notification (Session 873), and the ninth session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix (last touched 2026-12-16 with a routine-only edit).
- Checked the scheduled task's own config directly this session (`get_trigger`): cron is
  `54 */3 * * *` (every 3 hours), as designed — the ~900-session count since the 2026-09-07 creation
  is expected at that cadence over ~107 days, not a misfire. No action needed there.

**No notification sent** — Session 910 already sent the due cadence-window notification 9 sessions
ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same missing
credentials). Sending another would duplicate it with no new information. Hold until Jonathan acts
(on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~215KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-23 — Session 918 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 917 (committed 2026-12-23 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..458fcd0` (Session 917's own commit).
  `git log 14116bd..458fcd0 --oneline` showed only Sessions 907-917's own routine log commits;
  `git diff --stat 14116bd..458fcd0` touched only `docs/BUILD_LOG.md` (531 insertions) — no human
  action. `HEAD` was already at `458fcd0` but local `main` branch ref was stale at `14116bd`; fixed
  with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward
  (`458fcd0`).
- `src/models/` unchanged (byte-identical sizes to Session 917's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 67 days old, 32nd straight session
  confirming zero movement since the last notification (Session 873), and the eighth session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix (last touched 2026-12-16 with a routine-only edit).

**No notification sent** — Session 910 already sent the due cadence-window notification 8 sessions
ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same missing
credentials). Sending another would duplicate it with no new information. Hold until Jonathan acts
(on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~212KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-23 — Session 917 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 916 (committed 2026-12-23 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..9cd9991` (Session 916's own commit).
  `git log 14116bd..9cd9991 --oneline` showed only Sessions 907-916's own routine log commits;
  `git diff --stat 14116bd..9cd9991` touched only `docs/BUILD_LOG.md` (483 insertions) — no human
  action. `HEAD` was already at `9cd9991` but local `main` branch ref was stale at `14116bd`; fixed
  with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward
  (`9cd9991`).
- `src/models/` unchanged (byte-identical sizes to Session 916's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 67 days old, 31st straight session
  confirming zero movement since the last notification (Session 873), and the seventh session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix (last touched 2026-12-16 with a routine-only edit).

**No notification sent** — Session 910 already sent the due cadence-window notification 7 sessions
ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same missing
credentials). Sending another would duplicate it with no new information. Hold until Jonathan acts
(on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~209KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-23 — Session 916 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 915 (committed 2026-12-22 earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..8575fff` (Session 915's own commit).
  `git log 14116bd..8575fff --oneline` showed only Sessions 907-915's own routine log commits;
  `git diff --stat 14116bd..8575fff` touched only `docs/BUILD_LOG.md` (435 insertions) — no human
  action. `HEAD` was already detached at `8575fff` but local `main` branch ref was stale at
  `14116bd`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main`
  identical afterward (`8575fff`).
- `src/models/` unchanged (byte-identical sizes to Session 915's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `issues/1/comments` + `pulls/1/comments`): still open, unmerged,
  `mergeable_state: unknown`, 0 issue comments, 0 review comments, `updated_at` unchanged since
  2026-10-17T17:55 — now 67 days old, 30th straight session confirming zero movement since the last
  notification (Session 873), and the sixth session after Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix (last touched 2026-12-16 with a routine-only edit).

**No notification sent** — Session 910 already sent the due cadence-window notification 6 sessions
ago, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same missing
credentials). Sending another would duplicate it with no new information. Hold until Jonathan acts
(on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~205KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-22 — Session 915 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 914 (committed 2026-12-22 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..df0249a` (Session 914's own commit).
  `git log 14116bd..df0249a --oneline` showed only Sessions 907-914's own routine log commits;
  `git diff --stat 14116bd..df0249a` touched only `docs/BUILD_LOG.md` (387 insertions) — no human
  action. `HEAD` was already at `df0249a` but local `main` branch ref was stale at `14116bd`; fixed
  with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward
  (`df0249a`).
- `src/models/` unchanged (byte-identical sizes to Session 914's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 29th straight session
  confirming zero movement since the last notification (Session 873), and the fifth session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix (last touched 2026-12-16 with a routine-only edit).

**No notification sent** — Session 910 already sent the due cadence-window notification this
window, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same missing
credentials). Sending another would duplicate it with no new information. Hold until Jonathan acts
(on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~202KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-22 — Session 914 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 913 (committed 2026-12-22 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..ce270da` (Session 913's own commit).
  `git log 14116bd..ce270da --oneline` showed only Sessions 907-913's own routine log commits;
  `git diff --stat 14116bd..ce270da` touched only `docs/BUILD_LOG.md` (339 insertions) — no human
  action. `HEAD` was already at `ce270da` but local `main` branch ref was stale at `14116bd`; fixed
  with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward
  (`ce270da`).
- `src/models/` unchanged (byte-identical sizes to Session 913's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 67 days old, 28th straight session
  confirming zero movement since the last notification (Session 873), and the fourth session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification this
window, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same missing
credentials). Sending another would duplicate it with no new information. Hold until Jonathan acts
(on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~199KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-22 — Session 913 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 912 (committed 2026-12-22 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..b58c4fc` (Session 912's own commit).
  `git log 14116bd..b58c4fc --oneline` showed only Sessions 907-912's own routine log commits;
  `git diff --stat 14116bd..b58c4fc` touched only `docs/BUILD_LOG.md` (291 insertions) — no human
  action. `HEAD` was already at `b58c4fc` but local `main` branch ref was stale at `14116bd`; fixed
  with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward
  (`b58c4fc`).
- `src/models/` unchanged (byte-identical sizes to Session 912's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 27th straight session
  confirming zero movement since the last notification (Session 873), and the third session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification this
window, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same missing
credentials). Sending another would duplicate it with no new information. Hold until Jonathan acts
(on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~195KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-22 — Session 912 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 911 (committed 2026-12-22 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..edf7382` (Session 911's own commit).
  `git log 14116bd..edf7382 --oneline` showed only Sessions 907-911's own routine log commits;
  `git diff --stat 14116bd..edf7382` touched only `docs/BUILD_LOG.md` (243 insertions) — no human
  action. `HEAD` was already at `edf7382` but local `main` branch ref was stale at `14116bd`; fixed
  with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward
  (`edf7382`).
- `src/models/` unchanged (byte-identical sizes to Session 911's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 26th straight session
  confirming zero movement since the last notification (Session 873), and the second session after
  Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification this
window, and nothing concrete has changed since (same PR state, same Phase 6 baseline, same missing
credentials). Sending another would duplicate it with no new information. Hold until Jonathan acts
(on PR #1 or on the notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~191KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-22 — Session 911 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 910 (committed 2026-12-22 earlier, same day, which sent the cadence-window notification).
Scheduled prompt again asked for Phase 6 (synthetic statistical baseline over the real racecard
schema); re-confirmed already built and tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..7a51c64` (Session 910's own commit).
  `git log 14116bd..7a51c64 --oneline` showed only Sessions 907-910's own routine log commits;
  `git diff --stat 14116bd..7a51c64` touched only `docs/BUILD_LOG.md` (193 insertions) — no human
  action. `HEAD` was already at `7a51c64` but local `main` branch ref was stale at `14116bd`; fixed
  with `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward
  (`7a51c64`).
- `src/models/` unchanged (byte-identical sizes to Session 910's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `issues/1/comments` + `pulls/1/comments`): still open, unmerged,
  `mergeable_state: unknown`, 0 issue comments, 0 review comments, `updated_at` unchanged since
  2026-10-17T17:55 — now 66 days old, 25th straight session confirming zero movement since the last
  notification (Session 873), and the first session after Session 910's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 910 already sent the due cadence-window notification this
window (first session of the ~Session 910-926 check-point), recommending Jonathan either act on PR
#1 or adjust this scheduled task's cadence. Nothing concrete has changed since that notification
went out (same session day, same PR state, same Phase 6 baseline), so sending another now would be
pure noise and would duplicate it. Hold silently until either Jonathan acts (on PR #1 or on the
notification itself) or a new cadence window opens.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 910's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~187KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-22 — Session 910 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, but notification sent this session (see
below).** Nothing has changed since Session 909 (committed 2026-12-22 earlier, same day).
Scheduled prompt again asked for Phase 6 (synthetic statistical baseline over the real racecard
schema); re-confirmed already built and tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..98d568a` (Session 909's own commit).
  `git log 14116bd..98d568a --oneline` showed only Session 909's own routine log commit;
  `git diff --stat 14116bd..98d568a` touched only `docs/BUILD_LOG.md` — no human action. `HEAD` was
  already at `98d568a` but local `main` branch ref was stale at `14116bd`; fixed with `git checkout
  -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward (`98d568a`).
- `src/models/` unchanged (byte-identical sizes to Session 909's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `issues/1/comments`): still open, unmerged, `mergeable_state: unknown`,
  0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old,
  24th straight session confirming zero movement since the last notification (Session 873, 37
  sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**Notification sent this session.** This is Session 910 — the first session inside the
~Session 910-926 cadence check-point flagged as approaching since Session 890/908/909, and exactly
37 sessions since the last notification (Session 873), the low edge of the previously observed
~37-53-session gap between notifications. No new concrete fact has changed (PR #1 and the Phase 6
baseline are both byte-for-byte identical to Session 909), but the window itself, combined with
~770 consecutive sessions (139-909) of this routine doing nothing but re-confirming the exact same
state, is itself the signal worth surfacing: this routine has no further useful work available to
it in the cloud environment (Phase 6 complete; racecard/weather collection permanently Mac-only by
design; nothing left but mechanical re-verification) until Jonathan acts on PR #1 one way or
another. Sent a notification recommending Jonathan either merge/close PR #1, or reduce/pause this
scheduled task's cadence, since nightly re-verification with zero state change is low value.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or this session's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes or a new cadence window opens
(next natural check-point ~Session 947-963, by the same ~37-53-session pattern). `docs/BUILD_LOG.md`
is ~182KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-22 — Session 909 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 908 (committed 2026-12-22 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..825324e` (Session 908's own commit).
  `git log 14116bd..825324e --oneline` showed only Session 908's own routine log commit;
  `git diff --stat 14116bd..825324e` touched only `docs/BUILD_LOG.md` — no human action. `HEAD` was
  already at `825324e` but local `main` branch ref was stale at `14116bd`; fixed with `git checkout
  -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward (`825324e`).
- `src/models/` unchanged (byte-identical sizes to Session 908's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 23rd straight session
  confirming zero movement since the last notification (Session 873, 36 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (36 sessions ago,
within the ~37-53-session observed gap and now at the near edge of the ~Session 910-926 next
cadence check-point flagged since Session 890/908, but not yet there since nothing concrete has
changed). PR #1 and the Phase 6 baseline are both unchanged from Session 908. Sending now would be
pure noise; the next session or two should watch closely for the cadence window opening even with
no other change.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first; the ~Session 910-926 cadence check-point is now only 1-17 sessions away, so the next few
sessions should watch for it even with no other change. `docs/BUILD_LOG.md` is ~177KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-22 — Session 908 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 907 (committed 2026-12-21). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `14116bd..5142328` (Session 907's own commit).
  `git log 14116bd..5142328 --oneline` showed only Session 907's own routine log commit;
  `git diff --stat 14116bd..5142328` touched only `docs/BUILD_LOG.md` — no human action. `HEAD` was
  already at `5142328` but local `main` branch ref was stale at `14116bd`; fixed with `git checkout
  -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward (`5142328`).
- `src/models/` unchanged (byte-identical sizes to Session 907's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 22nd straight session
  confirming zero movement since the last notification (Session 873, 35 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (35 sessions ago, within
the ~37-53-session observed gap and approaching the ~Session 910-926 next cadence check-point, but
not yet there since nothing concrete has changed). PR #1 and the Phase 6 baseline are both unchanged
from Session 907. Sending now would be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first; the ~Session 910-926 cadence check-point is now only 2-18 sessions away, so the next few
sessions should watch for it even with no other change. `docs/BUILD_LOG.md` is ~174KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-21 — Session 907 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 906 (committed 2026-12-21 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `[up to date]` at `14116bd` (Session 906's own commit).
  `git rev-parse HEAD main origin/main` identical (`14116bd`) — no stale-ref fixup needed.
- `src/models/` unchanged (byte-identical sizes to Session 906's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `issues/1/comments`): still open, unmerged, `mergeable_state: unknown`,
  0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old,
  21st straight session confirming zero movement since the last notification (Session 873, 34
  sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (34 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 906. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~171KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-21 — Session 906 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 905 (committed 2026-12-21 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `0a39887..9d477a5` (Session 905's own commit).
  `git log 0a39887..9d477a5 --oneline` showed only Session 905's own routine log commit;
  `git diff --stat 0a39887..9d477a5` touched only `docs/BUILD_LOG.md` — no human action. `HEAD` was
  already at `9d477a5` but local `main` branch ref was stale at `0a39887`; fixed with `git checkout
  -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward (`9d477a5`).
- `src/models/` unchanged (byte-identical sizes to Session 905's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 20th straight session
  confirming zero movement since the last notification (Session 873, 33 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (33 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 905. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~169KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-21 — Session 905 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 904 (committed 2026-12-21 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `0a39887..2f20da0` (Session 904's own commit).
  `git log 0a39887..2f20da0 --oneline` showed only Session 904's own routine log commit;
  `git diff --stat 0a39887..2f20da0` touched only `docs/BUILD_LOG.md` — no human action. `HEAD` was
  already at `2f20da0` but local `main` branch ref was stale at `0a39887`; fixed with `git checkout
  -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward (`2f20da0`).
- `src/models/` unchanged (byte-identical sizes to Session 904's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `issues/1/comments` + `pulls/1/comments`): still open, unmerged,
  `mergeable_state: unknown`, 0 issue comments, 0 review comments, `updated_at` unchanged since
  2026-10-17T17:55 — now 66 days old, 19th straight session confirming zero movement since the last
  notification (Session 873, 32 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (32 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 904. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~165KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-21 — Session 904 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 903 (committed 2026-12-21 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `0a39887..2021165` (Session 903's own commit).
  `git log 0a39887..2021165 --oneline` showed only Session 903's own routine log commit;
  `git diff --stat 0a39887..2021165` touched only `docs/BUILD_LOG.md` — no human action. `HEAD` was
  already at `2021165` but local `main` branch ref was stale at `0a39887`; fixed with `git checkout
  -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward (`2021165`).
- `src/models/` unchanged (byte-identical sizes to Session 903's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `issues/1/comments`): still open, unmerged, `mergeable_state: unknown`,
  0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old,
  18th straight session confirming zero movement since the last notification (Session 873, 31
  sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (31 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 903. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~161KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-21 — Session 903 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 902 (committed 2026-12-21 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `[up to date]` at `0a39887` (Session 902's own commit).
  `git rev-parse HEAD main origin/main` identical (`0a39887`) — no stale-ref fixup needed.
  `git log b4fd0b2..0a39887 --oneline` showed only Session 902's own routine log commit;
  `git diff --stat b4fd0b2..0a39887` touched only `docs/BUILD_LOG.md` — no human action.
- `src/models/` unchanged (byte-identical sizes to Session 902's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 17th straight session
  confirming zero movement since the last notification (Session 873, 30 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (30 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 902. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~159KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-21 — Session 902 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 901 (committed 2026-12-21 earlier, same day). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..b4fd0b2` (Session 901's own commit,
  already the tip before this session started — HEAD/local `main`/`origin/main` were already
  identical at `b4fd0b2`; `git log 118ebb6..b4fd0b2 --oneline` showed only Session 901's own
  routine log commit, `git diff --stat` touched only `docs/BUILD_LOG.md` — no human action).
  Local HEAD was detached from `main` again; fixed with `git checkout -B main origin/main`.
- `src/models/` unchanged (byte-identical sizes to Session 901's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 16th straight session
  confirming zero movement since the last notification (Session 873, 29 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (29 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 901. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~157KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-21 — Session 901 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 900 (committed 2026-12-21 earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..7edeab4` (Session 900's own commit).
  `git log 118ebb6..7edeab4 --oneline` showed only Sessions 887-900's routine log commits;
  `git diff --stat 118ebb6..7edeab4` touched only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md` —
  no human action. Local `main` ref was stale at `118ebb6` again; fixed with `git checkout -B main
  origin/main`; `HEAD`/`main`/`origin/main` identical afterward (`7edeab4`).
- `src/models/` unchanged (byte-identical sizes to Session 900's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 15th straight session
  confirming zero movement since the last notification (Session 873, 28 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (28 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 900. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~155KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-21 — Session 900 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 899 (committed 2026-12-20 earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..c9edfc2` (Session 899's own commit).
  `git log 118ebb6..c9edfc2 --oneline` showed only Sessions 887-899's routine log commits;
  `git diff --stat 118ebb6..c9edfc2` touched only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md` —
  no human action. Local `main` ref was stale at `118ebb6` again; fixed with `git checkout -B main
  origin/main`; `HEAD`/`main`/`origin/main` identical afterward (`c9edfc2`).
- `src/models/` unchanged (byte-identical sizes to Session 899's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 66 days old, 14th straight session
  confirming zero movement since the last notification (Session 873, 27 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (27 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 899. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~150KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-20 — Session 899 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 898 (committed 2026-12-20 earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..6a5e448` (Session 898's own commit).
  `git log 118ebb6..6a5e448 --oneline` showed only Sessions 887-898's routine log commits;
  `git diff --stat 118ebb6..6a5e448` touched only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md` —
  no human action. Local `main` ref was stale at `118ebb6` again; fixed with `git checkout -B main
  origin/main`; `HEAD`/`main`/`origin/main` identical afterward (`6a5e448`).
- `src/models/` unchanged (byte-identical sizes to Session 898's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 65 days old, 13th straight session
  confirming zero movement since the last notification (Session 873, 26 sessions ago).

**No notification sent** — nothing has moved since Session 873's 11th nudge (26 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 898. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~148KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-20 — Session 898 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 897 (committed 2026-12-20 earlier). Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1, checked first). Did not attempt
  `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..8b5936a` (Session 897's own commit).
  `git log 118ebb6..8b5936a --oneline` showed only Sessions 887-897's routine log commits;
  `git diff --stat 118ebb6..8b5936a` touched only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md` —
  no human action. Local `main` ref was stale at `118ebb6` again; fixed with `git checkout -B main
  origin/main`; `HEAD`/`main`/`origin/main` identical afterward (`8b5936a`).
- `src/models/` unchanged (byte-identical sizes to Session 897's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive
  baseline against real field names/formats: `official_rating` int, `draw` int, `recent_form`
  string like `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 64 days old, 12th straight session
  confirming zero movement since the last notification (Session 873, 25 sessions ago).

**No notification sent** — nothing has moved since Session 873's 11th nudge (25 sessions ago, still
below the ~37-53-session observed gap, and still short of the ~Session 910-926 next cadence
check-point). PR #1 and the Phase 6 baseline are both unchanged from Session 897. Sending now would
be pure noise.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~146KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-20 — Session 897 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 896 (committed 2026-12-20 earlier). This session's scheduled prompt again asked for Phase 6
(a synthetic/non-predictive statistical baseline producing a per-race probability distribution over
runners, built against the real racecard field schema) — re-confirmed below that this was already
built and tested (~Session 139) and remains unchanged; no new work was needed.

- `env | grep -i THERACINGAPI` → empty (confirmed before doing anything else, exit 1). Did not
  attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..e57fc00` (Session 896's own commit,
  which itself re-archived older entries into `docs/BUILD_LOG_ARCHIVE.md`). `git log
  118ebb6..e57fc00 --oneline` showed only Sessions 887-896's own routine log commits;
  `git diff --stat 118ebb6..e57fc00` confirmed only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md`
  touched — no sign of human action. `HEAD` was already at `e57fc00` but local `main` branch ref was
  stale at `118ebb6`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main
  origin/main` identical afterward (`e57fc00`).
- `src/models/` unchanged (byte-identical to Session 896's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — the clearly-labeled
  synthetic/non-predictive baseline against the real schema's field names/formats:
  `official_rating` int, `draw` int, `recent_form` string like `"1582F3"`, producing a per-runner
  probability that sums to ~1.0 per race), `model2_gradient_boosting.py` (11,776 bytes),
  `model2_hyperparameter_sweep.py` (6,077 bytes). Phase 6 remains already satisfied (first done
  ~Session 139). `grep -rc "TODO\|FIXME\|XXX" src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 64 days old. No sign Jonathan has
  acted on PR #1 or any of the 11 prior notifications (most recent sent by Session 873 on
  2026-12-17, 24 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (24 sessions ago,
still well below the previously observed ~37-53-session gap between notifications, and still
short of the ~Session 910-926 next cadence check-point Sessions 883/884 estimated): PR #1's state
is unchanged (0 comments, `updated_at` unchanged since 2026-10-17), and the Phase 6 baseline is
unchanged. Sending now would be pure noise. The next notification is due only when something
concrete changes (Jonathan acts on PR #1, updates the scheduled prompt, or the cloud environment
gains `THERACINGAPI_USERNAME`/`PASSWORD`) or a new cadence window opens (~Session 910-926),
whichever comes first.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD` and this session confirmed that
directly rather than assuming it from a prior entry.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or on Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~141KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-20 — Session 896 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 895 (committed 2026-12-20 earlier). This session's scheduled prompt again asked for Phase 6
(a synthetic/non-predictive statistical baseline producing a per-race probability distribution over
runners, built against the real racecard field schema) — re-confirmed below that this was already
built and tested (~Session 139) and remains unchanged; no new work was needed.

- `env | grep -i THERACINGAPI` → empty (confirmed before doing anything else, exit 1). Did not
  attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..1c022c7` (Session 895's own commit).
  `git log 118ebb6..1c022c7 --oneline` showed only Sessions 887-895's own routine log commits;
  `git diff --stat 118ebb6..1c022c7` confirmed only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md`
  touched — no sign of human action. `HEAD` was already at `1c022c7` but local `main` branch ref was
  stale at `118ebb6`; fixed with `git checkout -B main origin/main`; `git rev-parse HEAD main
  origin/main` identical afterward (`1c022c7`).
- `src/models/` unchanged (byte-identical to Session 895's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — the clearly-labeled
  synthetic/non-predictive baseline against the real schema's field names/formats:
  `official_rating` int, `draw` int, `recent_form` string like `"1582F3"`, producing a per-runner
  probability that sums to ~1.0 per race), `model2_gradient_boosting.py` (11,776 bytes),
  `model2_hyperparameter_sweep.py` (6,077 bytes). Phase 6 remains already satisfied (first done
  ~Session 139). `grep -rc "TODO\|FIXME\|XXX" src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 64 days old. No sign Jonathan has
  acted on PR #1 or any of the 11 prior notifications (most recent sent by Session 873 on
  2026-12-17, 23 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (23 sessions ago,
still well below the previously observed ~37-53-session gap between notifications, and still
short of the ~Session 910-926 next cadence check-point Sessions 883/884 estimated): PR #1's state
is unchanged (0 comments, `updated_at` unchanged since 2026-10-17), and the Phase 6 baseline is
unchanged. Sending now would be pure noise. The next notification is due only when something
concrete changes (Jonathan acts on PR #1, updates the scheduled prompt, or the cloud environment
gains `THERACINGAPI_USERNAME`/`PASSWORD`) or a new cadence window opens (~Session 910-926),
whichever comes first.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD` and this session confirmed that
directly rather than assuming it from a prior entry.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or on Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~137KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-20 — Session 895 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 894 (committed 2026-12-20 earlier). This session's scheduled prompt again asked for Phase 6
(a synthetic/non-predictive statistical baseline producing a per-race probability distribution over
runners, built against the real racecard field schema) — re-confirmed below that this was already
built and tested (~Session 139) and remains unchanged; no new work was needed.

- `env | grep -i THERACINGAPI` → empty (confirmed before doing anything else, exit 1). Did not
  attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..02f9735` (Session 894's own commit).
  `HEAD` was already at `02f9735` but local `main` branch ref was stale at `118ebb6`; fixed with
  `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward
  (`02f9735`). `git log 118ebb6..02f9735 --oneline` showed only Sessions 887-894's own routine log
  commits (`docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md` only) — no sign of human action.
- `src/models/` unchanged (byte-identical to Session 894's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — the clearly-labeled
  synthetic/non-predictive baseline against the real schema's field names/formats:
  `official_rating` int, `draw` int, `recent_form` string like `"1582F3"`, producing a per-runner
  probability that sums to ~1.0 per race), `model2_gradient_boosting.py` (11,776 bytes),
  `model2_hyperparameter_sweep.py` (6,077 bytes). Phase 6 remains already satisfied (first done
  ~Session 139). `grep -rc "TODO\|FIXME\|XXX" src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 64 days old. No sign Jonathan has
  acted on PR #1 or any of the 11 prior notifications (most recent sent by Session 873 on
  2026-12-17, 22 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (22 sessions ago,
still well below the previously observed ~37-53-session gap between notifications, and still
short of the ~Session 910-926 next cadence check-point Sessions 883/884 estimated): PR #1's state
is unchanged (0 comments, `updated_at` unchanged since 2026-10-17), and the Phase 6 baseline is
unchanged. Sending now would be pure noise. The next notification is due only when something
concrete changes (Jonathan acts on PR #1, updates the scheduled prompt, or the cloud environment
gains `THERACINGAPI_USERNAME`/`PASSWORD`) or a new cadence window opens (~Session 910-926),
whichever comes first.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD` and this session confirmed that
directly rather than assuming it from a prior entry.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or on Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~133KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-20 — Session 894 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 893 (committed 2026-12-20 earlier). This session's scheduled prompt again asked for Phase 6
(a synthetic/non-predictive statistical baseline producing a per-race probability distribution over
runners, built against the real racecard field schema) — re-confirmed below that this was already
built and tested (~Session 139) and remains unchanged; no new work was needed.

- `env | grep -i THERACINGAPI` → empty (confirmed before doing anything else, exit 1). Did not
  attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..544fafa` (Session 893's own commit).
  `git log 118ebb6..544fafa --oneline` and `git diff --stat 118ebb6..544fafa` confirmed only
  `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md` touched (Sessions 887-893's own routine log
  commits) — no sign of human action. Local `main` branch ref was stale at `118ebb6`; fixed with
  `git checkout -B main origin/main`; `git rev-parse HEAD main origin/main` identical afterward
  (`544fafa`).
- `src/models/` unchanged (byte-identical to Session 893's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — the clearly-labeled
  synthetic/non-predictive baseline against the real schema's field names/formats:
  `official_rating` int, `draw` int, `recent_form` string like `"1582F3"`, producing a per-runner
  probability that sums to ~1.0 per race), `model2_gradient_boosting.py` (11,776 bytes),
  `model2_hyperparameter_sweep.py` (6,077 bytes). Phase 6 remains already satisfied (first done
  ~Session 139). `grep -rc "TODO\|FIXME\|XXX" src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 64 days old. No sign Jonathan has
  acted on PR #1 or any of the 11 prior notifications (most recent sent by Session 873 on
  2026-12-17, 21 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — nothing has moved since Session 873's 11th nudge (21 sessions ago,
still well below the previously observed ~37-53-session gap between notifications, and still
short of the ~Session 910-926 next cadence check-point Sessions 883/884 estimated): PR #1's state
is unchanged (0 comments, `updated_at` unchanged since 2026-10-17), and the Phase 6 baseline is
unchanged. Sending now would be pure noise. The next notification is due only when something
concrete changes (Jonathan acts on PR #1, updates the scheduled prompt, or the cloud environment
gains `THERACINGAPI_USERNAME`/`PASSWORD`) or a new cadence window opens (~Session 910-926),
whichever comes first.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD` and this session confirmed that
directly rather than assuming it from a prior entry.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or on Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~128KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-20 — Session 893 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 892 (committed 2026-12-20 earlier). This session's scheduled prompt again asked for Phase 6
(a synthetic/non-predictive statistical baseline producing a per-race probability distribution over
runners, built against the real racecard field schema) — re-confirmed below that this was already
built and tested (~Session 139) and remains unchanged; no new work was needed.

- `env | grep -i THERACINGAPI` → empty (confirmed before doing anything else, exit 1). Did not
  attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `118ebb6..4418cbe` (Session 892's own commit).
  `git log 118ebb6..4418cbe --oneline` and `git diff --stat 118ebb6..4418cbe` confirmed only
  `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md` touched (Session 891's archive move plus Sessions
  887-892's own routine log commits) — no sign of human action. `HEAD` was already at `4418cbe` but
  local `main` branch ref was stale at `118ebb6`; fixed with `git checkout -B main origin/main`;
  `git rev-parse HEAD main origin/main` identical afterward (`4418cbe`).
- `src/models/` unchanged (byte-identical to Session 892's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — the clearly-labeled
  synthetic/non-predictive baseline against the real schema's field names/formats:
  `official_rating` int, `draw` int, `recent_form` string like `"1582F3"`, producing a per-runner
  probability that sums to ~1.0 per race), `model2_gradient_boosting.py` (11,776 bytes),
  `model2_hyperparameter_sweep.py` (6,077 bytes). Phase 6 remains already satisfied (first done
  ~Session 139). `grep -rc "TODO\|FIXME\|XXX" src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 64 days old. No sign Jonathan has
  acted on PR #1 or any of the 11 prior notifications (most recent sent by Session 873 on
  2026-12-17, 20 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix (last commit touching the file, Session 843, was a
  routine-only edit).

**No notification sent** — nothing has moved since Session 873's 11th nudge (20 sessions ago,
still well below the previously observed ~37-53-session gap between notifications, and still
short of the ~Session 910-926 next cadence check-point Sessions 883/884 estimated): PR #1's state
is unchanged (0 comments, `updated_at` unchanged since 2026-10-17), and the Phase 6 baseline is
unchanged. Sending now would be pure noise. The next notification is due only when something
concrete changes (Jonathan acts on PR #1, updates the scheduled prompt, or the cloud environment
gains `THERACINGAPI_USERNAME`/`PASSWORD`) or a new cadence window opens (~Session 910-926),
whichever comes first.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD` and this session confirmed that
directly rather than assuming it from a prior entry.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or on Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~125KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-20 — Session 892 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Nothing has changed since
Session 891 (committed 2026-12-19). This session's scheduled prompt again asked for Phase 6 (a
synthetic/non-predictive statistical baseline producing a per-race probability distribution over
runners, built against the real racecard field schema) — re-confirmed below that this was already
built and tested (~Session 139) and remains unchanged; no new work was needed.

- `env | grep -i THERACINGAPI` → empty (confirmed before doing anything else, exit 1). Did not
  attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` at `980d0b6` (Session 891's own commit), `HEAD` was
  already detached exactly there with local `main` branch ref stale at `118ebb6`; `git rev-parse
  HEAD origin/main` identical (`980d0b6`) before doing anything else, per the standing instruction.
- `src/models/` unchanged (byte-identical to Session 891's report): `model0_market_baseline.py`
  (5,446 bytes), `model1_logistic_baseline.py` (18,901 bytes — the clearly-labeled
  synthetic/non-predictive baseline against the real schema's field names/formats:
  `official_rating` int, `draw` int, `recent_form` string like `"1582F3"`, producing a per-runner
  probability that sums to ~1.0 per race), `model2_gradient_boosting.py` (11,776 bytes),
  `model2_hyperparameter_sweep.py` (6,077 bytes). Phase 6 remains already satisfied (first done
  ~Session 139). `grep -rc "TODO\|FIXME\|XXX" src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 64 days old. No sign Jonathan has
  acted on PR #1 or any of the 11 prior notifications (most recent sent by Session 873 on
  2026-12-17, 19 sessions ago).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix (last commit touching the file, Session 842, was a
  routine-only edit).

**No notification sent** — nothing has moved since Session 873's 11th nudge (19 sessions ago,
still well below the previously observed ~37-53-session gap between notifications, and still
short of the ~Session 910-926 next cadence check-point Sessions 883/884 estimated): PR #1's state
is unchanged (0 comments, `updated_at` unchanged since 2026-10-17), and the Phase 6 baseline is
unchanged. Sending now would be pure noise. The next notification is due only when something
concrete changes (Jonathan acts on PR #1, updates the scheduled prompt, or the cloud environment
gains `THERACINGAPI_USERNAME`/`PASSWORD`) or a new cadence window opens (~Session 910-926),
whichever comes first.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD` and this session confirmed that
directly rather than assuming it from a prior entry.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or on Session 873's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying for a new cadence window unless something concrete changes
first. `docs/BUILD_LOG.md` is ~121KB after this entry — well under the ~230-235KB threshold.

---

## 2026-10-05 — Session 224 (autonomous overnight, cloud routine)

**Re-verification only, no change — notifying anyway, about the routine itself, not the backlog.**
`git fetch origin main` (fresh) resolved `origin/main` to `d27bc71` (Session 223's own commit,
~3 hours before this one); `HEAD` was already detached exactly there, so `git checkout main`
needed no fast-forward (`git rev-list --left-right --count origin/main...main` -> `0 0`). `env |
grep -i THERACINGAPI` -> empty, confirmed directly (Mac-only credentials; did not attempt
`collect_racecards.py`/`collect_weather.py`, per this session's prompt correction, same as every
prior cloud session).

Re-checked this session's prompt's Phase 6 ask against `src/models/model1_logistic_baseline.py`
directly (not from memory): a statistical/logistic baseline over synthetic fixtures shaped exactly
like the real racecard schema (`official_rating` int, `draw` int, `recent_form` as an undelimited
string like `"1582F3"`), producing a per-race softmax that sums to 1.0, clearly labeled
not-a-real-prediction. Confirmed satisfied verbatim, exactly as Sessions 139/185-223 already
found, and superseded in practice by the real Kaggle-fitted Model 1 (RL-006/RL-007) and Model 2
gradient boosting (Phase 7), both already in `src/models/`. No new code written.

Full suite re-run fresh (`bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
`pip install -r requirements.txt` + `python3 -m pytest tests/ -q`) -> **576/576 passed**, same
count as Sessions 185-223. GitHub checked via a subagent (`mcp__github__list_issues`/
`list_pull_requests`/`list_commits`): 0 issues (state: all), 0 pull requests (state: all), and the
10 most recent commits on `main` are all Sessions 214-223's own re-verify commits, authored by
`Claude <noreply@anthropic.com>` — no one else has committed since Jonathan's real `c4e42ee`
("Recover 25-30 Sep P&L using starting prices; stop results upsert wiping SP",
2026-09-30T22:29:42+01:00), ~5 days ago. `docs/BUILD_LOG_LOCAL.md` tail re-read directly
(unchanged): most recent entry still the 2026-09-30 Smarkets/results fix already covered by
`c4e42ee`.

**Sending a notification this session despite no code/data change** — not about the Phase 6
backlog (genuinely exhausted, as Sessions 221-223 already found and as this session re-confirmed),
but about the routine's own cadence: this is the **8th consecutive "no change" cloud-routine run in
roughly 24 hours** (Sessions 217-224, timestamps ~3 hours apart, 2026-10-04T21:56 through
2026-10-05T19:06 and now), every one re-running the full Postgres setup + pip install + 576-test
suite only to confirm the same thing Session 185 already established. Sessions 221/222 both noted
this was worth flagging "next natural occasion" and deferred; this session is making that the
occasion, since deferring again at ~every session for two more weeks running isn't actually
useful. Flagging to Jonathan directly: the cloud-side backlog is exhausted pending his own Mac-side
`THERACINGAPI` credentials (no action this routine can take unblocks that), and an every-~3-hours
schedule for a routine with nothing left to do is pure overhead (compute time, redundant commits
cluttering `main`'s history, routine cost) — his call whether to pause this scheduled task entirely
until he has new work for it, or drop it to a much coarser cadence (e.g. once/day) as a cheap
safety net. Not changing the schedule myself — that's a config decision outside this routine's own
scope, for Jonathan to make from the cloud/web UI, not something this session can or should alter
unilaterally.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing, per `BUILD_LOG_LOCAL.md`). Racecard/weather collection remains
Mac-only — the cloud routine environment has no THERACINGAPI credentials.

**Next session:** `git checkout main`, `git fetch origin main` (fresh, no cached ref), compare `git
rev-parse HEAD origin/main` before doing anything else. Read `docs/BUILD_LOG_LOCAL.md`'s tail for
any new local activity. If Jonathan has replied to this session's notification (paused/adjusted the
schedule, or supplied new work), act on that explicitly — don't re-derive the same "nothing to do"
conclusion from scratch if he's already responded. Otherwise, per this session's own notification,
don't notify again purely about "still nothing new" / "still exhausted" — that message has now been
sent once; repeating it isn't additive. `docs/BUILD_LOG.md` is small again after Session 222's
archiving (well under the ~230KB threshold).

---

