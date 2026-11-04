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

The option `crops_that_die` sets which crops die for good:

| Value | |
|---|---|
| `PLANTED` (default) | only crops a player planted die for good. Wild crops get the frozen or dried look until the cold or heat is over, then come back as they were. |
| `ALL` | every crop dies for good. |

Why: without it, the first frost of the year kills every crop the world generated, the wheat and carrots in village
farms and wild crops from other mods, and they never come back. Villages would stay with dead fields forever and the
world would lose what its generation made. With `PLANTED`, the world's own crops survive the year, and the crops you
farm still have to be protected.

![Wild crops around a generated village](images/wild-crops.jpg)

*Every crop in this picture came with the world. With `ALL`, the first frost would kill them all and they would never
come back; that is why the option exists.*

A crop counts as planted when a player (or a machine acting as one) placed it. Crops planted by villagers count as
wild. Crops planted before the option existed have no mark, so they count as wild too.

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
