# Add Postgis Data for Debian/Ubuntu/Kubuntu OS

### Install Postgis

```sh
sudo apt-get update
sudo apt-get install -qq libgeos-dev libproj-dev postgresql-9.1-postgis
```

### Add Postgis 1.5 to database

```sh
createlang -U chouette plpgsql chouette_dev
psql -U chouette -d chouette_dev -f /usr/share/postgresql/9.1/contrib/postgis-1.5/postgis.sql
psql -U chouette -d chouette_dev -f /usr/share/postgresql/9.1/contrib/postgis-1.5/spatial_ref_sys.sql
```
