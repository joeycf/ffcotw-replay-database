## ⚠ ACTION REQUIRED

1 self-expiring gate(s) are due:

- **patch-table** (stale-patch-table, due 2026-10-19)
  The newest patch in scripts/patches.ts is 3.3.2, 41 days old (threshold 40). Run `npm run data:patch-check` against SNK's own news CMS — not the Steam feed, which stopped carrying version posts at Ver 1.1.7. If a patch shipped and is not in the table, every replay since is filed under the previous token: it renders, it filters, and it is wrong. If genuinely nothing shipped, that is fine — this warning costs one command.


## ⚠ AN UNRELEASED FIGHTER MAY HAVE SHIPPED

- **laocorn** appears in parser residue. Promote it — see scripts/expiries.ts.

# CotW pipeline report

- **5382** published records · **2323** players · **33** fighters
- **689** pending review item(s) — absent from the site, never guessed
- **0** duplicate id(s) resolved by intake precedence

## Per intake

| intake | raw uploads | CotW-marked | parsed | published |
| --- | ---: | ---: | ---: | ---: |
| fatalFuryReplays | 6847 | 1525 | 1480 | 1480 |
| wolfFgc | 2174 | 1518 | 1432 | 1432 |
| svcHighlights | 773 | 720 | 690 | 690 |
| ffCotwReplays | 798 | 797 | 674 | 674 |
| bestOfSnk | 589 | 301 | 280 | 280 |
| cotwReplays | 193 | 193 | 163 | 163 |
| nomiiAegis | 431 | 400 | 169 | 169 |
| bestOfFgc | 1518 | 368 | 343 | 343 |
| dildilFatalFury | 2768 | 2020 | 23 | 23 |
| evoEvents | 2838 | 103 | 0 | 0 |
| replayTheater | — | — | — | 128 |

## Tournament placements — Liquipedia Tier 1–2, CC BY-SA 3.0

84 events with placements read; 46 of 2323 registry players carry a title (65 wins). 19 placed names are not in the registry yet — they are featured the day a replay of theirs is ingested, unless listed below as needing a human.

**Titled:** `xiaohai` 9W/1R · `el-maza` 5W/4R · `go1` 6W/3R · `didimokof` 3W/3R · `darkangel` 4W/1R · `nemo` 1W/4R · `poongko` 1W/4R · `score` 2W/3R · `fenritti` 2W/2R · `kindevu` 0W/4R · `kojikog` 2W/2R · `laggia` 3W/1R · `zjz` 2W/2R · `abao` 2W/1R · `kula` 3W/0R · `lokof` 1W/2R · `reynald` 0W/3R · `thegio` 1W/2R · `abuomar` 1W/1R · `basher` 1W/1R · `dai` 1W/1R · `frezzer` 2W/0R · `neku` 1W/1R · `pangma` 2W/0R · `shadow-x` 1W/1R · `sharkurien` 0W/2R · `tamago` 1W/1R · `alex` 0W/1R · `alfinete` 1W/0R · `alioune` 0W/1R · `arusu` 0W/1R · `boros` 0W/1R · `cientifikof` 1W/0R · `diaphone` 1W/0R · `iceskyrain` 0W/1R · `javier-yagami` 0W/1R · `kaiser666` 1W/0R · `leffen` 0W/1R · `mok` 1W/0R · `monib` 0W/1R · `pida` 0W/1R · `rigosam` 0W/1R · `rondun` 0W/1R · `seis-mx` 1W/0R · `sosicknashfan` 1W/0R · `xyzzy` 1W/0R

**Need a human** (data/tournament-aliases.json — an id, or `null` to ignore):

- `ET` (page E.T.) — too-short: under three alphanumerics — add an alias row to confirm; 3 title(s), latest BeePro Cup 2025
- `RB` (page RB) — too-short: under three alphanumerics — add an alias row to confirm; 1 title(s), latest SWC 2025 Online Round: East Asia #2

**Weak matches** (short display-name key — confirm or `null` them):

- `ALEX` → `alex` via name
- `Boros` → `boros` via name
- `Dai` → `dai` via name
- `iceskyrain` → `iceskyrain` via name
- `RonDun` → `rondun` via name

