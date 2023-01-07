&nbsp;             | [fortISSimO]                            | [hUGEDriver]                            | [lsdpack]                  | [DGB]                            | [GBMod]                                 | [DevSoundLite]                          | [DevSound X]                            | [GBT Player]                   | [Carillon]
-------------------|-----------------------------------------|-----------------------------------------|----------------------------|----------------------------------|-----------------------------------------|-----------------------------------------|-----------------------------------------|--------------------------------|-----------
Fast?              | ★★★★☆                                   | ★★★☆☆                                   | ★★★★★                      | ★★★★★                            | ★★★★☆                                   | ★★★☆☆                                   | ★★★★☆                                   | ★★★☆☆                          | ★★★★☆                       |
Small?             | ★★★★☆                                   | ★★★☆☆                                   | ???                        | ★★★★☆                            | ★★☆☆☆                                   | ★★★★☆                                   | ★★★★☆                                   | ★★★★☆                          | ★★★☆☆         
Small songs?       | ★★★☆☆                                   | ★★★☆☆                                   | ★★☆☆☆                      | ★☆☆☆☆                            | ★★★☆☆                                   | ★★★★★                                   | ★★★★★                                   | ???                            | ★★★☆☆     
Composition        | [hUGETracker]                           | [hUGETracker]                           | [LSDj]                     | [DefleMask]                      | Any XM tracker                          | Text-based (Custom bytecode)            | Text-based (Custom bytecode)            | Any MOD tracker                | GB ROM
SFX support        | External[<sup>[1]</sup>](#external-sfx) | External[<sup>[1]</sup>](#external-sfx) | ❌                          | ❌                                | External[<sup>[1]</sup>](#external-sfx) | External[<sup>[1]</sup>](#external-sfx) | External[<sup>[1]</sup>](#external-sfx) | External[<sup>[1]</sup>](#external-sfx) | ✅	 (FX Hammer)
Sample playback    | External[<sup>[1]</sup>](#external-sfx) | External[<sup>[1]</sup>](#external-sfx) | ✅                          | ❌                                | External[<sup>[1]</sup>](#external-sfx) | External[<sup>[1]</sup>](#external-sfx) | ✅[<sup>[3]</sup>](#devsound-x-samples) | ❌                              | ✅
License            | Public domain                           | Public domain                           | GPL v2.0 or later          | MIT license                      | MIT license                             | MIT license                             | MIT license                             | MIT license                    | ⚠ None         
Available features | ★★★☆☆                                   | ★★★☆☆                                   | ★★★★★                      | ★★★★☆                            | ★★☆☆☆                                   | ★★★☆☆                                   | ★★★★☆                                   | ★☆☆☆☆                          | ★★★☆☆                      
RGBDS support?     | ✅                                       | ✅                                       | ✅                          | ✅[<sup>[2]</sup>](#dgb--rgbds)   | ✅                                       | ✅                                       | ✅                                       | ✅                              | ✅ (blob)                                
GBDK support?      | ✅                                       | ✅                                       | ❌                          | ✅                                | ❌                                       | ❌                                       | ❌                                       | ✅[<sup>[4]</sup>](#gbt--gbdk)  | ✅ (blob) 
Maintained?        | ✅                                       | ✅                                       | ✅                          | ✅                                | ❌                                       | ❌                                       | ✅                                       | ❌                              | ❌                 


[fortISSimO]: https://github.com/ISSOtm/fortISSimO
[hUGEDriver]: https://github.com/SuperDisk/hUGEDriver
[DGB]: https://github.com/Pegmode/Deflemask-GB-Engine
[lsdpack]: https://github.com/jkotlinski/lsdpack
[GBMod]: https://github.com/DevEd2/GBMod
[DevSoundLite]: https://github.com/DevEd2/DevSoundLite
[DevSound X]: https://github.com/DevEd2/DevSoundX
[GBT Player]: https://github.com/AntonioND/gbt-player
[Carillon]: https://www.pouet.net/prod.php?which=17337

[hUGETracker]: https://github.com/SuperDisk/hUGETracker
[LSDj]: https://www.littlesounddj.com
[DefleMask]: https://www.deflemask.com
[Trackerboy]: https://github.com/stoneface86/trackerboy

## Notes

### External SFX

The drivers support dynamically "releasing" channels, which can then be used with any SFX and/or sample playback engine.

### DGB + RGBDS

Please refer [to this page](https://github.com/Pegmode/Deflemask-GB-Engine/wiki/Including-this-in-your-game-boy-ASM-project).

### DevSound X samples

DevSound X internally supports playing back 1920hz samples. If a higher sample rate is needed, it additionally supports external sample engines.

### GBT + GBDK

The GBDK port of GBT Player stopped being maintained long before the RGBDS version, and therefore lags behind.

## Contributions

Contributions to this table are appreciated!
Feel free to fill the `???` gaps, modify incorrect information, or add new rows/columns!
