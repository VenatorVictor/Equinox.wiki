# Datapacks

Everything below can be changed or added in a datapack, for vanilla or modded biomes and crops.

## Biome temperature: `equinox:celsius`

`data/<namespace>/data_maps/worldgen/biome/celsius.json`

Example (made-up values):

```json
{
  "values": {
    "minecraft:plains": {"night": 6.5, "day": 16.0, "water": 12, "seasons": [5.0, 15.0, 15.0, 27.0, 7.0, 16.0, -3.0, 4.0]}
  }
}
```

- `night`, `day`: air at midnight and noon in spring and autumn, °C.
- `water` (optional): water temperature; else worked out from the air.
- `seasons` (optional): the biome's own year, 8 values: night, day at the start of mid spring, mid summer, mid autumn, mid winter
  (a real place's April, July, October, January). Replaces the climate zone's change; `night` and `day` should then be
  the spring and autumn average.

In cave biomes the value replaces the season and the depth.

## Snow depth: `equinox:snow`

`data/<namespace>/data_maps/worldgen/biome/snow.json`

```json
{ "values": { "minecraft:forest": {"days": 42} } }
```

How many days a year snow lies in the biome, out of 365. It doesn't change the climate (the temperature decides when
it snows); it sets how deep natural snow gets:

| Days | Max layers |
|---|---|
| under 60 | 1 |
| 60 to 119 | 2 |
| 120 to 199 | 3 |
| 200 to 269 | 4 |
| 270 or more | 6 |

Biomes without a value get 2 layers. While `snow_locks` is on, 0 days means the biome never gets snow. `/season`
shows the value.

## Crop ranges: `equinox:crop_climate`

`data/<namespace>/data_maps/block/crop_climate.json`

```json
{
  "values": {
    "minecraft:wheat": {"min": -10, "grows_from": 4, "ideal_min": 12, "ideal_max": 24, "grows_to": 32, "max": 40}
  }
}
```

See [[Crops]] for what each value means.

## Tags

| Tag | Type | |
|---|---|---|
| `equinox:climate/<zone>` | biome | climate zone: `temperate`, `boreal`, `tundra`, `alpine`, `mild`, `cold_desert`, `hot_desert`, `savanna`, `rainforest`, `monsoon`, `ocean`, `cold_ocean`, `lukewarm_ocean`, `warm_ocean`, `polar_sea`, `cave` |
| `equinox:no_seasons` | biome | keeps its colors all year |
| `equinox:tropical` | biome | biomes in no climate tag that get the tropical monsoon climate |
| `equinox:always_snow` | biome | snow all year (while `snow_locks` is on) |
| `equinox:geothermal` | biome | has geothermal patches: warm all winter there (see [[Climate]]); empty by default |
| `equinox:spring_crops`, `summer_crops`, `autumn_crops`, `winter_crops`, `year_round_crops` | block and item | crop seasons, used for crops without a range |