**Waiting for footage** (17): b_HAUNT, bar_barXII, Cicak ⁽ⁿᵒ ᵖᵃᵍᵉ⁾, Coach Steve, Dune, Gummy, H-DOPE, Hazz, K-TOP, Koopatj, MadoKula, mi2ha4, NaiWang, R.PunK, Redraven ⁽ⁿᵒ ᵖᵃᵍᵉ⁾, XiaoCai, yunwu

## Misses

- `no-marker` — 10984
- `vs-count` — 741
- `no-char` — 688
- `no-vs` — 542
- `no-handle` — 426
- `too-short` — 263
- `before-floor` — 30
- `slot-ambiguous` — 1

## Residue — text no roster span covered

A new nickname, a DLC fighter or an uploader typo surfaces here as a counted
line with its literal text, instead of vanishing into a silently shorter side.

- 59× `DildilFatalFury`
- 51× `Wolves HAYPERDEFENSE JUSTDEFENSE zero FRAMES COUNTER`
- 42× `Kaphwan ranqueadas Kim`
- 28× `Mirro`
- 21× `Early Access`
- 17× `Wolves show HAYPERDEFENSE JUSTDEFENSE zero FRAMES COUNTER HIT GURDCANCEL`
- 17× `Wolves TREINING HAYPERDEFENSE JUSTDEFENSE zero FRAMES COUNTER HIT GURDCAN`
- 16× `DildilFatalFury Assis DREAM`
- 16× `Wolves show HAYPERDEFENSE JUSTDEFENSE zero FRAMES COUNTER HIT GURD`
- 16× `Wolves HAYPERDEFENSE JUSTDEFENSE zero FRAMES COUNTER HIT`
- 16× `Wolves HAYPERDEFENSE JUSTDEFENSE zero FRAMES COU`
- 15× `Wolves TREINING HAYPERDEFENSE JUSTDEFENSE zero F`
- 14× `HAYPERDEFENSE JUSTDEFENSE zero FRAMES COUNTER HIT`
- 14× `Wolves HAYPERDEFENSE JUSTDEFENSE zero FRAMES COUNTE`
- 13× `DildilfatalFury Ruinha`
- 13× `TREINING TREINING`
- 12× `Dream DildilFatalFury Assis`
- 12× `DREAM DildilFatalFury Assis`
- 11× `Dream`
- 11× `Wolves TREINING HAWORD HAYPERDEFENSE JUSTDEFENSE`
- 10× `Treiening`
- 10× `DildilfatalFury TsukiGoose B Janet`
- 10× `Wolves TREINING SOUTH TOWN O CHEFE DA MAFIA HAYPERDEFE`
- 10× `Wolves TREINING HAYPERDEFENSE JUSTDEFENSE zero FRAMES COUN`
- 9× `Dream DildilfatalFury Assis`
- 8× `DildilfatalFury DllaKof Rankeada`
- 8× `Rankeadas`
- 8× `Wlfgang DildilFatalFury`
- 8× `Wolves TREINING HAYPERDEFENSE JUSTDEFENSE zero FRAMES`
- 8× `Wolves HAYPERDEFENSE JUSTDEFENSE zero FRAMES COUNTER HIT Alcateia Lobo`
- 8× `Wolves DildilFatalFury SNK SEMPRE`
- 7× `Treiening Kaphwan ranqueadas Kim`
- 7× `Rankeada DildilfatalFury`
- 7× `Dream DildilfatalFury Correia`
- 7× `DildilFatalFury Klebin`
- 6× `FT DildilfatalFury MarcosAssis`
- 6× `Treining Hayperdefense Justdefense counter hit zero frame especial move Ge`
- 6× `Mirro Dream DildilFatalFury Assis`
- 6× `HAYPERDEFENSE JUSTDEFENSE zero FRAME NO especial Move Haoshoukukem do Mr Kara`
- 6× `TREINING`
- … 1252 more

> Replay Theater: 149 dumped, 149 already known here, 0 candidates, 0 rebuilt, 128 carried (add-only), 128 total.

_Generated 2026-11-29T17:00:12.195Z_
