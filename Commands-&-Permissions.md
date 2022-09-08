### Permission: dungeon.score.boost
* score boost (2x) in the dungeon

### Permission: dungeon.join
* `/dungeon join <dungeon>` : Joins specified dungeon.
### Permission: dungeon.quit
* `/dungeon quit` : Quits current dungeon.

### Permission: dungeon.leaderboard
* `/dungeon top score/win/close/played` : Shows leaderboard.
* `/dungeon top speedrun <dungeon name>` : Shows speedrun leaderboard.

### Permission: dungeon.party
* `/dp or /dungeonparty` : Shows all the party commands.
* `/dungeonparty list` : Shows party list GUI.
* `/dungeonparty create` : Create a new party.
* `/dungeonparty disband` : Disband current party.
* `/dungeonparty info` : Shows your current party info.
* `/dungeonparty open` : Turn on/Turn off your party.
* `/dungeonparty accept` : Accept the invitation to join the party.
* `/dungeonparty deny` : Deny the party invite.
* `/dungeonparty leave` : Leave current party.
* `/dungeonparty invite <player>` : Invite players to your party.
* `/dungeonparty kick <player>` : Kick players out of your party.
* `/dungeonparty makeleader <player>` : Transfer party leadership.

### Permission: dungeon.admin
* `/da or /dungeonadmin` : Shows all the admin commands.
* `/da setlobby` : Set global lobby.
* `/da list` : Shows all dungeon.
* `/da create <dungeon>` : Create a new dungeon.
* `/da remove <dungeon>` : Remove a dungeon.
* `/da edit <dungeon>` : Edit the dungeon.
* `/da reload` : Reloads all configurations.
* `/da enable <dungeon name>` : Enable a dungeon.
* `/da disable <dungeon name>` : Disable a dungeon.
* `/da start <dungeon name> [stage]` : Force a dungeon to start.
* `/da stop <dungeon name>` : Force a dungeon to stop.
* `/da join <player> <dungeon name>` : Force a player to join a dungeon.
* `/da quit <player> <dungeon name>` : Force a player to quit the current dungeon.

### Permission: dungeon.class
* `/dungeonclass` : Shows Classes page GUI.
* `/dungeonclass list` : Lists classes.
* `/dungeonclass choose <player> <class>` : Force a player to choose a class.

Status
* `/da status [dungeon name]` : Check status of the dungeon.

Reset
* `/da resetdelay <player>` : Reset all dungeon delay from the player.
* `/da resetdelay <player> [dungeon name]` : Reset dungeon delay for the player.

Mobs Creation
* `/da mob create <mob id>` : Create a new mob.
* `/da mob edit <mob id>` : Open GUI to edit an available mob.
* `/da mob remove <mob id>` : Remove a mob from config.
* `/da mob spawn <mob id>` : Spawn a mob from config.
* `/da mob kill <mob id>` : Kill the mob id.

Win, Close, Score Stats
* `/da give <win/close/score> <player> <amount>` : Give to win/close/score players 
* `/da take <win/close/score> <player> <amount>` : Take win/close/score from the player 
* `/da reset <win/close/score> <player>` : Reset win/close/score from the player
* `/da resetall <win/close/score>` : Reset all win/close/score from the data

Dungeon Items
* `/da item` : Shows all the item commands.
* * `/da item list` : Shows all items in item.yml.
* * `/da item give <player> <item_id> [amount]` : Give player a item.
* * `/da item add <item_id>` : Add the item in your mainhand to items configuration (item.yml).
* * `/da item remove <item_id>` : Remove the item id in items configuration (item.yml).


## If you have any questions, contact me on the support channel. Thank you!