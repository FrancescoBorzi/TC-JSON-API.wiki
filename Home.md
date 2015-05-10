# Available routes

In order to perform calls to the API, you have to send http request to the **public** directory. 
For example, if you have installed your API in under the "TC-JSON-API" directory inside your local web server main directory, you have to perform an http request to:

`http://localhost/TC-JSON-API/public/route`

replacing _/route_ with whatever you are looking for. Example: 

`http://localhost/TC-JSON-API/public/creature/template/6`

Below are listed all available resources provided by the API [routes](https://github.com/ShinDarth/TC-JSON-API/blob/master/app/Http/routes.php):

- [World database routes](https://github.com/ShinDarth/TC-JSON-API/wiki/World-routes)
- [Characters database routes](https://github.com/ShinDarth/TC-JSON-API/wiki/Characters-routes)
- [Auth database routes](https://github.com/ShinDarth/TC-JSON-API/wiki/Auth-routes)

If you don't want the API to share the datas of all databases, just configure the database you need in your **.env** config file.