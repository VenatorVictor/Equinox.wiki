# API

The package `dev.venatorvictor.equinox.api` is for other mods. Everything works on both sides.

## Season

```java
SeasonState state = Seasons.get(level); // null where there are no seasons
```

`SeasonState` gives the season (`season()`) and the part (`part()`: 0 early, 1 mid, 2 late). `Season` is the enum `SPRING`,
`SUMMER`, `AUTUMN`, `WINTER` (`Season.byId("summer")`).

## Temperature

```java
float air = Temperatures.air(level, pos);              // the air now, °C
Temperatures.DayRange today = Temperatures.airToday(level, pos); // tonight's low and today's high, °C
float water = Temperatures.water(level, pos);          // the water, °C (never below freezing)
```

Air includes the biome, the season, the variation, the time of day, depth and cave biomes. It's cheap enough to call
every tick. Crop heaters and coolers are not included.

## Events

`SeasonChangedEvent` is posted on the NeoForge event bus when a dimension enters a new part of a season, on the server
and on the client for the player's level:

```java
NeoForge.EVENT_BUS.addListener((SeasonChangedEvent event) -> {
    if (event.getPrevious().season() != event.getCurrent().season()) {
        // a new season
    }
});
```
