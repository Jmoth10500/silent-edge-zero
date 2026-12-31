> **Merge note 2026-09-30:** this file is the cloud routine's log (Sessions 1-184). The local interactive-session history (real-data model results, Smarkets/results pipeline, Sept 2026 fixes) is in `docs/BUILD_LOG_LOCAL.md`; both are current.

# Build Log

This file is read by the autonomous continuation routine at the start of every
run — it exists so a fresh session with zero memory of this conversation can
pick up exactly where the last one stopped, without re-deriving anything or
re-doing finished work.

**Archive note 2026-12-28 (Session 956):** Sessions 1-920 are archived verbatim in
`docs/BUILD_LOG_ARCHIVE.md` (archived by Session 101, extended by Sessions 507, 545, 568, 607,
640, 675, 692, 736, 770, 814, 861, 891, 923, and 956). This session moved Sessions 892-920 there
once the live file reached ~228KB, at the ~230-235KB watch threshold flagged as approaching since
Session 857 and repeated by every session since (most recently Session 955). This file now holds
Sessions 921 onward plus the standing Session 224 anchor entry (kept live by long-standing
convention, see below).

---

## 2026-12-31 — Session 983 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 982, ~42 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` was at `f9ec4fc` (Session 982's own commit, already
  pushed). Local `main` branch ref had reverted to stale `ddbcc89` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`f9ec4fc`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 75 days old, 97th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-31T09:54:31Z`, ~42h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still under the ~48h bar to expect a reaction or send a
  fresh one).
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 969 sent the due cadence-window notification ~42 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal. The ~48h mark (projected ~2026-12-31T15:54Z, ~Session 985-986) is still ~6
hours out.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until the ~48h+ quiet
window elapses again with nothing from Jonathan (measured from Session 969's own notification
timestamp, 2026-12-29T15:54:27Z; projected ~2026-12-31T15:54Z, ~Session 985-986) — use the precise
commit-timestamp method shown in recent sessions each time, not session-count estimates.
`docs/BUILD_LOG.md` is ~223KB after this entry — still under the ~230-235KB archive threshold but
close; archive the next-oldest live block (Session 921 onward) once it clearly crosses ~230KB.

---

## 2026-12-31 — Session 982 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 981, ~39 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `[up to date]` at `ddbcc89` (Session 981's own commit).
  `git rev-parse HEAD main origin/main` identical (`ddbcc89`) — no stale-ref fixup needed this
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 75 days old, 96th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-31T06:54:20Z`, ~39h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still under the ~48h bar to expect a reaction or send a
  fresh one).

**No notification sent** — Session 969 sent the due cadence-window notification ~39 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. The ~48h mark lands around the firing at
~2026-12-31T15:54Z (~Session 985-986) if nothing changes before then. `docs/BUILD_LOG.md` is
~226KB after this entry — approaching the ~230-235KB archive threshold; the next session or two
should watch it and archive older Sessions once it clearly crosses ~230KB.

---

