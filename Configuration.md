# Configuration

The in-game config screen (Mods > Equinox > Config) has tabs (Seasons, Climate, Crops, Snow, Looks, Distant Horizons,
Performance), a description for each setting and its performance cost.

## Files

| File | Side | What's in it |
|---|---|---|
| `config/equinox-server.toml` | server | seasons, climate, crops, day length |
| `config/equinox-common.toml` | server | snowfall, snow cover, snowy plants |
| `config/equinox-client.toml` | client | colors, leaves, textures, crop looks, snow animation, Distant Horizons |

Server settings are sent to the clients.

## Main options

| Option | Default | |
|---|---|---|
| `days_per_season` | 42 | days in one season |
| `temperature_lag` | 1/3 | how far the weather runs behind the calendar, in seasons |
| `season_variation` | 0.067 | random warmer or colder seasons |
| `daily_variation` | 0.133 | random warmer or colder days |
| `blend_radius` | 64 | climate blending distance in blocks |
| `climate_zones` | true | winter fades out near jungles and deserts |
| `seasonal_crops` | true | crops grow by temperature |
| `crops_that_die` | PLANTED | only crops a player planted die for good; wild ones come back (see [[Crops]]) |
| `latitude` | 40 | seasonal day length, 0 = off |
| `day_minutes` | 20 | real minutes per Minecraft day, 0 = leave the world's speed |

See the descriptions in the config screen or the files for everything else.
