# Snow

## Snowfall

Snow appears during snowfall and melts in the rain; dry days leave it as it is.

- `force_snowfall`: brings snowfall in the cold, so snow appears in winter.
- `force_thaw_rain`: brings a thaw rain where a player stands in the warm with snow or ice around.
- `snowfall_ticks`: how long these forced snowfalls last.

Water only freezes while it snows (vanilla's freezing too).

## Snow cover

The snow cover places the snow during snowfall and removes it in the rain, a bit at a time in loaded chunks. It works within a time budget per tick (`budget_micros`, `spare_time_micros`) and can be
turned off.

## Snowy plants

Snow settles in grass, flowers and plants and on fences and walls, instead of replacing them. On the client, snow has an
animation as it appears and melts (`animation`, `animation_ms`, `animation_distance`).

## How much snow

The data map `equinox:snow` gives the number of days a year snow lies in a biome (like a real place's average, out of
365). See [[Datapacks]].
