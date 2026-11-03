# Seasons

The year has four seasons, **Spring**, **Summer**, **Autumn** and **Winter**, each split into an **early**, **mid** and
**late** part. A season lasts 42 days by default (`days_per_season`), so a year is 168 days.

Only the Overworld has seasons.

| Spring | Summer |
|:---:|:---:|
| ![Spring](images/season-spring.jpg) | ![Summer](images/season-summer.jpg) |
| **Autumn** | **Winter** |
| ![Autumn](images/season-autumn.jpg) | ![Winter](images/season-winter.jpg) |

## Temperature lag

The weather runs a bit behind the calendar, like in the real world: the coldest days come after the middle of winter.
`temperature_lag` sets how far behind, as a share of a season (default 1/3). The temperature, snow, crop seasons and
the colors follow the lagged year; day length, the tropical wet and dry seasons and the season shown stay on the calendar.

## Variation

No two years are the same:

- `season_variation`: each season is warmer or colder than usual by a random amount.
- `daily_variation`: each day is warmer or colder on top of that.
- `fixed_variation_seed`: 0 uses the world seed; any other number gives the same years in every world.

## Day length

Summer days are long and winter days short, as at the latitude set by `latitude` (default 40°, 0 = no change).

## Real length of a day

`day_minutes` sets how many real minutes one Minecraft day lasts, day and night together (default 20, like vanilla).
At 30 a day is 1.5 times longer. The seasonal split between day and night stays, and a season keeps its number of
days, so longer days also make the year longer in real time. 0 leaves the world's own speed alone, for example one
set with NeoForge's `/neoforge day length` command.
