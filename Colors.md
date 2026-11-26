# Colors

All client side, set in `equinox-client.toml`.

- **Grass and leaves** change color through the year (`grass`, `foliage`), with smooth transitions (`updates_per_week`
  color updates a week). The tint blends over the climate radius like the temperature (`climate_color_blend`,
  `climate_color_strength`), and the season's strength follows the cold: tropical biomes barely change.
- **Seasonal textures**: flowers bud, bloom and go to seed, and some plants change through the year
  (`seasonal_textures`). They change by the week (see [[Seasons#weeks]]); a resource pack names its steps
  `<season>_week_<1..12>`.

  ![Lily of the valley through the year: leaves, buds, flowers, seeds](images/lily-of-the-valley-year.png)

- **Crops** can look different by season (`crop_looks`, `crop_colors`).
- **Trees**: leaf colors, leaf fall, blossoms, catkins, acorns, seeds and cones are on [[Trees]].

Biomes in the tag `equinox:no_seasons` keep their colors.

With Distant Horizons, far terrain follows the colors and the snow (`refresh_lods`, `snow_and_ice`).
