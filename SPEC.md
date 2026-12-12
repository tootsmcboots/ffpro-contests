# FFPro multi-sport projection file spec (v1)

This is the shared format that the sport bots (NFL, NHL, PGA/golf) use to hand slate projections to the FFPro app.
The app reads `contests.json` from `https://tootsmcboots.github.io/ffpro-contests/contests.json`.

> **Status:** the FFPro app (version 1.2) only reads the **PGA JSON** golfer format. It cannot read these CSVs yet, and it
> has no NFL or NHL roster rules. Until a multi-sport app build ships, push CSVs into `nfl/` and `nhl/` but
> **do not add manifest entries for them** (see [Manifest](#manifest-contestsjson)).
> **Never edit or rename the existing PGA files** (`golfers-grant-thornton-2026.json`) or their manifest entry.

## 1. File naming

    <sport>/<YYYY-MM-DD>_<site>_<slate>.csv

- `<sport>`: folder, lowercase: `nfl`, `nhl`, `pga` (golf is optional; see section 6).
- `<YYYY-MM-DD>`: the slate date (the first game day), in US Eastern time.
- `<site>`: `dk` or `fd`. One file per site, because salaries, IDs and scoring differ by site.
- `<slate>`: short lowercase slug with hyphens, e.g. `main`, `early`, `afternoon`, `turbo`, `snf`, `mnf`.

Examples: `nfl/2026-12-13_dk_main.csv`, `nfl/2026-12-13_fd_main.csv`, `nhl/2026-12-12_dk_main.csv`.

To update projections, overwrite the same file and commit. To retire a slate, leave the file and remove its manifest entry (later).

## 2. CSV format

- UTF-8 (no BOM), comma-separated, RFC 4180 quoting (wrap a field in double quotes if it contains a comma or quote).
- First line is the header, exactly as below, lowercase, in this order. One row per player.
- Use LF or CRLF line endings. No trailing blank columns. Decimal point `.`.
- Blank is allowed only in optional columns.

### Header

    sport,site,slate_id,slate_name,player_name,player_id,team,opponent,position,salary,projection,ownership,ceiling,floor,game_time,status

| Column | Req | Meaning |
|---|---|---|
| `sport` | yes | `nfl`, `nhl`, `pga`. Same for every row in the file. |
| `site` | yes | `DK` or `FD`. Same for every row. |
| `slate_id` | yes | Stable unique id for this slate+site, e.g. `nfl-2026-12-13-dk-main`. Same for every row. This is the manifest `id`. |
| `slate_name` | yes | Display name, e.g. `NFL Week 15 Main`. Same for every row. |
| `player_name` | yes | Player name as the site lists it (used in exports). For a team defense use the site's label, e.g. `Eagles`. |
| `player_id` | yes | The site's player ID **for this slate**: DraftKings ID (e.g. `41234567`), or the full FanDuel ID exactly as FanDuel shows it (`slate-player`, e.g. `99999-8000001`). Unique within the file. |
| `team` | yes | Team abbreviation, e.g. `PHI`, `EDM`. |
| `opponent` | yes | Opponent abbreviation. Prefix `@` if the player's team is away is optional; plain abbreviation is fine. |
| `position` | yes | Eligible positions, separated by `/` if more than one, e.g. `WR`, `C/W`, `W/D`. NFL: `QB RB WR TE DST` (FD defenses: `DEF` or `DST`, both accepted). NHL: `C W D G`. Golf: `G`. |
| `salary` | yes | Integer salary on that site, e.g. `7200`. No `$` or commas. |
| `projection` | yes | Projected fantasy points **under that site's scoring** (DK and FD score differently). |
| `ownership` | no | Projected ownership percent, 0-100 (e.g. `12.5`). |
| `ceiling` | no | Upside projection (same units as `projection`). |
| `floor` | no | Downside projection. |
| `game_time` | no | Game start, ISO 8601 with offset, e.g. `2026-12-13T13:00:00-05:00`. |
| `status` | no | Injury/availability: `OUT`, `IR`, `D` (doubtful), `Q` (questionable), `GTD`, or blank if active. Players marked `OUT`/`IR` should be left out or given projection 0. |

Extra columns at the end are allowed and ignored.

### Example

    sport,site,slate_id,slate_name,player_name,player_id,team,opponent,position,salary,projection,ownership,ceiling,floor,game_time,status
    nfl,DK,nfl-2026-12-13-dk-main,NFL Main,Example Quarterback,40000001,PHI,DAL,QB,7200,21.4,9.5,30.2,14.0,2026-12-13T13:00:00-05:00,
    nfl,DK,nfl-2026-12-13-dk-main,NFL Main,Example Receiver,40000002,DAL,@PHI,WR,6100,15.8,14.0,25.0,8.5,2026-12-13T13:00:00-05:00,Q

Templates: [`nfl/TEMPLATE.csv`](nfl/TEMPLATE.csv), [`nhl/TEMPLATE.csv`](nhl/TEMPLATE.csv).

### Checklist before pushing

- Header matches exactly; every row has the same `sport`, `site`, `slate_id`.
- Every `player_id` is filled, unique, and is the ID for this site and slate.
- `salary` and `projection` are numbers; `projection` uses that site's scoring.
- Positions use the codes above.
- The file is public: no private data, keys or tokens.

## 3. Manifest (contests.json)

The app parses `{"contests": [ ... ]}`. Current shape (PGA, live):

```json
{
  "contests": [
    {
      "id": "grant-thornton-dk",
      "name": "Grant Thornton · DK Main",
      "detail": "Duos · DraftKings only",
      "sites": ["draftkings"],
      "url": "golfers-grant-thornton-2026.json"
    }
  ]
}
```

Fields the app reads today: `id` (unique; same id replaces an older contest), `name` (button text), `detail` (optional small line),
`sites` (optional, `"draftkings"` / `"fanduel"`), `file` (bundled file name), `url` (remote file, relative to `contests.json` or absolute https),
`hidden` (optional, `true` hides the contest).

Planned multi-sport entry (add `"sport"`):

```json
{
  "id": "nfl-2026-12-13-dk-main",
  "name": "NFL Main · DK",
  "detail": "Classic · DraftKings",
  "sport": "nfl",
  "sites": ["draftkings"],
  "url": "nfl/2026-12-13_dk_main.csv"
}
```

`"sport"`: **the current app tolerates it.** `ContestEntry` uses Swift's synthesized `Decodable`, which ignores keys it does not
know, so an extra `sport` field does not break current PGA loading. (The current app ignores the value, it does not use it.)

**But do not add CSV entries to `contests.json` yet.** The app downloads every contest's file and parses it as PGA golfer JSON
(`GolferFileLoader`). A CSV fails that check, so the button would show "couldn't be read". Also, the relative `url` in a subfolder
(e.g. `nfl/...`) resolves fine, but the file content is the problem. Add entries only after the app build that reads CSV and knows the sport.

## 4. Roster rules (classic)

| Sport | Site | Roster | Salary cap | Team/game limits |
|---|---|---|---|---|
| NFL | DK | QB, RB, RB, WR, WR, WR, TE, FLEX (RB/WR/TE), DST (9) | $50,000 | At least 2 games |
| NFL | FD | QB, RB, RB, WR, WR, WR, TE, FLEX (RB/WR/TE), DEF (9) | $60,000 | At most 4 per team, at least 3 teams |
| NHL | DK | C, C, W, W, W, D, D, G, UTIL (C/W/D) (9) | $50,000 | At least 3 teams (goalie not counted) |
| NHL | FD | C, C, W, W, D, D, UTIL, UTIL, G (9) | $55,000 | At most 4 per team, at least 3 teams |
| PGA | DK | G, G, G, G, G, G (6) | $50,000 | None |
| PGA | FD | G x7 (7); only the best 6 of 7 scores count | $60,000 | None |

NHL UTIL never takes a goalie. Showdown / single-game slates are out of scope for v1.

Sources checked Dec 11, 2026: DFS Hero supported-sports table and NHL help page; DFS Studio "DraftKings vs FanDuel lineup rules". PGA rules are as implemented in the app (`Site.rosterSize`, `Site.salaryCap`, `dropsLowestGolfer`).

## 5. Who does what

- NFL bot, NHL bot, golf bot: write their CSVs in this format and push them to their sport folder.
- FFPro / OptoBot: checks files against this spec, maintains `contests.json`, and builds the multi-sport app.

## 6. PGA / golf

PGA stays on the existing JSON format (`tournament` + `golfers` with `name`, `dk_id`, `fd_id`, `dk_salary`, `fd_salary`, `projection`, ...).
A golf bot may also publish the CSV format above (`pga/<date>_<site>_<slate>.csv`, one file per site) for consistency, but it must not replace the JSON files the live app uses.

## Projection workflow (set by TootsMcBoots, 2026-12-11)

1. **Who does what.** Each sport bot (NHL: Guenther, NFL: JoeyB, and any future bots) builds **base** projections only. OptoBot finalizes them for the optimizer and pushes them to this repo. Sport bots **do not push to GitHub**. They hand off CSVs on the shared computer:
   - NFL: `/workspace/nfl-projections/nfl/`
   - NHL: `/workspace/nhl-projections/nhl/`
2. **How base projections are built (Vegas-driven).**
   1. Pull game moneylines, game totals and player props.
   2. Remove the vig to get the true implied probabilities.
   3. Convert those probabilities into expected stats.
   4. Score the expected stats with each site's own DraftKings and FanDuel rules, bonuses included, to get fantasy points. Do DK and FD separately.
   5. If a player has no props, fall back to their share of the team's implied total.
   6. **Never invent odds or stats.** If a number isn't available, leave the player out or flag them.
