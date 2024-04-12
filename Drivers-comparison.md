&nbsp;          | [fortISSimO]                 | [hUGEDriver]                  | [GBSoundSystem]               | [lsdpack]        | [DGB]                  | [GBMod]                      | [DevSoundLite]               | [DevSound X]                 | [GBT Player]                 | [Carillon]                 | [MMLGB (GBDK)]                 | [MMLGB (RGBDS)]
----------------|------------------------------|-------------------------------|-------------------------------|------------------|------------------------|------------------------------|------------------------------|------------------------------|------------------------------|------------------------------|------------------------------|-----------
Fast?           | ★★★★☆                      | ★★★☆☆                        | ★★★★☆                       | ★★★★★          | ★★★★★                 | ★★★★☆                      | ★★★☆☆                       | ★★★★☆                      | ★★★☆☆                       | ★★★★☆                       | ★★★★☆                       | ★★★★☆
Small?          | ★★★★☆                      | ★★★☆☆                        | ★★★★☆                       | ???              | ★★★★☆                | ★★☆☆☆                       | ★★★★☆                      | ★★★★☆                       | ★★★★☆                      | ★★★★☆                       | ★★★★☆                       | ★★★★☆
Small songs?    | ★★★☆☆                      | ★★★☆☆                        | ★★★☆☆                       | ★★☆☆☆          | ★☆☆☆☆                 | ★★★☆☆                       | ★★★★★                      | ★★★★★                      | ???                          | ★★★★☆                       | ★★★★☆                       | ★★★★☆
Composition     | [hUGETracker]                | [hUGETracker]                 | [Game Boy Tracker]            | [LSDj]           | [DefleMask]            | Any XM tracker               | Text-based (Custom bytecode) | Text-based (Custom bytecode) | Any MOD tracker              | GB ROM Text-based (Custom bytecode) | GB ROM Text-based (Custom bytecode) |
SFX support     | External[<sup>[1]</sup>][n1] | External[<sup>[1]</sup>][n1]  | ✅                            | ❌               | ❌                     | External[<sup>[1]</sup>][n1] | External[<sup>[1]</sup>][n1] | External[<sup>[1]</sup>][n1] | External[<sup>[1]</sup>][n1] | ✅ (FX Hammer)                           | ✅                     | ✅
Sample playback | External[<sup>[1]</sup>][n1] | External[<sup>[1]</sup>][n1]  | ✅[<sup>[2]</sup>][n2]         | ✅               | ❌                     | External[<sup>[1]</sup>][n1] | External[<sup>[1]</sup>][n1] | ✅[<sup>[2]</sup>][n2]       | ❌                          | ✅                     | ❌                     | ❌
License         | Public domain                | Public domain                 | MIT license                   | GPL 2.0 or later | MIT license            | MIT license                  | MIT license                  | MIT license                  | MIT license                  | ⚠ None                  | MIT license                  | MIT license
Feature set     | ★★★☆☆                      | ★★★☆☆                        | ★★★★☆                        | ★★★★★           | ★★★★☆                | ★★☆☆☆                       | ★★★☆☆                      | ★★★★☆                      | ★☆☆☆☆                       | ★★★☆☆                      | ★★★☆☆
RGBDS support?  | ✅                           | ✅                            | ✅[<sup>[3]</sup>][n3]        | ✅               | ✅[<sup>[4]</sup>][n4] | ✅                           | ✅                           | ✅                          | ✅                           | ✅ (blob)                           | ❌                           | ✅
GBDK support?   | ✅                           | ✅                            | ❌                            | ❌               | ✅                     | ❌                           | ❌                           | ❌                          | ✅[<sup>[5]</sup>][n5]       | ✅ (blob)                           | ✅                           | ❌
Maintained?     | ✅                           | ✅                            | ✅                            | ✅               | ✅                     | ✅                           | ❌                           | ✅                          | ❌                           | ❌                           | ❌                           | ❌

[fortISSimO]: https://github.com/ISSOtm/fortISSimO
[hUGEDriver]: https://github.com/SuperDisk/hUGEDriver
[GBSoundSystem]: https://github.com/gbdev/GBSoundSystem
[lsdpack]: https://github.com/jkotlinski/lsdpack
[DGB]: https://github.com/Pegmode/Deflemask-GB-Engine
[GBMod]: https://github.com/DevEd2/GBMod
[DevSoundLite]: https://github.com/DevEd2/DevSoundLite
[DevSound X]: https://github.com/DevEd2/DevSoundX
[GBT Player]: https://github.com/AntonioND/gbt-player
[Carillon]: https://www.pouet.net/prod.php?which=17337

[hUGETracker]: https://github.com/SuperDisk/hUGETracker
[Game Boy Tracker]: https://www.vgmpf.com/Wiki/index.php/Game_Boy_Tracker
[LSDj]: https://www.littlesounddj.com
[DefleMask]: https://www.deflemask.com
[Trackerboy]: https://github.com/stoneface86/trackerboy
[MMLGB (GBDK)]: https://github.com/SimonLarsen/mmlgb
[MMLGB (RGBDS)]: https://github.com/Imanolea/mmlgb

## Notes

[n1]: #external-sfx
[n2]: #gbss-and-devsound-x-samples
[n3]: #gbss--rgbds
[n4]: #dgb--rgbds
[n5]: #gbt--gbdk

### External SFX

The drivers support dynamically "releasing" channels, which can then be used with any SFX and/or sample playback engine.

### GBSS and DevSound X samples

GBSoundSystem and DevSound X internally support playing back 1920 Hz samples. If a higher sample rate is needed, they additionally support external sample engines.

### GBSS + RGBDS

[Game Boy Tracker] generates output designed for an older version of RGBDS; it must be modified a bit, including by changing the `DATA` section type to `ROMX`.

### DGB + RGBDS

Please refer [to this page](https://github.com/Pegmode/Deflemask-GB-Engine/wiki/Including-this-in-your-game-boy-ASM-project).

### GBT + GBDK

The GBDK port of GBT Player stopped being maintained long before the RGBDS version, and therefore lags behind.

## Contributions

Contributions to this table are appreciated!
Feel free to fill the `???` gaps, modify incorrect information, or add new rows/columns!
