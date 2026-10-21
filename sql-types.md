# SQL Types

Notes on SQL types, particular character/binary types,
particularly for different ODBC drivers.

## MS SQL Server

Reference: https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql

| SQL Type    | ODBC Type           | Max                         |
|-------------|---------------------|-----------------------------|
| `char`      | `SQL_CHAR`          | 8000 bytes                  |
| `varchar`   | `SQL_VARCHAR`       | 8000 bytes / `max`=2^31     |
| `text`      | `SQL_LONGVARCHAR`   | 2^31 chars                  |
| `nchar`     | `SQL_WCHAR`         | 4000 "chars" (UTF-16 codes) |
| `nvarchar`  | `SQL_WVARCHAR`      | 4000 "chars" / `max`=2^31   |
| `ntext`     | `SQL_WLONGVARCHAR`  | 2^30 chars                  |
| `binary`    | `SQL_BINARY`        | 8000 bytes                  |
| `varbinary` | `SQL_VARBINARY`     | 8000 bytes / `max`=2^31     |
| `image`     | `SQL_LONGVARBINARY` | 2^31 bytes                  |

- [`char`, `varchar`](https://learn.microsoft.com/en-us/sql/t-sql/data-types/char-and-varchar-transact-sql)
  - Since SQL Server 2019: "when a UTF-8 enabled collation is used, these data
    types store the full range of Unicode character data, and use the UTF-8
    character encoding"
    - see https://techcommunity.microsoft.com/blog/sqlserver/introducing-utf-8-support-for-sql-server/734928
    - example collation: `COLLATE LATIN1_GENERAL_100_CI_AS_SC_UTF8`
    - set database collation: `ALTER DATABASE $dbname COLLATE $collation ;`
      - [get collation](https://learn.microsoft.com/en-us/sql/relational-databases/collations/view-collation-information):
      - `SELECT CONVERT (varchar(256), SERVERPROPERTY('collation'));`
      - `SELECT CONVERT (varchar(256), DATABASEPROPERTYEX('database_name','collation'));`
  - If `n` not specified for `CAST` or `CONVERT`, defaults to 30.
  - Use database default collation unless overridden with `COLLATE` clause.
- [`ntext`, `text`, and `image`](https://learn.microsoft.com/en-us/sql/t-sql/data-types/ntext-text-and-image-transact-sql)
  - deprecated: use `nvarchar(max)`, `varchar(max)`, and `varbinary(max)` instead
  - `text` is "non-Unicode" data, unclear if affected by db collation
- [`nchar`, `nvarchar`](https://learn.microsoft.com/en-us/sql/t-sql/data-types/nchar-and-nvarchar-transact-sql)
  - Since SQL Server 2012: UTF-16 or UCS-2
- [conversions](https://learn.microsoft.com/en-us/sql/t-sql/functions/cast-and-convert-transact-sql)

## Oracle

| SQL Type        | ODBC Type                     | Notes |
|-----------------|-------------------------------|-------|
| `CHAR`          | `SQL_CHAR`                    |       |
| `VARCHAR2`      | `SQL_VARCHAR`                 |       |
| `NUMERIC`       | `SQL_NUMERIC` or `SQL_DOUBLE` |       |
| `BINARY_FLOAT`  | `SQL_REAL`                    |       |
| `BINARY_DOUBLE` | `SQL_DOUBLE`                  |       |
| `LONG`          | `SQL_LONGVARCHAR`             |       |
| `LONG RAW`      | `SQL_LONGVARBINARY`           |       |
| `RAW`           | `SQL_BINARY`                  |       |
| `BLOB`          | `SQL_LONGVARBINARY`           |       |
| `CLOB`          | `SQL_LONGVARCHAR`             |       |

VARCHAR2 max len: 4000 bytes standard, up to 32KiB by setting

## DB2

| SQL Type  | ODBC Type                           | Notes |
|-----------|-------------------------------------|-------|
| `BLOB`    | `SQL_LONGVARBINARY` (or `SQL_BLOB`) |       |
| `CHAR`    | `SQL_CHAR`                          |       |
| `VARCHAR` | `SQL_VARCHAR`                       |       |
| `CLOB`    | `SQL_LONGVARCHAR`                   |       |
| `DBCLOB`  | `SQL_WLONGVARCHAR`                  |       |
