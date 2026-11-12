# KJM GPS Conditions — RESUME HERE

Written 12 Nov 2026 17:35 CST. Read this, then `HANDOFF.md` ("Where it stands" and "Still open" at the top, then sections 8–11).

**What it is:** "Is today a good day to run GPS?" for KJM's RTK work. An A–F grade per hour and per day, twice over (FDOT network RTK, and the crew's own base + rover), from NOAA space weather, satellite health, satellite geometry and NWS local weather. Learn mode (on by default) explains every part in plain words; a Weather & RTK area and 10 crew quizzes teach the field side.

**Live:** 1.4.0 since 6 Nov 2026 09:22 CST, `Dropbox\Apps\KJM GPS Conditions\`, port 5560. App code from commit `0510337`; later docs-only redeploys re-stamp `release.json` with their own commit (app files unchanged). Re-check before saying so: `app\app.py` APP_VERSION, `app\release.json`, last line of `help\deploys.log`.

**Code:** this git repo (GitHub `kdmonie-netizen/laughing-waffle`, branch `claude/gps-conditions-dashboard-c7d20v`). On the owner's PC: `C:\Users\kdmon\OneDrive\Desktop\New Apps\gps-conditions-dashboard`. **`git fetch` first**: cloud sessions push here too.

**Rules that bit before:**
- Ship only with `python -B desktop/package_to_dropbox.py` (dry run, remove 0) then `--go`, and only on the owner's own typed go-ahead. Never hand-edit the Dropbox copy.
- Bump `desktop/app.py` APP_VERSION and `package.json` version together, as the last edit, for any app-file change.
- NAVCEN's GPS advisory keeps stale "unusable" lines; the Satellite Outage File is the authority (HANDOFF §9). Don't simplify `public/js/health.js`.
- GLONASS IAC refuses scripts: link only, never work around it.
- The NASA key is the owner's sign-up, not ours.
- Push from a visible terminal (`git push`); Git Credential Manager may open a browser "Authorize" page.

**Tests:** `npm test`; `python -B -m unittest discover -s desktop/tests`; browser smoke `SMOKE_URL=http://127.0.0.1:5569/ node test/e2e/smoke.mjs storm|quiet` (needs Playwright on NODE_PATH and `PW_CHANNEL=chrome`; HANDOFF §6).

**Open:** the seven items under "Still open" in HANDOFF.md. Nothing is half-built or waiting to deploy as of 12 Nov.
