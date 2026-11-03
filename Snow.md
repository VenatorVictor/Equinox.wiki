# Snow

## Snowfall

When it's cold enough, rain turns to snow and snow builds up on the ground. Snow and ice only melt in warm rain; dry
warm days leave them.

- `force_snowfall`: makes it snow often enough in winter for snow to build up.
- `force_thaw_rain`: brings a thaw rain where a player stands in the warm with snow or ice around.
- `snowfall_ticks`: how long these forced snowfalls last.

Water only freezes while it snows (vanilla's freezing too).

## Snow cover

The snow cover adds and removes snow in loaded chunks over time, so snow appears and melts even where no snowflake
fell while you watched. It works within a time budget per tick (`budget_micros`, `spare_time_micros`) and can be
turned off.

## Snowy plants

Snow settles in grass, flowers and plants and on fences and walls, instead of replacing them. On the client, snow
slides in and out instead of popping (`animation`, `animation_ms`, `animation_distance`).

## How much snow

The data map `equinox:snow` gives the number of days a year snow lies in a biome (like a real place's average, out of
365). See [[Datapacks]].
