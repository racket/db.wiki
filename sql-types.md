# SQL Types

Notes on SQL types, particular character/binary types,
particularly for different ODBC drivers.

## MS SQL Server

| SQL Type    | ODBC Type           |
|-------------|---------------------|
| `char`      | `SQL_CHAR`          |
| `varchar`   | `SQL_VARCHAR`       |
| `text`      | `SQL_LONGVARCHAR`   |
| `nchar`     | `SQL_WCHAR`         |
| `nvarchar`  | `SQL_WVARCHAR`      |
| `ntext`     | `SQL_WLONGVARCHAR`  |
| `binary`    | `SQL_BINARY`        |
| `varbinary` | `SQL_VARBINARY`     |
| `image`     | `SQL_LONGVARBINARY` |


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
