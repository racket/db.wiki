The tests in `db-test` use the db library's DSN mechanism (note, based on but separate from ODBC DSNs) to parameterize tests over the database backends. The tests can be run using local database servers, remote servers, servers on VMs, or servers in containers. Container-based testing is especially convenient, so a script and DSN file for container-based testing are included in the source:
- `db-test/tests/db/bin/docker-util.sh` -- start/stop servers, using docker or podman
- `db-test/tests/db/test-dsn.rktd` -- DSN file with supported configurations and testing flags

This page contains notes and references from the development of the `docker-util.sh` script.

----
## PostgreSQL

References:
- https://hub.docker.com/_/postgres
- for scram-sha-256 authentication: https://github.com/docker-library/postgres/issues/726, https://github.com/docker-library/postgres/pull/713#issuecomment-614854429
- for TLS: https://github.com/docker-library/postgres/pull/152; that doesn't work, but easy to use snakeoil instead

```
docker pull postgresql
```

----
## MySQL

References:
- https://hub.docker.com/_/mysql

```
docker pull mysql
```

### MariaDB

```
docker pull mariadb
```

The server can be started using the same command as for `mysql`, just replacing `mysql` with `mariadb`.

----
## Oracle

References:
- https://container-registry.oracle.com/ords/ocr/ba/database/free

Fetching docker images:
- `podman login container-registry.oracle.com` --- requires account
- `podman pull container-registry.oracle.com/database/free:latest`
- As of 6/2/2024, this fetches "Oracle Database Free Release 23ai (23.4.0.0)", which has the SID "FREE".
  The test-dsn.rktd entries have been updated.

Installing Oracle ODBC libs on host:
- https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html

----
## DB2

References:
- https://hub.docker.com/r/ibmcom/db2
- https://www.ibm.com/support/pages/tech-tip-setting-unixodbc-driver-manager-and-odbc-environment-db2
- https://www.ibm.com/support/pages/howto-setup-odbc-application-connectivity-linux

```
docker pull ibmcom/db2
```

Setting up ODBC:
- https://www.ibm.com/support/knowledgecenter/SSEPGG_11.1.0/com.ibm.db2.luw.apdv.cli.doc/doc/t0061216.html
- https://www.ibm.com/support/knowledgecenter/en/SSEPGG_11.1.0/com.ibm.swg.im.dbclient.install.doc/doc/t0060690.html
- can avoid db2dsdriver.cfg by using connection string, eg
  - `DRIVER=Db2;Database=testdb;Hostname=localhost;Port=50001;UID=db2inst1;PWD=db2pwd`
- connecting to server is very slow if there is no existing connection
  - adding `'keep-unused-connection` to test suite drops time from 150s to less than 1s
  - probably related: https://stackoverflow.com/questions/25788253/connecting-to-db2-through-odbc-is-extremely-slow (see answer re `ACTIVATE`)

----
## MS SQL Server

References:
- https://hub.docker.com/_/microsoft-mssql-server
- https://www.freetds.org/userguide/dsnless.html

----
## Cassandra

References:
- https://hub.docker.com/_/cassandra
