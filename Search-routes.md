List of search routes that available using multiple optional parameters.

All parameters are optional and interpreted as strings, including numeric IDs. You must pass at least one parameter for each request.

You can search for:
- [Creatures](https://github.com/ShinDarth/TC-JSON-API/wiki/Search-routes#search-for-creatures)
- [Quests](https://github.com/ShinDarth/TC-JSON-API/wiki/Search-routes#search-for-quests)
- [Gameobjects](https://github.com/ShinDarth/TC-JSON-API/wiki/Search-routes#search-for-gameobjects)
- [Items](https://github.com/ShinDarth/TC-JSON-API/wiki/Search-routes#search-for-items)
- [Characters](https://github.com/ShinDarth/TC-JSON-API/wiki/Search-routes#search-for-characters)
- [SmartAI scripts](https://github.com/ShinDarth/TC-JSON-API/wiki/Search-routes#search-for-smartai-scripts)
- [DBC](https://github.com/ShinDarth/TC-JSON-API/wiki/Search-routes#search-for-dbc)


### Search for Creatures

Route:  `/search/creature/`

Optional multiple parameters: **id**, **name**, **subname**.

Example: retrieve a creature having "79" in its **entry**, "tyrande" in its **name** and "high" in its **subname**

`/search/creature/?id=79&name=tyrande&subname=high`


### Search for Quests

Route:  `/search/quest/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a quest having "people's" in its **name**

`/search/quest/?name=people's`


### Search for Gameobjects

Route:  `/search/gameobject/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a gameobject having "box" in its **name**

`/search/gameobject/?name=box`


### Search for Items

Route:  `/search/item/`

Optional multiple parameters: **id**, **name**.

Example: retrieve an item having "sword of" in its **name**

`/search/item/?name=sword of`


### Search for Characters

Route:  `/search/character/`

Optional multiple parameters: **id**, **account**, **name**.

Example: retrieve a character having "Madrine" in its **name**

`/search/character/?name=Madrine`

Note: it is case sensitive, so character name "Nadrine" is different than "nadrine".


### Search for SmartAI scripts

Route:  `/search/smart_scripts/`

Optional multiple parameters: **entryorgyud**, **source_type**, **comment**.

Example: retrieve all creature scripts

`/search/smart_scripts/?source_type=0`

(see [smart_scripts](http://collab.kpsn.org/display/tc/smart_scripts) table documentation).



## Search for DBC

### Achievements

Route:
`/search/dbc/achievements_wotlk/`
`/search/dbc/achievements_wod/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a achievements having "eye of" in its **name**

`/search/dbc/achievements_wotlk/?name=eye of`


### areas_and_zones_wotlk

Route:
`/search/dbc/areas_and_zones_wotlk/`
`/search/dbc/areas_and_zones_wod/`

Optional multiple parameters: **id**, **name**.

Example: retrieve an area having "Durotar" in its **name**

`/search/dbc/areas_and_zones_wotlk/?name=Durotar`

### Emotes

Route:
`/search/dbc/emotes_wotlk/`
`/search/dbc/emotes_wod/`

Optional multiple parameters: **id**, **name**.

Example: retrieve an emotes having "oneshot" in its **name**

`/search/dbc/emotes_wotlk/?name=oneshot`

### Factions

Route:
`/search/dbc/factions_wotlk/`
`/search/dbc/factions_wod/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a factions having "Stormwind" in its **name**

`/search/dbc/emotes_wotlk/?name=Stormwind`

### Languages

Route:
`/search/dbc/languages_wotlk/`
`/search/dbc/languages_wod/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a languages having "Danassian" in its **name**

`/search/dbc/emotes_wotlk/?name=Danassian`


### maps

Route: `/search/dbc/maps_wotlk/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a map having "Ruby Sanctum" in its **name**

`/search/dbc/maps_wotlk/?name=Ruby Sanctum`


### Languages

Route:
`/search/dbc/player_titles_wotlk/`
`/search/dbc/player_titles_wod/`

Optional multiple parameters: **id**, **title**.

Example: retrieve a player title having "Danassian" in its **title**

`/search/dbc/player_titles_wotlk/?title=Danassian`


### skills

Route:
`/search/dbc/skills_wotlk/`
`/search/dbc/skills_wod/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a map having "Beast Mastery" in its **name**

`/search/dbc/skills_wotlk/?name=Beast Mastery`


### Sound Entries

Route:
`/search/dbc/sound_entries_wotlk/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a sound having "arcane" in its **name**

`/search/dbc/sound_entries_wotlk/?title=arcane`


### spells

Route: `/search/dbc/spells_wotlk/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a spell having "Ambush" in its **name**

`/search/dbc/spells_wotlk/?name=Ambush`

### Taxi Nodes

Route:
`/search/dbc/taxi_nodes_wotlk/`
`/search/dbc/taxi_nodes_wod/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a taxi node having "arcane" in its **name**

`/search/dbc/taxi_nodes_wotlk/?title=arcane`

