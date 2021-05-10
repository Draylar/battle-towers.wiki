Battle Towers can be configured through the config file located at `config/battletowers.json5`. 

---

*Format: config ID | default value*

`requiredKeys` |  `10` - specifies the number of key items needed to unlock the Boss Lock at the top of a Battle Tower. 

`requiredItem` | `battletowers:boss_key` - specifies the item needed to unlock the Boss Lock at the top of a Battle Tower. This defaults to the key item provided by Battle Towers, which is dropped by broken spawners on each layer of a tower.

`bossHP` | `250` - configures the default maximum health of Tower Guardians.

`bossAttack` | `5` - configures the base attack attribute statistic of Tower Guardians. Higher values will result in harder hits.

`towerSpacing` | `32` - the rough maximum distance, in chunks, between Battle Towers. Once this distance is reached from the nearest tower, the world generator will strongly attempt to place new towers.

`towerSeparation` | `24` - the rough minimum distance, in chunks, between Battle Towers. This **must** be lower than `towerSpacing`.

`maxHeight` | `125` - maximum y-value for Battle Tower bases to spawn at. This will prevent towers from clipping at the build limit when mountainous terrain mods are installed. 