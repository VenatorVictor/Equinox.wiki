# Seasons

The year has four seasons, **Spring**, **Summer**, **Autumn** and **Winter**. A season lasts 48 days on average by
default (`days_per_season`: 24, 48, 72 or 96), so a year is 192 days (96 days: 384, the nearest to a real year).

Only the Overworld has seasons.

| Spring | Summer |
|:---:|:---:|
| ![Spring](images/season-spring.jpg) | ![Summer](images/season-summer.jpg) |
| **Autumn** | **Winter** |
| ![Autumn](images/season-autumn.jpg) | ![Winter](images/season-winter.jpg) |

## Equinoxes and solstices

Earth's axis is tilted, so through the year the Sun stands higher or lower in the sky. Four days mark the turns:

- **Equinox** ("equal night"): the Sun is straight over the equator, so day and night are about 12 hours each,
  everywhere. The **spring equinox** starts spring, the **autumn equinox** starts autumn.
- **Solstice** ("sun stands still"): the Sun is at its highest or lowest. The **summer solstice** is the longest day
  of the year and starts summer; the **winter solstice** is the shortest day and starts winter.

Equinox (the mod) starts each season on its equinox or solstice, as on Earth, and the [[Calendar]] marks them with a
band of the new season's colour. A new world starts on the **spring equinox**: the first day of spring.

## The year

A year has 12 months of equal length (a third of a season: 8, 16, 24 or 32 days) and a world starts on the spring
equinox. As on Earth, the seasons start at the equinoxes and solstices and have uneven lengths, in the real
proportions (Earth moves faster near the Sun in January):

| `days_per_season` | Spring equinox | Summer solstice | Autumn equinox | Winter solstice | Lengths (spring, summer, autumn, winter) |
|---|---|---|---|---|---|
| 24 | March 6 | June 6 | September 7 | December 6 | 24, 25, 23, 24 |
| 48 | March 10 | June 11 | September 12 | December 11 | 49, 49, 47, 47 |
| 72 | March 15 | June 16 | September 18 | December 17 | 73, 74, 71, 70 |
| 96 | March 19 | June 21 | September 23 | December 22 | 98, 98, 95, 93 |

The longest day is the first day of summer, the shortest the first day of winter. The warmest days come at the start
of mid summer and the coldest at the start of mid winter, about a month after the longest and shortest days, as on
Earth. The temperature, snow, crops and colors all follow the season; the season changes on the day the calendar
shows the equinox or solstice.

The year number turns on January 1. Equinox's days start at **midnight**: the date, the season, the week and the
color steps change at midnight (vanilla's own day count, in F3 and `/time query day`, still turns at 6:00).

## Day counter and calendar

Minecraft counts the world's days from 0 (F3, `/time query day`); its day turns at 6:00 in the morning. Equinox reads
its own date from that counter:

- **Day counter**: the world's days since it was created. Day 0 is the spring equinox (48-day seasons: March 10 of
  year 1). Equinox's own day turns at midnight, so its date is 6 hours ahead of vanilla's counter between midnight
  and 6:00.
- **Calendar**: the counter turned into a date: month, day, year (turning on January 1), season, week and moon. The
  months are the same in every year; the seasons start on their equinoxes and solstices within them.

So the counter only goes up, while the calendar repeats every year. `/season set` and `/season add` move the counter
(keeping the time of day); the calendar follows. In real time the counter follows the real date instead (one game
day per real day).

## North and south

On Earth the seasons are opposite in the two halves of the world: when it's summer in the north (June) it's winter in
the south. Equinox follows the sign of `latitude`:

| | North (positive latitude, default 40) | South (negative latitude) |
|---|---|---|
| Spring starts | March equinox | September equinox |
| Summer starts | June solstice | December solstice |
| Autumn starts | September equinox | March equinox |
| Winter starts | December solstice | June solstice |
| Longer seasons | spring and summer | autumn and winter |
| A new world starts | in March | in September |

The size of the latitude (how far from the equator) only changes how long summer and winter days are; the season
lengths are the same at any latitude.

## Weeks

Seasonal textures, fruit and the season change event go by weeks. `days_per_week` picks the week length from the
ones that fit a month: 24-day seasons 2 or 4 days, 48 4 or 8, 72 4 or 6, 96 8. A season has 12 week steps for
resource packs (`<season>_week_<1..12>`), spread over the season's real weeks by date.

## Moon

The moon's cycle is a little shorter than a month, in the real ratio (29.53 days to a 30.44-day month: 15.5 days
with 16-day months), so the new moon moves through the months, sometimes twice in one month. The world starts at a
new moon. The phase changes at **noon**, when the moon is below the horizon, so it never changes in the night sky.
The sky, slimes, cats and local difficulty follow it.

## Variation

No two years are the same:

- `season_variation`: each season is warmer or colder than usual by a random amount.
- `daily_variation`: each day is warmer or colder on top of that (air only; snow and rain follow the season curve).
  It peaks at noon.
- `fixed_variation_seed`: 0 uses the world seed; any other number gives the same years in every world.

## Day length

Summer days are long and winter days short, as at the latitude set by `latitude` (default 40°, 0 = no change, -60 to
60, negative = south). The days are vanilla's on the equinoxes. Days stay between about 8 and 18 hours of sun, so
there is no polar day or night.

## Real length of a day

`day_minutes` sets how many real minutes one Minecraft day lasts, day and night together (default 20, like vanilla;
24 makes one game hour one real minute). The seasonal split between day and night stays, and a season keeps its
number of days, so longer days also make the year longer in real time. 0 leaves the world's own speed alone, for
example one set with NeoForge's `/neoforge day length` command.

## Real time

`real_time` (off by default): the world follows the real clock and date, instead of the game's own year. The
seasons, the moon and the calendar are then the real ones where you live (north or south by `latitude`).

- A day lasts 24 real hours; night in real life is night in game. `time_zone` picks the clock (for example
  `Europe/Lisbon`; empty: the server's own).
- The seasons start at the real equinoxes and solstices of each year (worked out with the standard astronomical
  formula, good to a few minutes), so they last 89 to 94 days. The season changes at midnight on that day.
- The moon is the real one; its phase changes at noon.
- The [[Calendar]] shows the real date, real months (28-31 days) and Monday-to-Sunday weeks.
- Beds only set the spawn point: the night is never skipped.
- `/time set`, `/time add`, `/season set` and `/season add` are refused.
- `days_per_season`, `days_per_week` and `day_minutes` are ignored (locked in the config screen).
- When the server starts it jumps to the real date and time.
