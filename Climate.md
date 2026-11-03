# Climate

Every place has an air temperature in °C, worked out from:

1. **The biome's year**: each biome has a night and noon temperature, and optionally its own values for the middle of
   each season (data map `equinox:celsius`, see [[Datapacks]]). Vanilla biomes follow real places' 1991-2020 climate
   normals.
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

Tropical zones get wet and dry seasons instead of a winter.

Minecraft's own biome temperature (used for snow, rain and freezing) follows the °C: 30 °C per unit, 0.15 (where snow
starts) at about 0 °C.

Use `/season` to see the climate where you stand.
