## Notes in 2018
* BoxManage internalcommands sethduuid ohdsi-in-a-box.vdi
* https://www.anaconda.com/download/#macos

```xml
wget https://cran.rstudio.com/src/base/R-3/R-3.2.2.tar.gz
tar xvf R-3.2.2.tar.gz
cd R-3.2.2
sudo apt-get install gcc
sudo apt-get install fort77
sudo apt-get install aptitude
sudo aptitude install g++
sudo aptitude install xorg-dev
sudo aptitude install libreadline-dev
sudo aptitude install gfortran
gfortran --version
./configure
sudo add-apt-repository ppa:webupd8team/java -y
sudo apt-get update
sudo apt-get install oracle-java8-installer
sudo apt-get install oracle-java8-set-default
java -version
# need to build shared library (--enable-R-shlib)
sudo ./configure --enable-R-shlib      # the --enable-R-shlib option is needed for the RStudio IDE to work
sudo make
sudo make install
R --version



```



## Notes
* jdbc:postgresql://localhost:5432/test (lanID)
* jdbc:postgresql://localhost:5432/ohdsi (ohdsi/ohdsi)
 * ssh -N -L 5432:localhost:5432 ohdsi@ipaddress
 * /etc/postgresql/9.5/main$sudo vim pg_hba.conf
 * /etc/postgresql/9.5/main$sudo service poestgresql restart
* ifconfig
 * sudo apt-get update
 * sudo apt-get install openssh-server
 * sudo ufw allow 22
* two VMs
 * ssh -N -L 5431:localhost:5432 fhir-server@ipaddress

## Useful Links
* http://postgresapp.com
* http://stackoverflow.com/questions/18121666/connect-to-postgresql-database-in-linux-virtualbox-from-win7
 * switched to NAT and forwarded port 5432 in VirtualBox GUI
 * set listenadresses = '*' in postgresql.conf file
 * put host all all 10.0.2.1/24 md5 line in the pg_hba.conf file
 *"host all all 10.0.2.1/24 md5" with "host all all 0.0.0.0/0 trust" solved it.
* http://askubuntu.com/questions/549674/help-connecting-ubuntu-server-14-04-vm-postgres-to-postgresql-workbench-on-local
* https://linuxconfig.org/how-to-find-ip-address-on-linux
* http://askubuntu.com/questions/51925/how-do-i-configure-a-new-ubuntu-installation-to-accept-ssh-connections
* http://www.javabrahman.com/eclipse-plugins/how-to-setup-a-jpa-project-with-a-data-connection-for-mysql-in-eclipse/
* http://shengwangi.blogspot.com/2014/12/how-to-create-java-classes-from-tables.html