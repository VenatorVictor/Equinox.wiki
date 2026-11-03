# Colors

All client side, set in `equinox-client.toml`.

- **Grass and leaves** change color through the year (`grass`, `foliage`), with smooth transitions.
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
  (`seasonal_textures`).
- **Leaf fall**: oaks and azaleas lose their leaves one by one in November, birches and cherries in October, showing
  the twigs behind them, and stay bare in winter. The leaves come back in spring; cherries bloom on bare twigs while
  their leaves come back, and flowering azaleas open their flowers in May (bud, half open, full) and look like plain
  azaleas after the bloom. Azaleas in caves keep their leaves. Made from the active leaf texture, so resource packs
  with the same leaf shapes keep their colors.
- **Crops** can look different by season (`crop_looks`, `crop_colors`).

Biomes in the tag `equinox:no_seasons` keep their colors.

With Distant Horizons, far terrain follows the colors and the snow (`refresh_lods`, `snow_and_ice`).
