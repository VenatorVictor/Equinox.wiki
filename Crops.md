# Crops

Crops follow the temperature in °C. Each crop has a range:

| Value | Meaning |
|---|---|
| `min` | dies if tonight's low is below this (frost) |
| `grows_from` | dormant below this day average (alive, not growing, like winter wheat under snow) |
| `ideal_min` .. `ideal_max` | grows faster than vanilla |
| `grows_to` | stops above this (heat); dies there on dry farmland |
| `max` | dies if today's high is above this |

Between `grows_from` and `ideal_min`, and between `ideal_max` and `grows_to`, crops grow slowly (1 in `slow_growth`
chances). Bone meal follows the same rules.

Crops that die become a dead crop. Other plants (saplings, berries, sugar cane, cocoa...) only slow down or stop.

## Which crops die

| `crops_that_die` | |
|---|---|
| `PLANTED` (default) | Only crops a player planted die for good. Wild ones look frozen or dried until the weather turns, then recover. |
| `ALL` | Every crop dies for good. |

A world is full of crops it generated: village fields, wild crops from other mods. If frost could kill them for good,
the first winter would leave every village with dead fields for the rest of the world's life. `PLANTED` keeps the
world as it was generated, while your own farms still need protecting.

![Wild crops around a generated village](images/wild-crops.jpg)

A crop counts as planted when a player, or a machine acting as one, placed it. Villager crops, and crops planted before
the option existed, count as wild.

## Looks

Crops that grow slowly or stop show it: a cold look (greyer, a little blue) or a heat look (dry yellow), in 4
strengths as they get further past their limits. Crops killed by frost or heat get a frozen, snowy or dried look.
Sugar cane, cactus and bamboo get the cold and heat looks but never die; sugar cane without water looks dry, or
frozen when its water froze. The looks are made from each crop's own texture, so modded crops get them too.

![Crop looks: normal, cold 1-4, heat 1-4, dead frost, dead with snow, dead from heat](images/crop-looks.png)

## Heaters and coolers

Blocks near a crop keep it warmer or cooler: fire, campfires, lava, furnaces, torches, lanterns, magma and glowing blocks protect crops
from frost; ice keeps them cool. Set with `crop_heaters` and `crop_coolers` as `block=°C,distance`.

## Hot days

When today's high is at least `farmland_heat` (30 °C), farmland only stays wet with water within 2 blocks, not 4.

## Ranges for modded crops

Ranges come from the data map `equinox:crop_climate`. Crops without one get a range from their season tags
(`equinox:spring_crops`, `summer_crops`, `autumn_crops`, `winter_crops`, `year_round_crops`). Plants with neither grow
as in vanilla. See [[Datapacks]].