## 2026-12-31 — Session 981 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 980, ~36 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..3c1ceac` (Session 980's own commit).
  `git log 6087a97..3c1ceac --oneline` showed only Sessions 965-980's own routine log commits;
  `git diff --stat 6087a97..3c1ceac` touched only `docs/BUILD_LOG.md` (860 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`3c1ceac`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 75 days old, 95th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-31T03:54:32Z`, ~36h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still under the ~48h bar to expect a reaction or send a
  fresh one).

**No notification sent** — Session 969 sent the due cadence-window notification ~36 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. The ~48h mark lands around the firing at
~2026-12-31T15:54Z (~Session 985-986) if nothing changes before then. `docs/BUILD_LOG.md` is
~222KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-31 — Session 980 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 979, ~33 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..c24876c` (Session 979's own commit).
  `git log 6087a97..c24876c --oneline` showed only Sessions 965-979's own routine log commits;
  `git diff --stat 6087a97..c24876c` touched only `docs/BUILD_LOG.md` (805 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`c24876c`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 75 days old, 94th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-31T00:54:24Z`, ~33h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still under the ~48h bar to expect a reaction or send a
  fresh one).

**No notification sent** — Session 969 sent the due cadence-window notification ~33 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. The ~48h mark lands around the firing at
~2026-12-31T15:54Z (~Session 985-986) if nothing changes before then. `docs/BUILD_LOG.md` is
~218KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-30 — Session 979 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 978, ~30 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..8b8b1cb` (Session 978's own commit).
  `git log 6087a97..8b8b1cb --oneline` showed only Sessions 965-978's own routine log commits;
  `git diff --stat 6087a97..8b8b1cb` touched only `docs/BUILD_LOG.md` (749 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`8b8b1cb`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 74 days old, 93rd straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-30T21:54:23Z`, ~30h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still under the ~48h bar to expect a reaction or send a
  fresh one).

**No notification sent** — Session 969 sent the due cadence-window notification ~30 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. The next firing (~00:54Z) will be ~33h;
the one after (~03:54Z) ~36h; the ~48h mark lands around the firing at ~2026-12-31T15:54Z
(~Session 986-987) if nothing changes before then. `docs/BUILD_LOG.md` is ~215KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-30 — Session 978 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 977, ~27 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..912ad76` (Session 977's own commit).
  `git log 6087a97..912ad76 --oneline` showed only Sessions 965-977's own routine log commits;
  `git diff --stat 6087a97..912ad76` touched only `docs/BUILD_LOG.md` (695 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`912ad76`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 74 days old, 92nd straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-30T18:54:29Z`, ~27h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still under the ~48h bar to expect a reaction or send a
  fresh one).

**No notification sent** — Session 969 sent the due cadence-window notification ~27 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. `docs/BUILD_LOG.md` is ~210KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-30 — Session 977 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 976, ~24 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..591b918` (Session 976's own commit).
  `git log 6087a97..591b918 --oneline` showed only Sessions 965-976's own routine log commits;
  `git diff --stat 6087a97..591b918` touched only `docs/BUILD_LOG.md` (641 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`591b918`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 74 days old, 91st straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-30T15:54:31Z`, exactly ~24h after Session
  969's firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still well under the ~48h bar to expect a reaction or send
  a fresh one).

**No notification sent** — Session 969 sent the due cadence-window notification ~24 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. `docs/BUILD_LOG.md` is ~206KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-30 — Session 976 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 975, ~21 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..1267358` (Session 975's own commit).
  `git log 6087a97..1267358 --oneline` showed only Sessions 965-975's own routine log commits;
  `git diff --stat 6087a97..1267358` touched only `docs/BUILD_LOG.md` (587 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`1267358`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 74 days old, 90th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-30T12:54:27Z`, ~21h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still well under the ~48h bar to expect a reaction or send
  a fresh one).

**No notification sent** — Session 969 sent the due cadence-window notification ~21 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. `docs/BUILD_LOG.md` is ~203KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-30 — Session 975 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 974, ~18 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..c272ece` (Session 974's own commit).
  `git log 6087a97..c272ece --oneline` showed only Sessions 965-974's own routine log commits;
  `git diff --stat 6087a97..c272ece` touched only `docs/BUILD_LOG.md` (533 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`c272ece`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 74 days old, 89th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-30T09:54:33Z`, ~18h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still well under the ~48h bar to expect a reaction or send
  a fresh one).

**No notification sent** — Session 969 sent the due cadence-window notification ~18 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. `docs/BUILD_LOG.md` is ~199KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-30 — Session 974 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 973, ~15 hours after Session 969's cadence-window notification. Nothing has changed in
that time, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..159adce` (Session 973's own commit).
  `git log 6087a97..159adce --oneline` showed only Sessions 965-973's own routine log commits;
  `git diff --stat 6087a97..159adce` touched only `docs/BUILD_LOG.md` (480 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`159adce`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 74 days old, 88th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-30T06:54:22Z`, ~15h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still far too soon to expect that in 15 hours).

**No notification sent** — Session 969 sent the due cadence-window notification ~15 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. `docs/BUILD_LOG.md` is ~195KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-30 — Session 973 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~12 hours after
Session 969's cadence-window notification. Nothing has changed in that time, so this session does
not re-send it. Scheduled prompt again asked for Phase 6 (synthetic statistical baseline over the
real racecard schema); re-confirmed already built and tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..4d16e79` (Session 972's own commit).
  `git diff --stat 6087a97..4d16e79` touched only `docs/BUILD_LOG.md` — no human action. Local
  `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from refs/heads/main`);
  fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical
  afterward (`4d16e79`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 74 days old, 87th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-30T03:54:29Z`, ~12h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still too soon to expect that in 12 hours).

**No notification sent** — Session 969 sent the due cadence-window notification ~12 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. `docs/BUILD_LOG.md` is ~192KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-30 — Session 972 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~9 hours after
Session 969's cadence-window notification. Nothing has changed in that time, so this session does
not re-send it. Scheduled prompt again asked for Phase 6 (synthetic statistical baseline over the
real racecard schema); re-confirmed already built and tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..00e418b` (Session 971's own commit).
  `git log 6087a97..00e418b --oneline` showed only Sessions 965-971's own routine log commits;
  `git diff --stat 6087a97..00e418b` touched only `docs/BUILD_LOG.md` (377 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`00e418b`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 74 days old, 86th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-30T00:54:31Z`, ~9h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still far too soon to expect that in 9 hours).

**No notification sent** — Session 969 sent the due cadence-window notification ~9 hours ago,
covering exactly this situation (PR #1 stale, Phase 6 exhausted, recommendation to merge/close the
PR and/or slow the cadence). Nothing concrete has changed since. Sending another now would be
noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. `docs/BUILD_LOG.md` is ~189KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-29 — Session 971 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 970, which itself fired ~6 hours after Session 969's cadence-window notification. Nothing
has changed in that time, so this session does not re-send it. Scheduled prompt again asked for
Phase 6 (synthetic statistical baseline over the real racecard schema); re-confirmed already built
and tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..6b2fa08` (Session 970's own commit).
  `git log 6087a97..6b2fa08 --oneline` showed only Sessions 965-970's own routine log commits;
  `git diff --stat 6087a97..6b2fa08` touched only `docs/BUILD_LOG.md` (324 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`6b2fa08`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 73 days old, 85th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-29T21:54:22Z`, ~6h after Session 969's
  firing/notification (`2026-12-29T15:54:27Z`). `updated_at` on the scheduled task is still
  `2026-09-08` — Jonathan has not touched the prompt or cadence since creation, and has not yet
  acted on Session 969's notification (still too soon to expect that in 6 hours).

**No notification sent** — Session 969 sent the due cadence-window notification 6 hours ago,
covering exactly this situation (PR #1 stale 73 days, Phase 6 exhausted, recommendation to
merge/close the PR and/or slow the cadence). Nothing concrete has changed since. Sending another
now would be noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (measured from Session 969's own
notification timestamp, 2026-12-29T15:54:27Z) — use the precise commit-timestamp method shown in
recent sessions each time, not session-count estimates. `docs/BUILD_LOG.md` is ~186KB after this
entry — well under the ~230-235KB threshold.

---

## 2026-12-29 — Session 970 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired exactly 3 hours after
Session 969, which sent the due cadence-window notification this same window. Nothing has changed
in those 3 hours, so this session does not re-send it. Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..26ec730` (Session 969's own commit).
  `git log 6087a97..26ec730 --oneline` showed only Sessions 965-969's own routine log commits;
  `git diff --stat 6087a97..26ec730` touched only `docs/BUILD_LOG.md` (270 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`26ec730`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 73 days old, 84th straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-29T18:54:27Z`, exactly 3h after Session
  969's firing (`2026-12-29T15:54:27Z`), which itself is when the cadence-window notification was
  sent. `updated_at` on the scheduled task is still `2026-09-08` — Jonathan has not touched the
  prompt or cadence since creation, and has not yet acted on Session 969's notification (too soon
  to expect that in 3 hours).

**No notification sent** — Session 969 sent the due cadence-window notification 3 hours ago,
covering exactly this situation (PR #1 stale 73 days, Phase 6 exhausted, recommendation to
merge/close the PR and/or slow the cadence). Nothing concrete has changed since. Sending another
now would be noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 969's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (same bar Session 969 used, measured from
Session 969's own notification timestamp this time) — use the precise commit-timestamp method
shown in recent sessions each time, not session-count estimates. `docs/BUILD_LOG.md` is ~182KB
after this entry — well under the ~230-235KB threshold.

---

## 2026-12-29 — Session 969 (autonomous overnight, cloud routine)

**Re-verification only, no code change — fresh cadence-window notification sent this session
(see below), per Session 968's own explicit plan.** Fired ~3 hours after Session 968. Scheduled
prompt again asked for Phase 6 (synthetic statistical baseline over the real racecard schema);
re-confirmed already built and tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty, checked first per the scheduled prompt's correction. Did
  not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..0283a4d` (Session 968's own commit).
  `git log 6087a97..0283a4d --oneline` showed only Sessions 965-968's own routine log commits;
  `git diff --stat 6087a97..0283a4d` touched only `docs/BUILD_LOG.md` (214 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`0283a4d`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes).
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0 review
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 73 days old, 83rd straight session
  confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-29T15:54:27Z`. Session 953's
  cadence-window notification commit was `2026-12-27T15:57:35Z` — gap is **~47h57m**, right at
  Session 967/968's predicted edge of the ~48h bar Session 960 set. Per Session 968's own explicit
  instruction ("if this firing is at or after ~2026-12-29T15:54Z, send the fresh cadence-window
  notification without deferring again — do not repeat the 'almost there' judgment a third
  time"), this firing meets that mark, so the notification was sent rather than deferred further.

**Notification sent this session.** Sent a fresh cadence-window notification: PR #1 has now sat
open, unmerged, with zero comments and zero review activity for 73 days (since 2026-10-17); Phase
6 (the synthetic statistical baseline, the only work this scheduled task can do without live
credentials in this environment) has been complete and re-verified unchanged for 83 consecutive
3-hourly firings since Session 139; and the ~48h quiet window since the last notification
(Session 953) has now elapsed with no action from Jonathan. Recommended again that Jonathan either
merge/close PR #1 or reduce/pause this scheduled task's `54 */3 * * *` cadence, since further
firings before one of those happens will keep producing the same no-op re-verification.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or this session's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes, or until a comparable ~48h+
quiet window elapses again with nothing from Jonathan (same bar as used here) — don't restart the
"almost there" deferral pattern; use the precise commit-timestamp method shown above each time.
`docs/BUILD_LOG.md` is ~179KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-29 — Session 968 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 967. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..442cd35` (Session 967's own commit).
  `git log 6087a97..442cd35 --oneline` showed only Sessions 965-967's own routine log commits;
  `git diff --stat 6087a97..442cd35` touched only `docs/BUILD_LOG.md` (160 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`442cd35`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, `updated_at`
  unchanged since 2026-10-17T17:55 — now 73 days old, 82nd straight session confirming zero
  movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-29T12:54:35Z`. Session 953's
  cadence-window notification commit was `2026-12-27T15:57:35Z` — gap is **~44h57m**, exactly as
  Session 967 predicted for this firing, still short of the ~48h bar Session 960 set. The next
  firing (~15:54Z, ~47h57m) is right at the edge per Session 967's estimate; the one after that
  (~18:54Z, ~50h57m) clearly crosses it — holding for one of those per the plan already laid out,
  rather than re-deriving it.

**No notification sent** — gap since Session 953's cadence-window notification is ~44h57m, still
marginally short of the ~48h bar, and nothing concrete has changed (same PR state, same Phase 6
baseline, same missing credentials). Per Session 967's own timing plan, the firing after next
(~18:54Z today) clearly crosses 48h — that is the latest point at which this should not be
deferred again.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise, if the gap since Session 953 has clearly reached ~48h (i.e. this firing is at or after
~2026-12-29T15:54Z), send the fresh cadence-window notification without deferring again — do not
repeat the "almost there" judgment a third time. `docs/BUILD_LOG.md` is ~171KB after this entry —
well under the ~230-235KB threshold.

---

## 2026-12-29 — Session 967 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 966. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..5d1146c` (Session 966's own commit,
  plus Session 965's underneath it). `git log 6087a97..5d1146c --oneline` showed only Sessions
  965-966's own routine log commits; `git diff --stat 6087a97..5d1146c` touched only
  `docs/BUILD_LOG.md` (109 insertions) — no human action. Local `main` branch ref had again
  reverted to stale `6087a97` (`HEAD detached from refs/heads/main`); fixed with `git checkout -B
  main origin/main`. `git rev-parse HEAD main origin/main` identical afterward (`5d1146c`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1`): still open, unmerged, `mergeable_state: unknown`, 0 comments, 0
  review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 73 days old, 81st straight
  session confirming zero movement since the last substantive notification (Session 873).
- `get_trigger`: `last_fired_at` this session `2026-12-29T09:54:22Z`. Session 953's
  cadence-window notification commit was `2026-12-27T15:57:35Z` — gap is **~41h57m**, still short
  of the ~48h bar Session 960 set. The next firing (~12:54Z, ~44h57m gap) is still short; the one
  after (~15:54Z, ~47h57m) is right at the edge; the firing after that (~18:54Z, ~50h57m) clearly
  crosses it — consistent with Session 966's estimate of ~Session 969-970.

**No notification sent** — gap since Session 953's cadence-window notification is ~42 hours,
still short of the ~48h bar, and nothing concrete has changed (same PR state, same Phase 6
baseline, same missing credentials).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise, use the precise timestamp method above (Session 953's commit time vs. this firing's
`last_fired_at`) and send the fresh cadence-window notification once the gap clearly reaches
~48h (expected around Session 969-970). `docs/BUILD_LOG.md` is ~167KB after this entry — well
under the ~230-235KB threshold.

---

## 2026-12-29 — Session 966 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 965. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `6087a97..725e557` (Session 965's own commit).
  `git log 6087a97..725e557 --oneline` showed only Session 965's own routine log commit; `git diff
  --stat 6087a97..725e557` touched only `docs/BUILD_LOG.md` (49 insertions) — no human action.
  Local `main` branch ref had again reverted to stale `6087a97` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`725e557`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `commits?per_page=5`): still open, unmerged, `mergeable_state:
  unknown`, 0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 73
  days old, 80th straight session confirming zero movement since the last substantive
  notification (Session 873), and the 13th session after Session 953's cadence-window
  notification. The 5 most recent commits on `main` are all Sessions 961-965's own routine log
  commits, authored by `Claude` — no human commit since Jonathan's last real one.
- `get_trigger` on this scheduled task: `created_at` 2026-09-07, `updated_at` 2026-09-08 —
  confirmed Jonathan has still never touched the scheduled prompt or its `54 */3 * * *` cadence
  since creation.
- Precisely timed the cadence-window gap using commit timestamps rather than session-count
  estimates: Session 953's notification commit is `2026-12-27T15:57:35Z`; this session fired at
  `2026-12-29T06:54:30Z` (per `get_trigger`'s `last_fired_at`) — a gap of **~38h57m**, not yet at
  the ~48h ("multiple days") bar Session 960 set. Still holding on that basis.

**No notification sent** — gap since Session 953's cadence-window notification is ~39 hours
(precisely timed from commit/fire timestamps this session, see above), still short of the ~48h
bar Session 960 set, and nothing concrete has changed (same PR state, same Phase 6 baseline, same
missing credentials). The next firing (~3h from now) will be ~42h — still short. The one after
that (~45h) still short. The notification becomes due around the firing ~48-51h after Session
953, i.e. roughly 3-4 more firings from this one (~Session 969-970), assuming nothing changes
before then.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise, use the precise timestamp method above (Session 953's commit time vs. this firing's
`last_fired_at`) rather than re-estimating from session counts, and send the fresh cadence-window
notification once the gap clearly reaches ~48h (expected around Session 969-970). `docs/BUILD_LOG.md`
is ~164KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-29 — Session 965 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 964. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `[up to date]` at `6087a97` (Session 964's own commit).
  `git rev-parse HEAD main origin/main` identical (`6087a97`) — no stale-ref fixup needed this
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
- PR #1 (`gh api pulls/1` + `commits -f per_page=5`): still open, unmerged, `mergeable_state:
  unknown`, 0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 73
  days old, 79th straight session confirming zero movement since the last substantive
  notification (Session 873), and the 12th session after Session 953's cadence-window
  notification (~39 hours ago).

**No notification sent** — Session 953 sent the due cadence-window notification ~39 hours ago
(12 sessions back); Session 960 set "multiple days" as the bar for a fresh one. ~39 hours (~1.6
days) is still short of that bar and nothing concrete has changed (same PR state, same Phase 6
baseline, same missing credentials), so this session holds rather than re-notify on the same
information. The gap is now close enough to "multiple days" that the next session or two should
check this threshold closely and send a fresh cadence-window notification once it is clearly
crossed (roughly 48h+ since Session 953, i.e. around Session 966-967).

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise, if the gap since Session 953 has reached ~48 hours (multiple days) with still nothing
from Jonathan, send a fresh cadence-window notification (same pattern as Session 953) rather than
holding again — this session judged ~39 hours still slightly short but close. `docs/BUILD_LOG.md`
is ~161KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-29 — Session 964 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 963. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..8d87d19` (Session 963's own commit).
  `git log 40f90ac..8d87d19 --oneline` showed only Sessions 950-963's own routine log commits;
  `git diff --stat 40f90ac..8d87d19` touched only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md`
  — no human action. Local `main` branch ref had again reverted to stale `40f90ac` (`HEAD detached
  from refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`8d87d19`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `commits?per_page=5`): still open, unmerged, `mergeable_state:
  unknown`, 0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 73
  days old, 78th straight session confirming zero movement since the last substantive
  notification (Session 873), and the 11th session after Session 953's cadence-window
  notification (~36 hours ago). The 5 most recent commits on `main` are all Sessions 959-963's own
  routine log commits, authored by `Claude` — no human commit since Jonathan's last real one.
- `get_trigger` on this scheduled task: `created_at` 2026-09-07, `updated_at` 2026-09-08 —
  confirmed Jonathan has still never touched the scheduled prompt or its `54 */3 * * *` cadence
  since creation.

**No notification sent** — Session 953 sent the due cadence-window notification ~36 hours ago
(11 sessions back); Session 960 set "multiple days" as the bar for a fresh one. ~36 hours is still
short of that bar and nothing concrete has changed (same PR state, same Phase 6 baseline, same
missing credentials), so this session holds rather than re-notify on the same information.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until the gap since Session 953 grows to multiple days (per
Session 960's bar — now ~36 hours, likely crossed within the next firing or two) or something
concrete changes. `docs/BUILD_LOG.md` is ~158KB after this entry — well under the ~230-235KB
threshold.

---

## 2026-12-28 — Session 963 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 962. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..a1e195e` (Session 962's own commit).
  `git log 53e8df5..a1e195e --oneline` showed only Session 962's own routine log commit; `git diff
  --stat 53e8df5..a1e195e` touched only `docs/BUILD_LOG.md` — no human action. Local `main` branch
  ref had again reverted to stale `40f90ac` (`HEAD detached from refs/heads/main`); fixed with
  `git checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical afterward
  (`a1e195e`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `commits?per_page=5`): still open, unmerged, `mergeable_state:
  unknown`, 0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 72
  days old, 77th straight session confirming zero movement since the last substantive
  notification (Session 873), and the 10th session after Session 953's cadence-window
  notification (~33 hours ago). The 5 most recent commits on `main` are all Sessions 958-962's own
  routine log commits, authored by `Claude` — no human commit since Jonathan's last real one.
- `get_trigger` on this scheduled task: `created_at` 2026-09-07, `updated_at` 2026-09-08 —
  confirmed Jonathan has still never touched the scheduled prompt or its `54 */3 * * *` cadence
  since creation.

**No notification sent** — Session 953 sent the due cadence-window notification ~33 hours ago
(10 sessions back); Session 960 set "multiple days" as the bar for a fresh one. ~33 hours is still
short of that bar and nothing concrete has changed (same PR state, same Phase 6 baseline, same
missing credentials), so this session holds rather than re-notify on the same information.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until the gap since Session 953 grows to multiple days (per
Session 960's bar — now ~33 hours, likely crossed by the next 1-2 firings) or something concrete
changes. `docs/BUILD_LOG.md` is ~154KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-28 — Session 962 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 961. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..53e8df5` (Session 961's own commit).
  `git log 2308591..53e8df5 --oneline` showed only Session 961's own routine log commit; `git diff
  --stat 2308591..53e8df5` touched only `docs/BUILD_LOG.md` — no human action. Local `main` branch
  ref had again reverted to stale `40f90ac` (`HEAD detached from refs/heads/main`); fixed with
  `git checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical afterward
  (`53e8df5`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `commits?per_page=5`): still open, unmerged, `mergeable_state:
  unknown`, 0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 72
  days old, 76th straight session confirming zero movement since the last substantive
  notification (Session 873), and the 9th session after Session 953's cadence-window
  notification (~27 hours ago). The 5 most recent commits on `main` are all Sessions 957-961's own
  routine log commits, authored by `Claude` — no human commit since Jonathan's last real one.

**No notification sent** — Session 953 sent the due cadence-window notification ~27 hours ago (9
sessions back); Session 960 set "multiple days" as the bar for a fresh one. ~27 hours is still
well short of that bar and nothing concrete has changed (same PR state, same Phase 6 baseline,
same missing credentials), so this session holds rather than re-notify on the same information.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until the gap since Session 953 grows to multiple days (per
Session 960's bar) or something concrete changes. `docs/BUILD_LOG.md` is ~151KB after this entry —
well under the ~230-235KB threshold.

---

## 2026-12-28 — Session 961 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 960. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..2308591` (Session 960's own commit).
  `git log 19cc333..2308591 --oneline` showed only Session 960's own routine log commit; `git diff
  --stat 19cc333..2308591` touched only `docs/BUILD_LOG.md` — no human action. Local `main` branch
  ref had again reverted to stale `40f90ac` (`HEAD detached from refs/heads/main`); fixed with
  `git checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical afterward
  (`2308591`).
- `src/models/` unchanged (byte-identical sizes): `model0_market_baseline.py` (5,446 bytes),
  `model1_logistic_baseline.py` (18,901 bytes — labeled synthetic/non-predictive baseline against
  real field names/formats: `official_rating` int, `draw` int, `recent_form` string like
  `"1582F3"`, per-runner probability summing to ~1.0 per race), `model2_gradient_boosting.py`
  (11,776 bytes), `model2_hyperparameter_sweep.py` (6,077 bytes). `grep -rc "TODO\|FIXME\|XXX"
  src/ scripts/ tests/ db/` → sum 0.
- Full suite run fresh: `bash db/setup_local_postgres.sh` + `python3 db/init_db.py` (15 tables) +
  `python3 -m pip install -r requirements.txt` + `python3 -m pytest tests/ -q` →
  **576/576 passed**.
- PR #1 (`gh api pulls/1` + `issues/1/comments`): still open, unmerged, `mergeable_state:
  unknown`, 0 comments, 0 review comments, `updated_at` unchanged since 2026-10-17T17:55 — now 72
  days old, 75th straight session confirming zero movement since the last substantive
  notification (Session 873), and the 8th session after Session 953's cadence-window
  notification (~24 hours ago). `gh api commits?per_page=5`: the 5 most recent commits on `main`
  are all Sessions 957-960's own routine log commits, authored by `Claude` — no human commit since
  Jonathan's last real one.

**No notification sent** — Session 953 sent the due cadence-window notification ~24 hours ago
(8 sessions back), and nothing concrete has changed since (same PR state, same Phase 6 baseline,
same missing credentials). Session 960 judged ~21 hours too soon to repeat it and set "multiple
days" as the bar for a fresh one; ~24 hours still falls short of that bar, so this session holds
too rather than re-notify on the same information.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until the gap since Session 953 grows to multiple days (per
Session 960's bar) or something concrete changes. `docs/BUILD_LOG.md` is ~148KB after this entry —
well under the ~230-235KB threshold.

---

## 2026-12-28 — Session 960 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 959. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..19cc333` (Session 959's own commit).
  `git log 40f90ac..19cc333 --oneline` showed only Sessions 950-959's own routine log commits;
  `git diff --stat 40f90ac..19cc333` touched only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md`
  — no human action. Local `main` branch ref had again reverted to stale `40f90ac` (`HEAD detached
  from refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`19cc333`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 72 days old, 74th straight session
  confirming zero movement since the last substantive notification (Session 873), and the 7th
  session after Session 953's cadence-window notification.

**No notification sent** — Session 953 sent one covering exactly this situation (stale PR #1,
exhausted Phase 6 work, suggestion to merge/close the PR and/or slow the cadence) 7 sessions ago
(~21 hours). Nothing concrete has changed since then. Sending another now would be noise, not
signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes; do not treat the mere passage
of more 3-hourly cycles as grounds for a fresh notification when Session 953's is still fresh. If
the gap since Session 953 grows to multiple days with still nothing from Jonathan, a fresh
cadence-window notification (same pattern as Session 953 itself) becomes reasonable again — this
session judged ~21 hours too soon to repeat it. `docs/BUILD_LOG.md` is ~144KB after this entry —
well under the ~230-235KB threshold.

---

## 2026-12-28 — Session 959 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 958. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..74bca5e` (Session 958's own commit,
  which also archived further history into `docs/BUILD_LOG_ARCHIVE.md`). `git log
  40f90ac..74bca5e --oneline` showed only Sessions 950-958's own routine log commits; `git diff
  --stat 40f90ac..74bca5e` touched only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md` — no human
  action. Local `main` branch ref had again reverted to stale `40f90ac` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`74bca5e`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 72 days old, 73rd straight session
  confirming zero movement since the last substantive notification (Session 873), and the 6th
  session after Session 953's cadence-window notification.

**No notification sent** — Session 953 sent one covering exactly this situation (stale PR #1,
exhausted Phase 6 work, suggestion to merge/close the PR and/or slow the cadence) 6 sessions ago
(~18 hours). Nothing concrete has changed since then. Sending another now would be noise, not
signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes; do not treat the mere passage
of more 3-hourly cycles as grounds for a fresh notification when Session 953's is still fresh and
unanswered. `docs/BUILD_LOG.md` is ~140KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-28 — Session 958 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 957. Nothing has changed. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..480f8fd` (Session 957's own commit).
  `git diff --stat 40f90ac..480f8fd` touched only `docs/BUILD_LOG.md`/`docs/BUILD_LOG_ARCHIVE.md`
  (the Session 956 archive move) — no human action. Local `main` branch ref had again reverted to
  stale `40f90ac` (`HEAD detached from refs/heads/main`); fixed with `git checkout -B main
  origin/main`. `git rev-parse HEAD main origin/main` identical afterward (`480f8fd`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 72 days old, 72nd straight session
  confirming zero movement since the last notification (Session 873), and the 5th session after
  Session 953's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.
- `get_trigger` on this scheduled task: `created_at` 2026-09-07, `updated_at` 2026-09-08 —
  confirmed Jonathan has still never touched the scheduled prompt or its `54 */3 * * *` cadence
  since creation.

**No notification sent** — Session 953 sent one covering exactly this situation (stale PR #1,
exhausted Phase 6 work, suggestion to merge/close the PR and/or slow the cadence) 5 sessions ago.
Nothing concrete has changed since then. Sending another now would be noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes; do not treat the mere passage
of more 3-hourly cycles as grounds for a fresh notification when Session 953's is still fresh and
unanswered. `docs/BUILD_LOG.md` is ~137KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-28 — Session 957 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification.** Fired ~3 hours after
Session 956. Nothing has changed since. Scheduled prompt again asked for Phase 6 (synthetic
statistical baseline over the real racecard schema); re-confirmed already built and tested
(~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..cd391e3` (Session 956's own commit,
  which also archived Sessions 892-920). `git log 40f90ac..cd391e3 --oneline` showed only Sessions
  950-956's own routine log commits; `git diff --stat 40f90ac..cd391e3` touched only
  `docs/BUILD_LOG.md` and `docs/BUILD_LOG_ARCHIVE.md` — no human action. Local `main` branch ref
  had again reverted to stale `40f90ac` (`HEAD detached from refs/heads/main`); fixed with `git
  checkout -B main origin/main`. `git rev-parse HEAD main origin/main` identical afterward
  (`cd391e3`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 72 days old, 71st straight session
  confirming zero movement since the last substantive notification (Session 873), and the 4th
  session after Session 953's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.

**No notification sent** — Session 953 sent one covering exactly this situation (stale PR #1,
exhausted Phase 6 work, suggestion to merge/close the PR and/or slow the cadence) 4 sessions ago.
Nothing concrete has changed since then. Sending another now would be noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes; do not treat the mere passage
of more 3-hourly cycles as grounds for a fresh notification when Session 953's is still fresh and
unanswered. `docs/BUILD_LOG.md` is ~133KB after this entry — well under the ~230-235KB threshold.

---

## 2026-12-28 — Session 956 (autonomous overnight, cloud routine)

**Re-verification only, no code change — holding, no notification. Also archived Sessions
892-920 to `docs/BUILD_LOG_ARCHIVE.md` this session (see top-of-file note above).** Nothing has
changed since Session 955 (committed 2026-12-27). Scheduled prompt again asked for Phase 6
(synthetic statistical baseline over the real racecard schema); re-confirmed already built and
tested (~Session 139), unchanged.

- `env | grep -i THERACINGAPI` → empty (exit 1), checked first per the scheduled prompt's
  correction. Did not attempt `collect_racecards.py`/`collect_weather.py`.
- `git fetch origin main -v`: `origin/main` moved `40f90ac..f1df392` (Session 955's own commit).
  `git log 40f90ac..f1df392 --oneline` showed only Sessions 950-955's own routine log commits;
  `git diff --stat 40f90ac..f1df392` touched only `docs/BUILD_LOG.md` (315 insertions) — no human
  action. Local `main` branch ref had again reverted to stale `40f90ac` (`HEAD detached from
  refs/heads/main`); fixed with `git checkout -B main origin/main`. `git rev-parse HEAD main
  origin/main` identical afterward (`f1df392`).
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
  comments, `updated_at` unchanged since 2026-10-17T17:55 — now 72 days old, 70th straight session
  confirming zero movement since the last notification (Session 873), and the 3rd session after
  Session 953's cadence-window notification.
- `docs/BUILD_LOG_LOCAL.md` tail re-read directly: unchanged, most recent human-authored entry
  still the 2026-09-30 Smarkets/results fix.
- Archived Sessions 892-920 verbatim to `docs/BUILD_LOG_ARCHIVE.md` (straight text move, no
  rewriting) once this file crossed the ~230-235KB watch threshold (was ~228KB after Session
  955's entry, same threshold flagged as approaching since Session 857). Live file is ~106KB
  after this entry.

**No notification sent** — Session 953 sent one covering exactly this situation (stale PR #1,
exhausted Phase 6 work, suggestion to merge/close the PR and/or slow the cadence) 2 sessions ago.
Nothing concrete has changed since then. Sending another now would be noise, not signal.

**Still blocked (unchanged, Mac-only):** Betfair Delayed App Key (Phase 4, untested live); Racing
API results tier (not pursuing). Racecard/weather collection remains Mac-only — the cloud routine
environment has no `THERACINGAPI_USERNAME`/`THERACINGAPI_PASSWORD`, confirmed directly this
session.

**Next session:** `git fetch origin main -v` first. If Jonathan has updated the scheduled prompt or
acted on PR #1 (or Session 953's notification), act on that — it supersedes everything above.
Otherwise hold without re-notifying until something concrete changes; do not treat the mere passage
of more 3-hourly cycles as grounds for a fresh notification when Session 953's is still fresh and
unanswered. `docs/BUILD_LOG.md` is ~106KB after this entry — freshly archived, well under the
~230-235KB threshold again.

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

