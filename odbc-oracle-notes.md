# ODBC Oracle Notes

Whenever using oracle software, must set `ORACLE_HOME` env var:
- `export ORACLE_HOME=/u01/app/oracle/product/11.2.0/xe`
- `export LD_LIBRARY_PATH=/usr/lib/oracle/11.2/client64/lib` (or 12.2, for newer version)

## Setup

- `yum install bc nmap-ncat`
- run `rpm` on downloaded file
- Post-install configuration: as root `/etc/init.d/oracle-xe configure`
  - 8080, 1521, (standard password, but letters only)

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

## ODBC Configuration

References:
- Client libs: http://www.oracle.com/technetwork/topics/linuxx86-64soft-092277.html
- ODBC: http://www.oracle.com/technetwork/database/features/oci/odbc-ic-releasenotes-094306.html

Issue: cannot load driver library
- error: `odbc-connect: [unixODBC][Driver Manager]Can't open lib '/usr/lib/oracle/11.2/client64/lib/libsqora.so.11.1' : file not found`; but it's there!
- discovered not executable, made executable, still didn't work
- searched: https://community.oracle.com/thread/2594875, https://www.centos.org/forums/viewtopic.php?t=58056
- unixODBC pkg doesn't provide `/usr/lib64/libodbcinst.so.1` (it provides `.so.2`); so create soft link; fixed!

Now the following works:
- `(odbc-driver-connect "DRIVER=Oracle11g;DBQ=localhost:1521/XE;UID=ryan;PWD=XXXX")`
- refs: https://stackoverflow.com/questions/11098289/, https://github.com/mkleehammer/pyodbc/wiki/Connecting-to-Oracle-from-RHEL-or-Centos
- but how to set up a DSN?

Issue: cannot connect with ODBC DSN
- fix? : http://dbtricks.com/?p=55
- The `odbc.ini` field corresponding to "TNS Service Name" is apparently `ServerName`
  - https://stackoverflow.com/questions/30537722/how-do-you-configure-unix-odbc-on-a-linux-server
  - https://stackoverflow.com/questions/36499998/connecting-oracle-with-unixodbc-tnsnet-service-name-is-incorrectly-specified
  - https://gerardnico.com/db/oracle/odbc_linux

Issue: tests fail with "[unixODBC][Oracle][ODBC][Ora]ORA-12516: TNS:listener could not find available handler with matching protocol stack"
- symptom of too many concurrent connections: https://community.oracle.com/thread/362226
- fix: increase processes; see http://oraegy.blogspot.cz/2012/11/how-to-increase-processes.html

Issue: `(prepare c "select time '12:34:56' as thing from dual")` raises error: "bytes->string/utf-8: ending index is out of range; ending index: 11040..."
- `SQLDescribeCol` returns garbage size for column name
