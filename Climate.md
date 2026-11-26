# Climate

Every place has an air temperature in °C, worked out from:

1. **The biome's year**: each biome has a night and noon temperature, and optionally its own values for the middle of
   each season (data map `equinox:celsius`, see [[Datapacks]]).
2. **The climate zone**: biomes without their own year take the seasonal change of their zone (temperate, boreal,
   tundra, alpine, mild, deserts, oceans, rainforest, savanna, monsoon...). Zones come from the biome tags
   `equinox:climate/<zone>`; their changes are in the config option `celsius_changes`.
3. **Blending**: the temperature mixes the biome with the biomes around it (`blend_radius`, `blend_strength`), so a
   river in the jungle is tropical and one in the taiga is cold. Large Biomes worlds use `blend_radius_large_biomes`.
4. **Climate zones on the temperature map** (`climate_zones`): winter fades out from `zone_warm_start` to
   `zone_warm_end`, so it doesn't reach jungles and deserts.
5. **Time of day, height and caves**: nights are colder, mountains are colder, and cave biomes have a fixed
   temperature.
6. **Season and daily variation** (see [[Seasons]]).
7. **Hot springs** (geothermal patches): in biomes tagged `equinox:geothermal`, the patches where world generation places hot
   ground and steaming pools (vanilla's biome info noise at 1/1000 scale, above 0.45; the same test the generation
   uses) are 1.5 °C warmer and their daily mean never drops below 6 °C, so no snow lies and water doesn't freeze
   there. The warmth fades in over a short band at each patch's edge. Equinox ships the tag empty; a world
   generation pack fills it.

Every land zone has seasons, with its real swing: tropical zones barely change (savanna about 4 °C, jungle none) and
get wet and dry seasons instead of a winter; leaves don't fall there. Oceans change a little and lag behind the land.
Nether and End biomes keep their own °C, with no seasons and no depth change.

The daily variation only changes the air temperature; snow and rain follow the season's curve.

## Climate zones on a real map

![Biomes and Equinox climate zones](images/climate-zones.png)

Left: the biomes of a Large Biomes world. The red lines are Minecraft's temperature bands (frozen, cold, temperate,
warm, hot). Right: how much of the winter's cold Equinox gives each place. Blue is the full winter; toward the warm
band it fades to orange, no winter at all, so forests next to jungles stay free of snow while the same forests farther
north still freeze. White areas are snowy biomes that keep their snow all year.

Minecraft's own biome temperature (used for snow, rain and freezing) follows the °C: 30 °C per unit, 0.15 (where snow
starts) at about 0 °C.

Use `/season` to see the climate where you stand.
