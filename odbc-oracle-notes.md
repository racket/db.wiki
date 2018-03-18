# ODBC Oracle Notes

## Setup

- `yum install bc nmap-ncat`
- run `rpm` on downloaded file
- Post-install configuration: as root `/etc/init.d/oracle-xe configure`
  - 8080, 1521, (standard password, but letters only)

Whenever using oracle software, must set `ORACLE_HOME` env var:
- `export ORACLE_HOME=/u01/app/oracle/product/11.2.0/xe`

Installation automatically creates database `XE`, user `system`, password entered in installation
- connect with `.../sqlplus system@XE`
- https://stackoverflow.com/questions/9534136/how-to-create-a-new-database-after-initally-installing-oracle-database-11g-expre

Create a new user and database:
- https://stackoverflow.com/questions/27357493/how-to-create-new-database-in-oracle-11g-express-edition
- `create user ryan identified by password;` -- note, password not quoted!
- `grant dba, resource, connect to ryan;`

## Setup 12c

Failed because of X11 issues.

Reference
- https://www.howtoforge.com/tutorial/how-to-install-oracle-database-12c-on-centos-7/
