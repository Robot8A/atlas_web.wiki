# Set up
## Installation of PostgreSQL
PostgreSQL is a database system, where our data will be stored. PostgreSQL works well with an extension, PostGIS, for geospatial data. This allows to store geospatial data and work with it in an easy way.

- For installing PostgreSQL, please follow the steps in here: https://www.postgresql.org/docs/
- For installing PostGIS, please follow the steps in here: https://postgis.net/docs/

The recommended, and fastest, way of installing is by launching the postgis/postgis Docker Image: https://registry.hub.docker.com/r/postgis/postgis/

Create a new database and activate (create) the PostGIS extension on it: https://postgis.net/workshops/postgis-intro/creating_db.html

## Installation of GeoServer
GeoServer is a program that provides geodata transformation from different sources (database, file, remote sources) into layers, and serves them in the OGC standard services: WMS, WFS, WCS. This allows other programs to fetch data in an standarized way, making the development of webmaps easy.

- For installing GeoServer, please follow the steps in here: https://docs.geoserver.org/
- With docker, please follow https://hub.docker.com/r/kartoza/geoserver

## Upload data
See [Database structure](https://github.com/Robot8A/atlas_web/wiki/Database-structure)

Keeping a regular backup of your database is recommended.

## Running web page
The easiest way is to run the httpd Docker Image: https://hub.docker.com/_/httpd

Run it with
`docker run -dit --name <container-name> -p 80:80 -p 443:443 httpd`

After it is running, enter into it with `docker exec -it <container-name> /bin/bash`.

--OPTIONAL SSL CONFIG

Activate the SSL by running
`sed -i \
-e 's/^#\(Include .*httpd-ssl.conf\)/\1/' \
-e 's/^#\(LoadModule .*mod_ssl.so\)/\1/' \
-e 's/^#\(LoadModule .*mod_socache_shmcb.so\)/\1/' \
conf/httpd.conf`

And copying the certificate files to `conf`.

--END OPTIONAL SSL CONFIG

Still inside the container, clone this github repository, and change the cloned directory name to `htdocs`. For updating the web page each time, do `git pull`.

## Server architecture summary
3 docker containers:
- PostgreSQL (:5432)
- GeoServer (:8080)
- Apache HTTPD (:80 & :443)

PostgreSQL <- SQL Query -> GeoServer <- WFS JSONP -> Apache