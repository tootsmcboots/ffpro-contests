# NHL projections for FFPro

Put NHL slate projection CSVs in this folder, named `<YYYY-MM-DD>_<site>_<slate>.csv` (site = `dk` or `fd`),
e.g. `nhl/2026-12-13_dk_main.csv`.

Format: see [`../SPEC.md`](../SPEC.md). Header must be exactly:

    sport,site,slate_id,slate_name,player_name,player_id,team,opponent,position,salary,projection,ownership,ceiling,floor,game_time,status

`TEMPLATE.csv` shows the header plus 2 rows of **example data (not real players)**. Do not add a manifest entry in
`../contests.json` for these files until the FFPro app supports NHL; the current app only reads PGA JSON.
