# Commands

| Command | Permission | What it does |
|---|---|---|
| `/season` or `/season get` | everyone | Shows the season and week (in its colour), the day of the season and the year; the date (month, day, moon); then one line each: weather (°C now, today's low and high, water, daylight hours), snow (whether it lies here, snow days a year), and dimmer lines for testing: climate, surroundings (blending) and climate zone |
| `/season set <season> [week]` | operators | Jumps to the start of that season (or its week, 1 to the season's number of weeks) this year, keeping the time of day |
| `/season add <days>` | operators | Moves the year forward, or back with a negative number |

Seasons: `spring`, `summer`, `autumn`, `winter`.

`/time set` with a time of day keeps the date. In [[Seasons#real-time|real time]], `/time set`, `/time add`,
`/season set` and `/season add` are refused (also through `/execute ... run`).
