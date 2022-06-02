### Permission: dungeon.scoreboost
* score boost (2x) in the dungeon

### Permission: dungeon.join
* `/dungeon join <dungeon>` : Joins specified dungeon.
### Permission: dungeon.quit
* `/dungeon quit` : Quits current dungeon.

### Permission: dungeon.leaderboard
* `/dungeon top score/win/close/played` : Shows leaderboard.
* `/dungeon top speedrun <dungeon name>` : Shows speedrun leaderboard.

### Permission: dungeon.menu
* `/dungeon menu` : Open menu dungeon list.

### Permission: dungeon.vault
* `/dungeon vault` : Open vault dungeon.

### Permission: dungeon.party
* `/party info` : Shows infomation your party.
* `/party leave` : Leave current party.
* `/party accept` : Accept the invitation to join the party.
* `/party deny` : Deny the invitation to join the party.
* `/party create` : Create a new party.
* `/party disband` : Disband a party.
* `/party invite <player>` : Invite players to your party.
* `/party kick <player>` : Kick players out of your party.
* `/party makeleader <player>` : Give the leader to players.

### Permission: dungeon.admin
* `/da or /dungeonadmin` : Shows all the admin commands.
* `/da create <dungeon>` : Create a new dungeon.
* `/da remove <dungeon>` : Remove a dungeon.
* `/da edit <dungeon>` : Edit a dungeon.
* `/da list` : Shows all dungeon id.
* `/da wand` : Tool to get block infomation.
* `/da reload` : Reloads all configurations.
* `/da help [page]` : Shows all dungeon commands.
* `/da enable <dungeon name>` : Enable a dungeon.
* `/da disable <dungeon name>` : Disable a dungeon.
* `/da start <dungeon name> [stage]` : Force a dungeon to start.
* `/da stop <dungeon name>` : Force a dungeon to stop.
* `/da join <player> <dungeon name>` : Force a player to join a dungeon.
* `/da quit <player> <dungeon name>` : Force a player to quit the current dungeon.

Classes
* `/da classes` : Shows Classes page GUI.
* `/da classes list` : Lists classes.
* `/da classes choose <player> <class>` : Force a player to choose a class.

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

Bosses Creation
* `/da boss create <boss id>` : Create a new boss.
* `/da boss edit <boss id>` : Open GUI to edit an available boss.
* `/da boss remove <boss id>` : Remove a boss from config.
* `/da boss spawn <boss id>` : Spawn a boss from config.
* `/da boss kill <boss id>` : Kill the boss id.

Win, Close, Score Stats
* `/da give <win/close/score> <player> <amount>` : Give to win/close/score players 
* `/da take <win/close/score> <player> <amount>` : Take win/close/score from the player 
* `/da reset <win/close/score> <player>` : Reset win/close/score from the player
* `/da resetall <win/close/score>` : Reset all win/close/score from the data

Items and Tickets
* `/da ticket` : Shows all the ticket commands.
* * `/da ticket list` : Shows tickets list.
* * `/da ticket give <player> <ticket_id> [amount]` : Give player a ticket.
* * `/da ticket add <ticket_id>` : Add the ticket item in your mainhand to ticket.yml.
* * `/da ticket remove <ticket_id>` : Remove the ticket id in ticket.yml.
* `/da item` : Shows all the item commands.
* * `/da item list` : Shows all items in item.yml.
* * `/da item give <player> <item_id> [amount]` : Give player a item.
* * `/da item add <item_id>` : Add the item in your mainhand to items configuration (item.yml).
* * `/da item remove <item_id>` : Remove the item id in items configuration (item.yml).


## If you have any questions, contact me on the support channel. Thank you!