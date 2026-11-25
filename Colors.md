# Colors

All client side, set in `equinox-client.toml`.

- **Grass and leaves** change color through the year (`grass`, `foliage`), with smooth transitions (`updates_per_week`
  color updates a week). The tint blends over the climate radius like the temperature (`climate_color_blend`,
  `climate_color_strength`), and the season's strength follows the cold: tropical biomes barely change.
- **Trees through the year** (`tree_colors`): each tree has its own timing and autumn color, close to real trees.
  Leaves come out in spring (following the warmth), get a bit greener in summer, turn in autumn (following the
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
- **Seasonal textures**: flowers bud, bloom and go to seed, and some plants change through the year
  (`seasonal_textures`). They change by the week (see [[Seasons#weeks]]); a resource pack names its steps
  `<season>_week_<1..12>`.
- **Leaf fall**: oaks and azaleas lose their leaves one by one in November, birches and cherries in October, showing
  the twigs behind them, and stay bare in winter. The leaves come back in spring; cherries bloom on bare twigs while
  their leaves come back, and flowering azaleas open their flowers in May (bud, half open, full) and look like plain
  azaleas after the bloom. Azaleas in caves keep their leaves. Made from the active leaf texture, so resource packs
  with the same leaf shapes keep their colors.
- **Tree flowers, seeds and cones** (seasonal biomes): about a third of oak, birch and spruce leaf blocks bear. Right
  click the ripe ones to pick them (they come back the next year); a bearing leaf block that breaks while they're ripe
  drops them too. Planting one grows the tree's sapling. Leaves placed by players never bear.

  | Tree | Flowers | Bearing blocks | Ripe (pick) | Item |
  |---|---|---|---|---|
  | Oak | catkins in late spring | tiny red flowers grow into acorns over the summer | mid September to late October | Acorn |
  | Birch | dark catkins on the bare twigs all winter, yellow at leaf-out | seed catkins, green all summer, brown in autumn | late September to early November | Birch Seeds |
  | Spruce | red pollen cones at the end of late spring | seed cones, red in spring, green in summer, brown in early autumn; old cones stay over winter | mid September to late October | Spruce Cone |

- **Snow on leaves**: leaves under a snow layer get snow on the top of their leaves, twigs, catkins and cones (bare
  twigs in winter have their own snowy look). Only where a real snow layer lies on them.

- **Leaf textures**: vanilla's, with Equinox's own oak, birch and cherry leaves: a few whole leaves painted green,
  yellow and orange (still tinted by the biome and the season). In warm zones oaks stay evergreen (catkins and acorns
  on live oak timing); in tropical zones they keep their leaves all year. Near warm zones leaves fall less (none at
  the border), blended like the colors.
- **Crops** can look different by season (`crop_looks`, `crop_colors`).

Biomes in the tag `equinox:no_seasons` keep their colors.

With Distant Horizons, far terrain follows the colors and the snow (`refresh_lods`, `snow_and_ice`).
