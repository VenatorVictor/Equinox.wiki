# Trees

All the looks are client side (`equinox-client.toml`); picking fruit and seeds works on the server too. Each tree has
its own timing and autumn color, close to real trees, and follows the [[Seasons|calendar]]. In warm and tropical
zones trees keep their leaves (see below).

## Colors through the year

Set by `tree_colors`. Leaves come out in spring (following the warmth), get a bit greener in summer, turn in autumn (following the
calendar, like day length does) and dry in winter.

| Tree | Autumn | Winter |
|---|---|---|
| Birch | yellow from late September (yellow to orange by position, `birch_autumn_patches`) | pale dry leaves |
| Oak | brown-gold in late October | keeps dead brown leaves |
| Dark oak | copper in late October | keeps dry leaves |
| Spruce | evergreen; bright new tips in May-June | duller and darker |

Biomes whose own foliage color is already an autumn one (gold, orange, red) use it as their autumn color and are
green in spring and summer. `REPLACE` mixes the colors over the original, `FILTER` keeps the original's brightness,
`OFF` uses the earlier colors.

## Leaf fall

Oaks and azaleas lose their leaves one by one in November, birches and cherries in October, showing
the twigs behind them, and stay bare in winter. The leaves come back in spring; cherries bloom on bare twigs while
their leaves come back, and flowering azaleas open their flowers in May (bud, half open, full) and look like plain
azaleas after the bloom. Azaleas in caves keep their leaves. Made from the active leaf texture, so resource packs
with the same leaf shapes keep their colors.

## Flowers, acorns, seeds and cones

In seasonal biomes about a third of oak, birch and spruce leaf blocks bear fruit or seeds (oak catkins come on
more, about 60%). Right click the ripe ones to pick them (they come back the next year); a bearing leaf block that breaks while they're ripe
drops them too. Planting one grows the tree's sapling. Leaves placed by players never bear.

| Tree | Flowers | Bearing blocks | Ripe (pick) | Item |
|---|---|---|---|---|
| Oak | catkins in late spring | tiny red flowers grow into acorns over the summer | mid September to late October | Acorn |
| Birch | dark catkins on the bare twigs all winter, yellow at leaf-out | seed catkins, green all summer, brown in autumn | late September to early November | Birch Seeds |
| Spruce | red pollen cones at the end of late spring | seed cones, red in spring, green in summer, brown in early autumn; old cones stay over winter | mid September to late October | Spruce Cone |

![Oak through the year: leaves, the bearing leaf blocks with catkins, flowers and acorns, and the acorn](images/oak-year.png)

![Spruce through the year: pollen cones, seed cones on the bearing leaf blocks, and the spruce cone](images/spruce-year.png)

*Each picture starts on its date (48-day seasons). The bearing rows are the leaf blocks that grow acorns or seed cones.*

## Snow on leaves

Leaves under a snow layer get snow on the top of their leaves, twigs, catkins and cones (bare
twigs in winter have their own snowy look). Only where a real snow layer lies on them.

## Leaf textures

Vanilla's, with Equinox's own oak, birch and cherry leaves: a few whole leaves painted green,
yellow and orange (still tinted by the biome and the season). In warm zones oaks stay evergreen (catkins and acorns
on live oak timing); in tropical zones they keep their leaves all year. Near warm zones leaves fall less (none at
the border), blended like the colors.
