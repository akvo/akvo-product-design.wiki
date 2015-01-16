#### Postgres
PostgreSQL database with PostGIS extention. Used to store users and data tables.

#### CartoDB-PostgreSQL extension
The CartoDB PostgreSQL extension is a module to load into each CartoDB user database to perform cartodb-specific security and functionality checks.
More info: https://github.com/CartoDB/cartodb-postgresql/wiki, https://github.com/CartoDB/cartodb-postgresql

####CartoDB-PLpgSQL extension
CartoDB uses a number of custom PLpgSQL functions to perform special tasks. 
More info: https://github.com/CartoDB/cartodb-postgresql/wiki/CartoDB-PLpgSQL

#### Redis
Redis server, used to cache image tiles and user information

#### Windshaft-cartodb
Node.js app. Maps tile API. Used to generate maps based on data hosted in postgres and styled using CartoCSS. API generates a XYZ-based URL to fetch Web Mercator projected tiles using web clients such as Leaflet, Google Maps, or OpenLayers.

Two types of maps are possible:
* Anonymous maps - public cartoDB data
* Named maps - access to private data

More info: http://docs.cartodb.com/cartodb-platform/maps-api.html

#### Cartodb-SQL-API
Node.js app. CartoDB’s SQL API allows a client to interact with tables and data in the postgres database as if running SQL statements against a normal database.

More info: http://docs.cartodb.com/cartodb-platform/sql-api.html
 
#### Cartodb Rails web server
Serves the Cartodb dashboard, and handles the import API (http://docs.cartodb.com/cartodb-platform/import-api.html)