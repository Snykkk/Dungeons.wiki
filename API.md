# API
***

### Events
* PlayerJoinArenaEvent
* PlayerQuitArenaEvent
* ArenaStartEvent
* ArenaEndEvent
* ArenaWinEvent
* ArenaCloseEvent
* ArenaNextStageEvent

### Arena
``Arena arena = MCFMain.getInstance().getArenas().get(id)``

### Player stats
``SPlayer sp = SP.get(player)``
* `sp#getWins()`
* `sp#getCloses()`
* `sp#getScores()`
* `sp#getPlayed()`