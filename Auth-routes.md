# Auth Database routes

Here are listed all routes providing information from the [auth database](http://collab.kpsn.org/display/tc/Auth) of TrinityCore.

## Uptime

Route: `/uptime`

Optional multiple parameters: **realmid**, **time**.

Using **realmid** parameter to choose which realm uptime to get.

Using **time** to get the string "uptime" converted into Day, Hours and Mins.

## Pulse

Route: `/pulse`

Parameters: **days**.

Get the amount of active accounts and IPs of last **days**.

Example:

`/pulse?days=7`


##TODO: More Auth routes will be available soon!