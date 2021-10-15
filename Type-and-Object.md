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
* Dungeon Type (Use item in item.yml file).
* MythicMobs Type (MythicMobs Item ID - Required MythicMobs plugin).
* Material (https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
* Displayname (Item custom name).

Description: Deliver item to npc

Required: Citizens Plugin

![](https://mcfamily.vn/version/premium/type/deliver.gif)
***

### Type: reach-location
Object: `world x y z;radius;location name`

Description: Go to the required location

***

### Type: kill-mob
Object: `Type;Mob;Amount`

Type list: `dungeon, mythicmobs, mobtype, displayname`
* Dungeon (Use dungeon mobs mobs.yml)
* MythicMobs Type (MythicMobs Mob ID - Required MythicMobs plugin).
* MobType (https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).
* Displayname (Mob custom name).

Description: Kill mobs with a certain amount

![](https://mcfamily.vn/version/premium/type/killmob.gif)
***

### Type: wall-break
Object: `BlockType;BlockHealth;world x y z;Radius`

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
* Dungeon Type (Use item in item.yml file).
* MythicMobs Type (MythicMobs Item ID - Required MythicMobs plugin).
* Material (https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
* Displayname (Item custom name).

Description: Unlock the door to the next objective

![](https://mcfamily.vn/version/premium/type/unlockshift.gif)
***

### Type: interact-block
Object: `world x y z;Radius;Material Block`

Description: Interact with block type

***