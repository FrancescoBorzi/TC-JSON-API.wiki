# DBC routes

Here are listed all routes providing information from the **sqlite database** of the Discover-'s SAI Editor **/storage/database/sqlite_database.db** file.
Available routes:

- [Achievements](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#achievements)
- [Areas and Zones](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#areas_and_zones)
- [Areatriggers](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#areatriggers)
- [Emotes](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#emotes)
- [Factions](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#factions)
- [Languages](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#languages)
- [Maps](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#maps)
- [Player Titles](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#player_titles)
- [Skills](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#skills)
- [Sound Entries](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#sound_entries)
- [Spells](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#spells)
- [Taxi Nodes](https://github.com/ShinDarth/TC-JSON-API/wiki/DBC-routes#taxi_nodes)


## Achievements

Given the **numeric** {id} of an achievement, retrieve the couple (id, name) of the achievement:

`/dbc/achievements_wotlk/{id}`

`/dbc/achievements_wod/{id}`


## Areas and Zones

Given the **numeric** {id} of an area or zone, retrieve the row (id, m_ParentAreaID, m_AreaName_lang) of the area or zone:

`/dbc/areas_and_zones_wotlk/{id}`

`/dbc/areas_and_zones_wod/{id}`


## Areatriggers

Given the **numeric** {id} of an areatrigger, retrieve the row (m_id, m_mapId, m_posX, m_posY, m_posZ) of the areatrigger:

`/dbc/areatriggers_wotlk/{id}`

`/dbc/areatriggers_wod/{id}`


## Emotes

Given the **numeric** {id} of an emote, retrieve the couple (id, emote):

`/dbc/emotes_wotlk/{id}`

`/dbc/emotes_wod/{id}`


## Factions

Given the **numeric** {id} of a faction, retrieve the couple (m_ID, m_name_lang_1) of the faction:

`/dbc/factions_wotlk/{id}`

`/dbc/factions_wod/{id}`


## Languages

Given the **numeric** {id} of a language, retrieve the couple (id, name) of the language:

`/dbc/languages_wotlk/{id}`

`/dbc/languages_wod/{id}`


## Maps

Given the **numeric** {id} of a map, retrieve the couple (id, map) of the map:

`/dbc/maps_wotlk/{id}`

TODO: maps_wod

## Player Titles

Given the **numeric** {id} of a player title, retrieve the couple (id, title) of the player title:

`/dbc/player_titles_wotlk/{id}`

`/dbc/player_titles_wod/{id}`


## Skills

Given the **numeric** {id} of a skill, retrieve the couple (id, name) of the skill:

`/dbc/skills_wotlk/{id}`

`/dbc/skills_wod/{id}`


## Sound Entries

Given the **numeric** {id} of a sound entry, retrieve the couple (id, name) of the sound entry:

`/dbc/sound_entries_wotlk/{id}`

TODO: sound_entries_wod

## Spells

Given the **numeric** {id} of a spell, retrieve the couple (ID, spellName) of the spell:

`/dbc/spells_wotlk/{id}`

TODO: spells_wod


## Taxi Nodes

Given the **numeric** {id} of a taxi node, retrieve the couple (ID, taxiName) of the taxi node:

`/dbc/taxi_nodes_wotlk/{id}`

`/dbc/taxi_nodes_wod/{id}`
