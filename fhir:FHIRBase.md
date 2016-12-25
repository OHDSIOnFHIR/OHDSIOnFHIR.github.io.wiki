
## Notes

```xml

$ sudo apt-get update
$ sudo apt-get -y upgrade
$ sudo apt-get install postgresql-contrib-9.5 postgresql-9.5-plv8  -qq -y
$ psql -c "CREATE USER \"fhirserver\" WITH PASSWORD 'fhirserver'"
$ psql -c 'CREATE DATABASE fhirbase;' -U fhirserver
$ cd /etc/postgresql/9.5/main/postgresql.conf
$ sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'postgres';"


```


## Userful Links
* https://fhirbase.github.io/index.html
* https://github.com/fhirbase/fhirbase-plv8
* https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04
* https://www.rosehosting.com/blog/how-to-install-pip-on-ubuntu-16-04/