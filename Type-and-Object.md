### Type: talk-npc
Object: `NPC-ID`

Example: `NPC-ID 1` **->** `Object: 1`

`talk-msg:`
> `'- &a[Snykkk NPC] &fHi!'`

> `'- &a[Snykkk NPC] &fI have a quest for you.'`

> `'- &a[Snykkk NPC] &fGood luck!'`
***


Description: Talk npc message

Required: Citizens Plugin

![](https://mcfamily.vn/version/premium/type/talknpc.gif)
***

### Type: deliver-item
Object: `NPC-ID;Type;Item;Amount`

Type list: `dungeon, mythicmobs, material, displayname`
* Dungeon Type (Use item in item.yml file). Example: `Object: 1;dungeon;test_item;16`
* MythicMobs Type (MythicMobs Item ID - Required MythicMobs plugin). Example: `Object: 1;mythicmobs;mmitem_test;32`
* Material (https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). Example: `Object: 1;material;APPLE;12`
* Displayname (Item custom name). Example: `Object: 1;displayname;&aDiamond Coin;64`

Description: Deliver item to npc

Required: Citizens Plugin

![](https://mcfamily.vn/version/premium/type/deliver.gif)
***

### Type: reach-location
Object: `world x y z;radius;location name`

Example: `Object: world -105 64 233;5;&aSteve's house`

Description: Go to required location

***

### Type: kill-mob
Object: `Type;Mob;Amount`

Type list: `mythicmobs, mobtype, displayname`
* MythicMobs Type (MythicMobs Mob ID - Required MythicMobs plugin). Example: `Object: mythicmobs;SkeletonKing;12`
* MobType (https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). Example: `Object: mobtype;ZOMBIE;20`
* Displayname (Mob custom name). Example: `Object: displayname;&cWeek Zombie;15`

Description: Kill mobs with certain amount

![](https://mcfamily.vn/version/premium/type/killmob.gif)
***

### Type: wall-break
Object: `BlockType;BlockHealth;world x y z;Radius`

Example: `Object: OBSIDIAN;10;world 383.465 72 -1215.511;5`

Description: Give a block type with certain health in radius 'world x y z'

![](https://mcfamily.vn/version/premium/type/wallbreak.gif)
***

### Type: open-chest
Object: `world x y z;Radius`

Description: Open chest at location

![](https://mcfamily.vn/version/premium/type/openchest.gif)
***

### Type: unlock-shift / unlock-right / unlock-left
Object: `world x y z;Item Type;Item Key;Material Block`

Type list: `dungeon, mythicmobs, material, displayname`
* Dungeon Type (Use item in item.yml file). Example: `Object: world -102 64 204;dungeon;key_item;OBSIDIAN`
* MythicMobs Type (MythicMobs Item ID - Required MythicMobs plugin). Example: `Object: world -102 64 204;mythicmobs;mmitem_key;OBSIDIAN`
* Material (https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). Example: `Object: world -102 64 204;material;TRIPWIRE_HOOK;OBSIDIAN`
* Displayname (Item custom name). Example: `Object: world -102 64 204;displayname;&aKey Unlock;OBSIDIAN`

Description: Unlock the door to next objective

![](https://mcfamily.vn/version/premium/type/unlockshift.gif)
***

### Type: interact-block
Object: `world x y z;Radius;Material Block`

Example: `Object: world -203 54 354;5;DIAMOND_BLOCK`

Description: Interact with block type

***