# Palettes

Every [pixel effect](Effects) on the [QuinLED Diff-Power Ultra Receiver Digital-Medium](Board-Diff-Power-UR-Digital-M#local-pixel-effects)
takes a palette. A palette is a sequence of 16 colour steps; choosing one maps the whole sequence onto
the effect. The **With a palette** column in the effect list describes what it colours, and the last
column names any colour slots the effect still uses separately, such as a background or sparkle.

## Choosing a palette

- **Effect default** (255): each effect's designed look, using its own colours or its default named
  palette. The [effect list](Effects) describes that look for every effect.
- **Colors 1-2-3** (254): a palette built from the light's three colours, in order from colour 1
  through colour 2 to colour 3. All three colour pickers shape this palette.
- **A named palette**: its whole colour sequence is mapped onto the effect. Any separate colour slots
  listed for the effect remain available.

The selected palette is **kept when switching effects**. For example, choosing Ocean and then switching
from Candle to Rainbow keeps Ocean. Only **Effect default** gives each effect its own designed look.
The analog boards' [host effects](https://github.com/intermittech/quinled-ultra-esphome/wiki/Ultra-Effects)
have no palettes.

In [Home Assistant](https://github.com/intermittech/quinled-ultra-esphome/wiki/Diff-Power-UR-Digital-M-Effects#speed-intensity-palette-and-the-other-colours),
the palette mode determines the colour pickers: Effect default uses the effect's colour slots,
Colors 1-2-3 uses all three, and a named palette shows only the slots the effect still uses with it.

## Named palettes

CH32V203 firmware has 31 named palettes (ids 0-30); CH32V407 firmware has 49 (ids 0-48).
Effect default and Colors 1-2-3 are additional choices, outside these counts.

| Id | Palette | Receiver MCU |
|---|---|---|
| 0 | Rainbow | CH32V203 / CH32V407 |
| 1 | Analogous | CH32V203 / CH32V407 |
| 2 | April Night | CH32V203 / CH32V407 |
| 3 | C9 New | CH32V203 / CH32V407 |
| 4 | Hult | CH32V203 / CH32V407 |
| 5 | Magred | CH32V203 / CH32V407 |
| 6 | Orange & Teal | CH32V203 / CH32V407 |
| 7 | Rainbow Bands | CH32V203 / CH32V407 |
| 8 | Retro Clown | CH32V203 / CH32V407 |
| 9 | Yelmag | CH32V203 / CH32V407 |
| 10 | Party | CH32V203 / CH32V407 |
| 11 | Ocean | CH32V203 / CH32V407 |
| 12 | Forest | CH32V203 / CH32V407 |
| 13 | Lava | CH32V203 / CH32V407 |
| 14 | Heat | CH32V203 / CH32V407 |
| 15 | Cloud | CH32V203 / CH32V407 |
| 16 | Sunset | CH32V203 / CH32V407 |
| 17 | Aurora | CH32V203 / CH32V407 |
| 18 | Fairy | CH32V203 / CH32V407 |
| 19 | Sunrise | CH32V203 / CH32V407 |
| 20 | Candlelight | CH32V203 / CH32V407 |
| 21 | Warm White | CH32V203 / CH32V407 |
| 22 | Daylight | CH32V203 / CH32V407 |
| 23 | Christmas | CH32V203 / CH32V407 |
| 24 | Winter | CH32V203 / CH32V407 |
| 25 | Halloween | CH32V203 / CH32V407 |
| 26 | Autumn | CH32V203 / CH32V407 |
| 27 | Pastel | CH32V203 / CH32V407 |
| 28 | Embers | CH32V203 / CH32V407 |
| 29 | Rose | CH32V203 / CH32V407 |
| 30 | Moonlight | CH32V203 / CH32V407 |
| 31 | Iridescent | CH32V407 |
| 32 | Abyss | CH32V407 |
| 33 | Hygge | CH32V407 |
| 34 | Synthwave | CH32V407 |
| 35 | Golden Hour | CH32V407 |
| 36 | Meadow | CH32V407 |
| 37 | Cherry Blossom | CH32V407 |
| 38 | Dusk Lavender | CH32V407 |
| 39 | Koi | CH32V407 |
| 40 | Champagne Gold | CH32V407 |
| 41 | Petrol Porcelain | CH32V407 |
| 42 | Copper Oxide | CH32V407 |
| 43 | Fig and Brass | CH32V407 |
| 44 | Mulberry Milk | CH32V407 |
| 45 | Clay and Linen | CH32V407 |
| 46 | Neon Noir | CH32V407 |
| 47 | Tide Pool | CH32V407 |
| 48 | Graphite Citrus | CH32V407 |
