# Supported DB systems
- [PostgreSQL](https://www.postgresql.org/)
  - [CockroachDB](https://www.cockroachlabs.com/)
    - PostgreSQL wire protocol: https://www.cockroachlabs.com/docs/stable/frequently-asked-questions.html
    - compatibility: https://www.cockroachlabs.com/blog/why-postgres/
  - [Timescale](https://www.timescale.com/)  -- built on postgresql
    - compatible: https://docs.timescale.com/v1.2/faq
- [MySQL](https://mysql.com/)
  - [MariaDB](https://mariadb.org/)
- [SQLite3](https://www.sqlite.org/index.html)
- [Cassandra](http://cassandra.apache.org/)
  - [Scylla](https://www.scylladb.com/)
    - uses CQL binary protocol v3: https://docs.scylladb.com/getting-started/scylla_drivers/

# Other DB systems
- [MongoDB](https://www.mongodb.com/) -- document db
- [RethinkDB](https://www.rethinkdb.com/) -- document db
- [Redis](https://redis.io/) -- in-memory "store" w/ rich values
  - protocol: https://redis.io/topics/protocol
- Apache [CouchDB](https://couchdb.apache.org/) -- JSON document?
  - protocol: HTTP+JSON, http://docs.couchdb.org/en/stable/api/index.html
  - nearly just store + retrieve?
  - guide: http://guide.couchdb.org/
- Google [BigQuery](https://cloud.google.com/bigquery/)
  - protocols: REST/HTTP vs gRPC: https://cloud.google.com/apis/docs/client-libraries-explained
- [Firebird](http://www.firebirdsql.org/) -- relational
- Amazon [DynamoDB](https://docs.aws.amazon.com/dynamodb/) -- nosql
  - protocol: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Programming.LowLevelAPI.html
- Apache [Hive](https://cwiki.apache.org/confluence/display/Hive/Home) -- SQL-like?
  - protocol: Thrift-based
- [Neo4j](https://neo4j.com/) -- graph db
  - protocols https://neo4j.com/developer/language-guides/
    - Bolt: https://boltprotocol.org/
    - HTTP? (deprecated?)
- [PrestoDB](https://prestodb.github.io/docs/current/index.html)
  - protocol: HTTP: https://github.com/prestodb/presto/wiki/HTTP-Protocol
- Apache [Impala](https://impala.apache.org/)
  - protocol: compatible with Apache Hive?
- Apache [Accumulo](https://accumulo.apache.org/)
  - protocol: Thrift-based
- [Bedrock](https://bedrockdb.com/)
  - protocol: speaks MySQL protocol, also has text/json-based custom protocol

## References
- https://geekflare.com/open-source-database/

----
# System-specific notes

## MySQL protocol references

Protocol:
- https://dev.mysql.com/doc/internals/en/client-server-protocol.html
- https://dev.mysql.com/doc/dev/mysql-server/latest/PAGE_PROTOCOL.html

Authentication:
- sha2 authentication:
  - https://dev.mysql.com/doc/dev/mysql-server/latest/page_caching_sha2_authentication_exchanges.html
  - https://dev.mysql.com/doc/refman/8.0/en/caching-sha2-pluggable-authentication.html
  - https://mysqlserverteam.com/mysql-8-0-4-new-default-authentication-plugin-caching_sha2_password/
- MariaDB: https://mariadb.org/history-of-mysql-mariadb-authentication-protocols/

X Protocol:
- https://mysqlserverteam.com/mysql-5-7-12-part-3-more-than-just-sql/

How character and binary types are reported in the protocol, as parameters and as results:
| Column type   | Param (until v5.7.x) | Params (v8.0+)      | Result              |
|---------------|----------------------|---------------------|---------------------|
| char(10)      | var-string (binary)  | var-string ()       | string ()           |
| varchar(10)   | .                    | var-string ()       | var-string ()       |
| text          | .                    | long-blob ()        | blob (blob)         |
| binar(10)     | .                    | var-string (binary) | string (binary)     |
| varbinary(10) | .                    | var-string (binary) | var-string (binary) |
| blob          | .                    | long-blob (binary)  | blob (blob binary)  |
