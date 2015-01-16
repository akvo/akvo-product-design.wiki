Database configurations are described in cartodb/config/database.yml.sample

1. In production, the table that holds cartodb internal administration stuff is `carto_db_production`. In development, it is `carto_db_development`

2. Data tables are stored in the user database.  More info on the Cartodb data table definition: https://github.com/CartoDB/cartodb-postgresql/wiki/CartoDB-user-table

3. Creating tables using the sql api: https://github.com/CartoDB/cartodb/wiki/creating-tables-though-the-SQL-API 

#### table carto_db_development
* 2 extensions: plpgsql (PL/pgSQL procedural language), and uuid-ossp (generate universally unique identifiers (UUIDs)) 
* 1 schema, public.
* 28 tables: assets, automatic_geocodings, client_applications, data_imports, feature_flags, feature_flags_users, geocodings, layers, layers_maps, layers_user_tables, layers_users, likes, logs, maps, oauth_nonces, oauth_tokens, organizations, overlays, permissions, schema_migrations, search_tweets, shared_entities, synchronization_oauths, synchronizations, tags, user_tables, users, visualizations.

#### table carto_db_dev_user_xxxxxx
* 6 extensions (cartodb, plpgsql, plpythonu, postgis, postgis_topology, schema_triggers)
* 6 schemas (cartodb, cdb, cdb_importer, public, schema_triggers, topology)


#### table template_postgis
postgis template, to be used as template for user databases


