# ODBC DB2 Notes

## Issue: decimal/numeric results don't work

[This page](https://www.ibm.com/support/knowledgecenter/en/SSEPEK_12.0.0/odbc/src/tpc/db2z_funcsum.html) suggests
that DB2 does not support `SQLSetDescField`, which means that the `set-numeric-descriptors` method (which sets
the precision, etc) won't work.

In fact, when I check the result of `(SQLSetDescField/Int hdesc i SQL_DESC_TYPE SQL_C_NUMERIC)`, I get `-1`
(`SQL_ERROR`), but no diagnostic.

[These docs](https://www.ibm.com/support/knowledgecenter/en/SSEPGG_10.5.0/com.ibm.db2.luw.apdv.cli.doc/doc/r0000651.html) indicate that the current code is using the wrong convention for calling `SQLSetDescField`
with an integer value, but after fixing that issue the function still returned `-1` without diagnostic.

I also tried changing the numeric/decimal case to use `SQL_C_NUMERIC` directly rather than `SQL_ARD_TYPE`,
but it still failed (but with a different message).
