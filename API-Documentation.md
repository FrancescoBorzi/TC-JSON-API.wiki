# Available routes

In order to perform calls to the API, you have to send http request to the **public** directory. 
For example, if you have installed your API in under the "TC-JSON-API" directory inside your local web server main directory, you have to perform an http request to:

`http://localhost/TC-JSON-API/public/route`

replacing _/route_ with whatever you are looking for. Example: 

`http://localhost/TC-JSON-API/public/creature/template/6`

Below are listed all available resources provided by the API [routes](https://github.com/ShinDarth/TC-JSON-API/blob/master/app/Http/routes.php).

## Creatures

Given the **numeric** creature_template.id {id} of a creature, retrieve all creature template fields using:

`/creature/template/{id}`

Given a string {name}, retrieve all creatures having the string {name} in their **creature_template.name**:

`/creature/template/{name}`

It is possible to optionally pass a string {subname?} in order to further filtering the results, retrieving all creatures having {name} in their **creature_template.name** and {subname?} in their **creature_template.subname**:

`/creature/template/{name}/{subname?}`

For further informations about **creature_template** fields see [TrinityCore documentation](http://collab.kpsn.org/display/tc/creature_template).


## Gameobjects

TODO

## Items

TODO

## Quests

TODO

## Loot templates

TODO
