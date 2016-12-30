
## Notes

```xml

$ sudo apt-get update
$ sudo apt-get -y upgrade
$ sudo apt-get install postgresql-contrib-9.5 postgresql-9.5-plv8  -qq -y
$ psql -c "CREATE USER \"fhirserver\" WITH PASSWORD 'fhirserver'"
$ psql -c 'CREATE DATABASE fhirbase;' -U fhirserver
$ cd /etc/postgresql/9.5/main/postgresql.conf
$ sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'postgres';"

# development installation
$ sudo apt install libpq-dev
$ nvm install node
$ sudo  npm install -g coffee-script

# install node < 0.12 by nvm for example
sudo apt-get install postgresql-contrib-9.4 postgresql-9.4-plv8  -qq -y

git clone https://github.com/fhirbase/fhirbase-plv8
cd fhirbase-plv8
git submodule init && git submodule update

npm install && cd plpl && npm install
npm install -g mocha && npm install -g coffee-script

psql -c "CREATE USER fb WITH PASSWORD 'fb'"
psql -c 'ALTER ROLE fb WITH SUPERUSER'
psql -c 'CREATE DATABASE fhirbase;' -U postgres
psql -c '\dt' -U postgres

export DATABASE_URL=postgres://fb:fb@localhost:5432/fhirbase

# build migrations
coffee  utils/generate_schema.coffee -n  | psql fhirbase
```

## JSON and SQL

```xml

SELECT jsonb_array_elements(jsonb_array_elements (conceptmap.resource->'group')-> 'element')->>'code'  as sourceCode, 
jsonb_array_elements(jsonb_array_elements (conceptmap.resource->'group')-> 'element')->'target' as targetCode
from conceptmap ;



```



## Userful Links
* https://fhirbase.github.io/index.html
* https://github.com/fhirbase/fhirbase-plv8
* https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04
* https://www.rosehosting.com/blog/how-to-install-pip-on-ubuntu-16-04/
* http://www.postgresqlstudio.org/
* https://github.com/google/gson
* https://blog.codeship.com/unleash-the-power-of-storing-json-in-postgres/
* http://www.cmwolfe.net/2015/01/04/postgres_94_json/