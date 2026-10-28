See summary at [[ODBC]].

# Development notes

## Issue: `VARCHAR` as UTF8 needs `NLS_LANG`

Treating `VARCHAR` as UTF8 fails, despite server/database charset settings, if *ODBC client locale* is not set to accept UTF8.
Setting the client locale can apparently only be done via environment variable:
- https://stackoverflow.com/questions/1998771/in-oracle-how-do-i-change-my-session-to-display-utf8
- https://docs.oracle.com/en/database/oracle/oracle-database/26/nlspg/setting-up-globalization-support-environment.html
- https://docs.oracle.com/en/database/oracle/oracle-database/26/odbcd/unicode-support.html
- https://www.oracle.com/database/technologies/faq-nls-lang.html

Workaround: `export NLS_LANG=AMERICAN_AMERICA.AL32UTF8` (or similar) before running tests

## Issue: SQLGetData with SQL_C_BINARY loses data

A `VARBINARY` roundtrip test with 256 bytes failed because the result was shorter; specifically, the 51st expected byte was dropped. The initial buffer is 50 bytes. Testing with other initial buffer sizes confirmed that the boundary between first and second `SQLGetData` calls would have a missing byte.

Googling "oracle sqlgetdata with sql_c_binary bug" produced the following:
> [...]<br>
> 2. Multi-Chunk Retrieval Truncation (Off-by-One Byte Loss)<br>
> If you use a loop to pull data in sequential chunks (e.g., passing a 256-byte or 4096-byte buffer until SQL_SUCCESS_WITH_INFO stops returning), the driver can experience an off-by-one byte truncation at the boundary of every single chunk. (php link)<br>
> The Cause: The driver natively expects null-terminators (\0) when calculating string buffer limits (SQL_C_CHAR / SQL_C_WCHAR). When configured for strict binary arrays (SQL_C_BINARY), it incorrectly tries to adjust the buffer size pointer as if a null-terminator was injected, discarding the final payload byte of each block. (mysql bug link)<br>
> The Fix: If you cannot update the driver, bypass piecewise SQLGetData loop mechanics by setting your target chunk sizes significantly higher than your maximum payload size, forcing the driver to complete the operations in a single fetch block. (php link)<br>
> [...]

Links:
- https://bugs.mysql.com/bug.php?id=34429 (similar but unrelated)
- https://bugs.php.net/bug.php?id=80783
- https://bugs.php.net/bug.php?id=80460

Fix: Add `no-get-c-binary` quirk to fetch data as hex-encoded `SQL_C_CHAR` instead.

## Issue: SQLGetData of SQL_VARBINARY data with SQL_C_CHAR loses data

The initial call to `SQLGetData` uses a 50-byte buffer. For a test fetching a 256-byte result, the first call reports the length as 512 and writes less than 50 bytes of hex-encoded data; the second call reports the (remaining) length as 412 (!). The data is garbled, but it appears not to write past the end of the buffer.

Fix: Use a zero-length buffer for the first call. (Works with unixodbc, not tested on windows yet.)

## Issue: SQLGetData of SQL_LONGVARBINARY data with SQL_C_CHAR does not hex-encode

Fix: Don't apply quirk to longvarbinary case; fetching with `SQL_C_BINARY` seems to work in this case.

# Old development notes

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
