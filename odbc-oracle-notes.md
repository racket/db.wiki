See summary at [[ODBC]].

# Development notes

## Notes to self

Fetching `DECIMAL/NUMERIC` fields works using `SQL_ARD_TYPE`.

## ODBC Configuration

Issue: tests fail with "[unixODBC][Oracle][ODBC][Ora]ORA-12516: TNS:listener could not find available handler with matching protocol stack"
- symptom of too many concurrent connections: https://community.oracle.com/thread/362226
- fix: increase processes; see http://oraegy.blogspot.cz/2012/11/how-to-increase-processes.html

## Issues

Issue: `SQL_C_[SU]BIGINT` not supported
- https://docs.oracle.com/database/121/UNXAR/app_odbc.htm#UNXAR014
- added `no-c-bigint` quirk to work around

Issue: `TIME` type broken
- `(prepare c "select time '12:34:56' as thing from dual")` raises error: "bytes->string/utf-8: ending index is out of range; ending index: 11040..."
- `SQLDescribeCol` returns garbage size for column name, garbage typeid (varies run to run)

Issue: some tests failed because Oracle sometimes converts Integer (values/fields) to Decimal (and then Real?)
- https://stackoverflow.com/questions/24023318/oracle-returns-decimal-for-a-certain-number4-column
- https://stackoverflow.com/questions/1801608/select-1-from-in-oracle-returns-a-decimal-type
- adapted test code in a few places

Issue: numeric roundtrip test fails because parameter sent as `SQL_C_DOUBLE`.
- FIXME: add option to send exact as numeric (if exact? if ...?)

Issue: `DATE` type returned as `sql-timestamp`
- https://docs.oracle.com/cd/E11882_01/server.112/e10729/ch4datetime.htm#NLSPG004

Issue: sometimes quitting interactive racket hangs when connection is open
- the following interactions seem to reliably produce a hang-on-exit:

      > (begin (require db) (define c (dsn-connect 'ora)))
      > (define p (prepare c "select cast(17 as integer) from dual"))
      > (define p2 (prepare c "select cast(17 as integer) from dual"))

- seems to require at least two statements prepared (?)
- doesn't hang if only one statement allocated
- doesn't hang if connection disconnected (explicitly or via custodian shutdown)
- doesn't hang if statements freed explicitly with `(send p finalize #t)`
- gdb backtrace

      #0  0x00007f07354b5945 in pthread_cond_wait@@GLIBC_2.3.2 ()    from /lib64/libpthread.so.0
      #1  0x00007f0723691057 in SltsPrWrite ()    from /usr/lib/oracle/11.2/client64/lib/libclntsh.so.11.1
      #2  0x00007f0725a7ccdb in bccFreeProcess ()   from /usr/lib/oracle/11.2/client64/lib/libsqora.so.11.1
      #3  0x00007f0725a8cb11 in _LibProc ()   from /usr/lib/oracle/11.2/client64/lib/libsqora.so.11.1
      #4  0x00007f0725a8cce5 in finiSqora ()   from /usr/lib/oracle/11.2/client64/lib/libsqora.so.11.1
      #5  0x00007f0725a24d12 in __do_global_dtors_aux ()   from /usr/lib/oracle/11.2/client64/lib/libsqora.so.11.1
      #6  0x00007fffa665c480 in ?? () 
      #7  0x00007f0725a8cdb1 in _fini ()   from /usr/lib/oracle/11.2/client64/lib/libsqora.so.11.1
