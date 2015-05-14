List of search routes that available using multiple optional parameters.

All parameters are optional and interpreted as strings, including numeric IDs. You must pass at least one parameter for each request.

### Creature

Route:  `/search/creature/`

Optional multiple parameters: **id**, **name**, **subname**.

Example: retrieve a creature having "79" in its **entry**, "tyrande" in its **name** and "high" in its **subname**

`/search/creature/?id=79&name=tyrande&subname=high`

### Quest

Route:  `/search/quest/`

Optional multiple parameters: **id**, **name**.

Example: retrieve a quest having "people's" in its **name**

`/search/quest/?name=people's`

### Gameobject

Route:  `/search/gameobject/`

Optional multiple parameters: **id**, **name**, **subname**.

Example: retrieve a gameobject having "box" in its **name**

`/search/gameobject/?name=box`

### Item

Route:  `/search/item/`

Optional multiple parameters: **id**, **name**.

Example: retrieve an item having "sword of" in its **name**

`/search/item/?name=sword of`

### Character

Route:  `/search/character/`

Optional multiple parameters: **id**, **account**, **name**.

Example: retrieve a character having "Madrine" in its **name**

`/search/character/?name=Madrine`

Note: it is case sensitive, so character name "Nadrine" it's different than "nadrine".