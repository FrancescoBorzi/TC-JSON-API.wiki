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

To retrive the basic informations of all currently online characters:

`/online`


## TODO: More Character routes will be available soon!