# Kaarka Nolosha — notes for Claude

Owner: Dayib (GitHub `dayib123`). Talk to him in **Somali**, short and directive. He uses the app on an **iPhone 11 Pro Max**.
Live: https://dayib123.github.io/kaarka/ (GitHub Pages from `main`). Push changes straight to `main` — he does not upload files by hand.

## Files
- `index.html` — the whole app (HTML + CSS + JS in one file, ~1700 lines, very long lines). Use `grep -n` + `cut -c1-N`, never print whole lines.
- `sw.js` — service worker. **Bump the cache name** (`kaarka-vNN`) on every change, or the iPhone keeps the old version.
- `manifest.json`, `icon-*.png` — PWA.

## Code map (index.html)
- UI strings are written in **Somali**. Translation to English/Arabic is automatic via `const I18N=/*I18N_DATA*/{"x":{...},"t":{...}}`:
  `x` = exact text → [en, ar]; `t` = template with `{}` for tokens (times, `3h 5m`, numbers, dates) → `{0}`, `{1}`. **Every new Somali string needs an entry.** Edit it by parsing the JSON in Python, not by hand.
- Data: `days[d]` per date (`YYYY-MM-DD`): `s` = schedule marks (1 / 0.5 / 0), `x` = log entries `{t,c,s,e,m,d}`, `z` = sleep `{s,e}` (timestamps, stored under the night's date, see `nightOf`).
- `score(d)` — gained/lost from marks + log only.
- Time map: `slpGet()` (bedtime/wake, default 22:00 / 04:45), `sleepSegs(d)`, `awakeFn()`, `tsegs(d)`, `tday(d)` → `{g,l,u,o,sl,r,has,gap}`, `renderTM()`.
- Today card (`render()`) uses `tday(cur)`, so it matches the Time map.
- Log form `#addf`; edit = `xEdit(i)` / `xEdEnd()`; past-start guard = `xPastStart()`.
- Today tab card `#nuc` 🥗 Cunto & Biyo (Dec 2026, his gym/belly-fat plan: 77 kg, 171 cm, target 130 g protein, 3 L water): `NUM` = 4 meals [icon,title,food,g], `days[d].nu` = [0/1 ×4] eaten, `days[d].wa` = cups of 250 ml (goal 12), `days[d].kg` / `days[d].cm` = weight / waist; `renderNu()` (called in `render()`), 7-day strip (✓ = protein ≥120 g and water ≥10 cups), first→last weight/waist trend.
- Views: `go("maanta"|"diiwaan"|"horumar"|"lumay"|"dejin"|"jeeb"|"roadmap"|"dash")`.
- Dashboard (`#v-dash`, no tab: opened by the "📊 Dashboard" button under the Today header, or `#dash`): `rdash()` = today ring (gained share of gained+lost, `tday`), 6 tiles (salaad, gym, spent today, protein `nuP`, water `wa`, streak `rmAct`), 7-day gained/lost bars, money this month (`finMonth` income, `monthSpend`, `bud.m` budget, top `ECAT` categories), Qorshe plans (`pstat`), Roadmap 6 steps today, 7×5 prayer grid. Any `[data-dgo]` element opens that view.
- Roadmap tab (`#v-roadmap`): 6 steps of change from Sh. Mustafe Xaaji's lecture, meanings as Dayib heard them: Wacyi = Yool/Target, Niyad = Go'aan/Decision, Dadaal = Step by step, Is-xisaabin = Accountability, Deegaan = Environment (place + friends), Joogtayn = Consistency. The lecture has more chapters (Cutubka 2 Qoyska: Mas'uuliyad, Qudwo, Wada-hadal, Macne). Data `RMS` (steps) / `RMD` (old daily check); state `RM` in localStorage `kn_rm` `{done,notes,days,cur,goal,dec}` (dec = ⚖️ Go'aan, shown at the top; 🎯 Yool = his Qorshe `projects`, listed live by `rmGoal()` with `pstat()` progress, tap opens the plan; `goal` text is no longer shown). Dayib sees all 6 steps as linked to the rest of Kaarka. ⚖️ Niyad = his decisions already tracked in Kaarka, shown live for today by `rmDec()`: Salaad Challenge (`days[d].p`), time accounting (`days[d].x`), gym (`gymAt`/`gymAuto`), expenses (`days[d].e`); each row opens its tab. `dec` = extra free-text decision. Tab layout = the 6 steps in order, mostly live from Kaarka data: 1 🎯 Qorshe plans (`rmGoal`), 2 ⚖️ decisions today (`rmDec`), 3 🪜 Step by step = everything entered today (`rmAct(d)`: log x + schedule marks ≥0.5 + prayers prayed + expenses + environment taps) with a 7-day bar, 4 📋 Accountability = last 7 days gained/lost (`tday`), prayer on-time rate (`salStats`), gym days, 5 👥 Environment = his list of people/places marked +/− (`RM.envL`, default places) and daily taps `RM.env[date]`, weekly +/− balance (`rmEnv`), 6 🔁 Consistency = streak of days with any entry (`rmAct`), 21-day grid. The old manual 6-box daily check is no longer shown; the lesson and tasks are in the "📖 Casharka iyo hawlaha" details. `RM` is local only (not synced), included in backup as `rm`. Render: `rmGoal()`, `rmDec()`, `rmEnv()`, `rmStats()`, `rmPhase()`; `rmDaily()` is a no-op now.

## Dayib's rules (do not change without asking)
1. **Left (Hadhay)** = from now until bedtime only. 0 after he presses **Sleep now** — that ends the day's 24h.
2. **Lost (Lumay)** = marked ✗ + elapsed time he did not log + oversleep.
3. **Sleep (Hurdo)** = from the moment he presses **Sleep now** until **04:45**. Sleep after 04:45 (until **Wake up now**) = **Lost** ("hurdo dheeraad"). Before he presses, the planned bedtime is used.
4. A log entry for the **future** reduces **Left**, never past Lost.
5. Logging something that is still running with a **start time in the past** is not allowed: show a short message ("⛔ Waqti tagay dib uma soo laabanayo") and move the start to now. Fully past entries (things he did earlier) are allowed.
6. Every log entry can be edited (✎).

## How to work
1. Patch with small Python replace scripts (assert each old text occurs once).
2. `node --check` the extracted `<script>` code.
3. Test the logic in headless Chromium (Playwright, `timezone_id="Africa/Mogadishu"`, `page.clock.install`).
4. Bump `sw.js`, commit, push to `main`.
5. Tell him in Somali what changed, and to close and reopen the app.
