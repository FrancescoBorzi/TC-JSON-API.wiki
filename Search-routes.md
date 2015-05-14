## Search routes

List of search routes that available using multiple optional parameters.

All parameters are optional and interpreted as strings, including numeric IDs. You must pass at least one parameter for each request.

### Creature

Route:  `/search/creature/`

Parameters: **id**, **name**, **subname**.

Example: retrieve a creature having "79" in its **entry**, "tyrande" in its **name** and "high" in its **subname**

`/search/creature/?id=79&name=tyrande&subname=high`
