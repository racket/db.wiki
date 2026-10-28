# API reference
- [SQLBindParameter](https://docs.microsoft.com/en-us/sql/odbc/reference/syntax/sqlbindparameter-function)
- [Appendix D: Data types](https://docs.microsoft.com/en-us/sql/odbc/reference/appendixes/appendix-d-data-types)
- [64-bit info](https://docs.microsoft.com/en-us/sql/odbc/reference/odbc-64-bit-information)
- [Overriding Default Precision and Scale for Numeric Data Types](https://docs.microsoft.com/en-us/sql/odbc/reference/appendixes/overriding-default-precision-and-scale-for-numeric-data-types)
- [SQLSetDescField](https://docs.microsoft.com/en-us/sql/odbc/reference/syntax/sqlsetdescfield-function)

# "Supported" drivers

The following drivers have been tested and mostly work.
See also `db-test/tests/db/test-dsn.rktd`.

## MS SQL Server

ODBC Driver 18 for SQL Server:
- No quirks (currently) required.
- Using `#:strict-parameter-types? #t` seems to work.

ODBC Driver 17 for SQL Server:
- same as v18 except test involving non-BMP unicode strings fails

FreeTDS (tdsodbc 1.3.6):
- Needs quirks: `no-c-numeric`, `string-longvarchar-always`, `bytes-longvarbinary-always`
- Using `#:strict-parameter-types? #t` seems to work.

## Oracle

- Needs quirks: `no-c-bigint`, `no-get-c-binary`
- Using `#:strict-parameter-types? #t` gives all params type varchar; do not use.

## DB2

- Needs quirks: `no-c-numeric`
- Using `#:strict-parameter-types? #t` seems to work.

# "Unsupported" drivers

## Firebird

- The Firebird ODBC driver maps Firebird SQL result types to ODBC types in a way that makes automatic type conversions (as this library attempts to do) difficult. In particular, the types `INT128`, `DECIMAL`, `VARBINARY` are effectively unusable.
- Needs `#:character-mode 'utf-8`.
- No quirks currently help.
