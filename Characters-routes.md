# Characters Database routes

Here are listed all routes providing information from the [characters database](http://collab.kpsn.org/display/tc/Characters) of TrinityCore.

## Characters

### Basic informations

Given the **numeric** characters.guid {guid} of a character, retrieve all basic informations of the character:

`/characters/{guid}`

Given a string {name}, retrieve all characters having the string {name} in their **characters.name**:

`/characters/{name}`

These routes will retrieve basic informations from **characters** table plus the **guild id** and the **guild name** of the character.

If you need ALL and ONLY character table fields, use:

`/characters/{guid}?no_extra_fields=1`

For further informations about **character** fields see [TrinityCore documentation of characters table](http://collab.kpsn.org/pages/viewpage.action?pageId=330915).

### Online characters

To retrieve the basic informations of all currently online characters:

`/online`


### Top Honor

Route: `/tophonor`

Optional multiple parameters: **level**, **startplayer**, **numplayer**.

To retrieve the first 50 name,race,class,level,totalKills of players ordered by totalKills.

Using: **level** to filter the tophonor, **startplayer** to filter where the route start to list the players, **numplayer** to select how many players select after the startplayer.

Example: retrieve 100 players with level 80 after the top 10 players in the tophonor.

`/tophonor?level=80&startplayer=10&numplayer=100`


### Arena

## arena_team_member

Route: `/arena_team_member/?teamid={arenaTeamId}&guid={guid}`

Optional multiple parameters: **teamid**, **guid**.

Examples:
retrieve all arena_team_member data of guid 1
`/arena_team_member/?guid=1`

retrieve all arena_team_member data with guid 1 and teamid 1
`/arena_team_member/?teamid=1&guid=1

##arena_team
Route: `/arena_team/{arenaTeamId}`

Given the **numeric** arena_team.arenaTeamId {arenaTeamId} of a character to retrieve all informations of the arena_team table.


##character_arena_stats
Route: `/character_arena_stats/{guid}`

Given the **numeric** characters.guid {guid} of a character to retrieve all informations of the character_arena_stats table.



## TODO: More Character routes will be available soon!