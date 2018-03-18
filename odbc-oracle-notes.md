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

Create a new user:
- https://stackoverflow.com/questions/27357493/how-to-create-new-database-in-oracle-11g-express-edition
- `create user ryan identified by password;` -- note, password not quoted!
- `grant dba, resource, connect to ryan;`

Misc other links:
- https://www.linkedin.com/pulse/simplified-oracle-11g-database-command-line-linux-basic-nelson
- https://www.thegeekstuff.com/2017/01/create-database-oracle/comment-page-1/
- http://www.oracle.com/technetwork/developer-tools/apex/documentation/doc-093691.html
- https://docs.oracle.com/cd/E17781_01/admin.112/e18585/toc.htm#XEGSG101
- http://www.oracle.com/webfolder/technetwork/tutorials/obe/db/11g/r1/prod/install/dbinst/dbinst.htm

## Setup 12c

Failed because of X11 issues.

Reference
- https://www.howtoforge.com/tutorial/how-to-install-oracle-database-12c-on-centos-7/
- https://danielwestermann.com/2013/08/11/a-simple-script-to-automate-the-oracle-12c-setup/
