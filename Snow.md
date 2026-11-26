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

Snow settles in grass, flowers and plants and on fences, gates and walls, instead of replacing them, up to 6 layers
(as much as natural snow gets). On the client, snow has an
animation as it appears and melts (`animation`, `animation_ms`, `animation_distance`).

Fences, gates, walls and the tops of stairs and slabs show a snow cap on their faces only where real snow lies on
them. Leaves only show the snow layer lying on them (see [[Trees#snow-on-leaves|Trees]] for the snow on their texture). Bottom slabs and
stairs get one thin layer of snow on every step (in vanilla no snow can lie there), also on roofs with nothing under
them; a shovel takes it off first and it melts like other snow. Snow layers that fall (their support broken) land in
fences, gates, walls, stairs and slabs the same way.

## How much snow

How often it snows comes from the biome's temperature (see [[Climate]]): snow falls when the day's average is below
about 0.5 °C. Once it lies, snow covers every open block alike (no patches); the colder it stayed, the deeper. How deep natural snow gets depends on the biome: 1 to 6 layers, set by the data map `equinox:snow`
(see [[Datapacks]]). Players can still stack snow to a full block.
