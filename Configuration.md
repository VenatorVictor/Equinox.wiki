# Configuration

The in-game config screen (Mods > Equinox > Config) has tabs (Seasons, Climate, Crops, Snow, Looks, Distant Horizons,
Performance), a description for each setting and its performance cost.

## Files

| File | Side | What's in it |
|---|---|---|
| `config/equinox-server.toml` | server | seasons, weeks, real time, climate, crops, day length |
| `config/equinox-common.toml` | server | snowfall, snow cover, snowy plants |
| `config/equinox-client.toml` | client | colors, leaves, textures, crop looks, snow animation, Distant Horizons, calendar date position |

Server settings are sent to the clients, with the snow settings players need too (`snow_locks`, `depth_by_climate`
and snowy plants from `equinox-common.toml`). On a server, its own file decides;
the config screen shows those settings locked. With real time on, season, week and day length are locked too.

## Main options

| Option | Default | |
|---|---|---|
| `days_per_season` | 48 | average days in one season: 24, 48, 72 or 96 (see [[Seasons]]) |
| `days_per_week` | 4 | week length, from the ones that fit the month |
| `season_variation` | 0.067 | random warmer or colder seasons |
| `daily_variation` | 0.133 | random warmer or colder days |
| `blend_radius` | 64 | climate blending distance in blocks |
| `climate_zones` | true | winter fades out near jungles and deserts |
| `seasonal_crops` | true | crops grow by temperature |
| `crops_that_die` | PLANTED | only crops a player planted die for good; wild ones come back (see [[Crops]]) |
| `latitude` | 40 | seasonal day length, 0 = off, -60 to 60, negative = south (seasons swap months) |
| `day_minutes` | 20 | real minutes per Minecraft day, 0 = leave the world's speed |
| `real_time` | false | follow the real clock and date (see [[Seasons#real-time|Real time]]) |
| `time_zone` | empty | real time's clock, e.g. `Europe/Lisbon`; empty = the server's own |
| `hud_position` | TOP_LEFT | client: where the held calendar's date box shows: `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_RIGHT` or `ABOVE_HOTBAR` |

See the descriptions in the config screen or the files for everything else.
