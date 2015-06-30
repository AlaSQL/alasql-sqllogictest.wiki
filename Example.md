# SQLlogictest results for AlaSQL 0.1.10

_2015-06-29T08:15:38.253Z_

Results from 622 test files:

---- ---- ---- ---- ---- ---- ----
### 1/622 `test/evidence/in1.test`

_Mimic sqlite_
```sql
SELECT 1 IN t1

Cannot read property 't1' of undefined
```

```sql
SELECT 1 IN (SELECT * FROM t1)

context is not defined
```

```sql
INSERT INTO t5 SELECT * FROM t4

Cannot insert record, because it already exists in primary key index
```

```sql
INSERT INTO t4n SELECT * FROM t4

Cannot insert record, because it already exists in unique index
```

```sql
SELECT 4 IN t4n

Cannot read property 't4n' of undefined
```

#### ☓ Ran 214 tests as sqlite

* 115 failed
* 46% was OK

_Mimic postgresql_

`Halted`

_Mimic mssql_

`Halted`

_Mimic oracle_

`Halted`

_Mimic mysql_
```sql
CREATE TABLE t7(a TEXT, UNIQUE (a(1)))

Parse error on line 1:
...t7(a TEXT, UNIQUE (a(1)))
-----------------------^
Expecting 'EOF', 'WITH', 'COMMA', 'RPAR', 'PIVOT', 'UNPIVOT', 'ORDER', 'EQ', 'WHERE', 'DOT', 'UNION', 'INTERSECT', 'EXCEPT', 'FROM', 'INTO', 'CROSS', 'OUTER', 'NATURAL', 'JOIN', 'INNER', 'LEFT', 'RIGHT', 'FULL', 'SEMI', 'ANTI', 'GROUP', 'LIMIT', 'END', 'ELSE', 'SEMICOLON', 'GO', got 'LPAR'
```

```sql
INSERT INTO t7 VALUES('b')

Cannot read property 'columns' of undefined
```

#### ☓ Ran 128 tests as mysql

* 54 failed
* 57% was OK

_Mimic Unspecified DB_
#### ☓ Ran 132 tests as Unspecified DB

* 43 failed
* 67% was OK

Time: 1033ms

---- ---- ---- ---- ---- ---- ----
### 2/622 `test/evidence/in2.test`

_Mimic sqlite_
```sql
SELECT 1 FROM t1 WHERE 1 IN (SELECT 1)

context is not defined
```

#### ☓ Ran 53 tests as sqlite

* 1 failed
* 98% was OK

_Mimic postgresql_
#### ☓ Ran 45 tests as postgresql

* 1 failed
* 97% was OK

_Mimic mssql_
#### ☓ Ran 45 tests as mssql

* 1 failed
* 97% was OK

_Mimic oracle_
#### ☓ Ran 45 tests as oracle

* 1 failed
* 97% was OK

_Mimic mysql_
#### ☓ Ran 45 tests as mysql

* 1 failed
* 97% was OK

_Mimic Unspecified DB_
#### ☓ Ran 53 tests as Unspecified DB

* 1 failed
* 98% was OK

Time: 771ms

---- ---- ---- ---- ---- ---- ----
### 3/622 `test/evidence/slt_lang_aggfunc.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
SELECT total(DISTINCT x) FROM t1

Unexpected token ,
```

```sql
SELECT group_concat(DISTINCT x) FROM t1 NOT INDEXED

Parse error on line 1:
...DISTINCT x) FROM t1 NOT INDEXED
-----------------------^
Expecting 'LITERAL', 'BRALITERAL', 'EOF', 'WITH', 'COMMA', 'AS', 'LPAR', 'RPAR', 'PIVOT', 'UNPIVOT', 'ORDER', 'WHERE', 'DOT', 'UNION', 'INTERSECT', 'EXCEPT', 'FROM', 'CROSS', 'OUTER', 'NATURAL', 'JOIN', 'INNER', 'LEFT', 'RIGHT', 'FULL', 'SEMI', 'ANTI', 'ON', 'USING', 'GROUP', 'LIMIT', 'END', 'ELSE', 'SEMICOLON', 'GO', got 'NOT'
```

```sql
SELECT count(DISTINCT *) FROM t1 WHERE y='false'

No exception thrown
```

```sql
SELECT x FROM t1 WHERE x NOT NULL ORDER BY x

Parse error on line 1:
...FROM t1 WHERE x NOT NULL ORDER BY x
-----------------------^
Expecting 'IN', got 'NULL'
```

```sql
INSERT INTO t1 VALUES(1<<63,'true');

Parse error on line 1:
...RT INTO t1 VALUES(1<<63,'true');
-----------------------^
Expecting 'LITERAL', 'BRALITERAL', 'LPAR', 'NUMBER', 'STRING', 'SHARP', 'DOLLAR', 'AT', 'COLON', 'NOT', 'ALL', 'ANY', 'PLUS', 'STAR', 'QUESTION', 'CURRENT_TIMESTAMP', 'JAVASCRIPT', 'NEW', 'CAST', 'CONVERT', 'SUM', 'COUNT', 'MIN', 'MAX', 'AVG', 'FIRST', 'LAST', 'AGGR', 'ARRAY', 'TRUE', 'FALSE', 'NSTRING', 'NULL', 'EXISTS', 'BRAQUESTION', 'CASE', 'MINUS', 'SOME', 'ATLBRA', 'LCUR', got 'LT'
```

#### ☓ Ran 80 tests as sqlite

* 27 failed
* 66% was OK

_Mimic postgresql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as postgresql

* 1 failed
* 80% was OK

_Mimic mssql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as mssql

* 1 failed
* 80% was OK

_Mimic oracle_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as oracle

* 1 failed
* 80% was OK

_Mimic mysql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as mysql

* 1 failed
* 80% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as Unspecified DB

* 1 failed
* 80% was OK

Time: 101ms

---- ---- ---- ---- ---- ---- ----
### 4/622 `test/evidence/slt_lang_createtrigger.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
CREATE TRIGGER t1r1 UPDATE ON t1 BEGIN SELECT 1; END;

Parse error on line 1:
CREATE TRIGGER t1r1 UPDATE ON t1 BE
---------------^
Expecting 'DATABASE', got 'LITERAL'
```

#### ☓ Ran 26 tests as sqlite

* 21 failed
* 19% was OK

_Mimic postgresql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as postgresql

* 1 failed
* 80% was OK

_Mimic mssql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as mssql

* 1 failed
* 80% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 26 tests as oracle

* 21 failed
* 19% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 26 tests as mysql

* 21 failed
* 19% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 26 tests as Unspecified DB

* 21 failed
* 19% was OK

Time: 51ms

---- ---- ---- ---- ---- ---- ----
### 5/622 `test/evidence/slt_lang_createview.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
DELETE FROM view1 WHERE x>0

No exception thrown
```

#### ☓ Ran 23 tests as sqlite

* 7 failed
* 69% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 15 tests as postgresql

* 4 failed
* 73% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 15 tests as mssql

* 2 failed
* 86% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 15 tests as oracle

* 4 failed
* 73% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 15 tests as mysql

* 4 failed
* 73% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 15 tests as Unspecified DB

* 4 failed
* 73% was OK

Time: 67ms

---- ---- ---- ---- ---- ---- ----
### 6/622 `test/evidence/slt_lang_dropindex.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
DROP INDEX t1i1;

No exception thrown
```

#### ☓ Ran 8 tests as sqlite

* 3 failed
* 62% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 8 tests as postgresql

* 3 failed
* 62% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 8 tests as mssql

* 3 failed
* 62% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 8 tests as oracle

* 3 failed
* 62% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 8 tests as mysql

* 3 failed
* 62% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 8 tests as Unspecified DB

* 3 failed
* 62% was OK

Time: 536ms

---- ---- ---- ---- ---- ---- ----
### 7/622 `test/evidence/slt_lang_droptable.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
DROP INDEX t1i1;

No exception thrown
```

#### ☓ Ran 12 tests as sqlite

* 2 failed
* 83% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 12 tests as postgresql

* 2 failed
* 83% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10 tests as mssql

* 2 failed
* 80% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 12 tests as oracle

* 2 failed
* 83% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 12 tests as mysql

* 2 failed
* 83% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 12 tests as Unspecified DB

* 2 failed
* 83% was OK

Time: 56ms

---- ---- ---- ---- ---- ---- ----
### 8/622 `test/evidence/slt_lang_droptrigger.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
CREATE TRIGGER t1r1 UPDATE ON t1 BEGIN SELECT 1; END;

Parse error on line 1:
CREATE TRIGGER t1r1 UPDATE ON t1 BE
---------------^
Expecting 'DATABASE', got 'LITERAL'
```

#### ☓ Ran 12 tests as sqlite

* 4 failed
* 66% was OK

_Mimic postgresql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as postgresql

* 1 failed
* 80% was OK

_Mimic mssql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as mssql

* 1 failed
* 80% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 12 tests as oracle

* 4 failed
* 66% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 12 tests as mysql

* 4 failed
* 66% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 12 tests as Unspecified DB

* 4 failed
* 66% was OK

Time: 34ms

---- ---- ---- ---- ---- ---- ----
### 9/622 `test/evidence/slt_lang_dropview.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

#### ☓ Ran 13 tests as sqlite

* 1 failed
* 92% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 13 tests as postgresql

* 1 failed
* 92% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 13 tests as mssql

* 1 failed
* 92% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 13 tests as oracle

* 1 failed
* 92% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 13 tests as mysql

* 1 failed
* 92% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 13 tests as Unspecified DB

* 1 failed
* 92% was OK

Time: 58ms

---- ---- ---- ---- ---- ---- ----
### 10/622 `test/evidence/slt_lang_reindex.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
REINDEX t1i1

Parse error on line 1:
REINDEX t1i1
--------^
Expecting 'EOF', 'COMMA', 'LPAR', 'RPAR', 'END', 'ELSE', 'COLONDASH', 'SEMICOLON', 'GO', got 'LITERAL'
```

#### ☓ Ran 7 tests as sqlite

* 2 failed
* 71% was OK

_Mimic postgresql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as postgresql

* 1 failed
* 80% was OK

_Mimic mssql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as mssql

* 1 failed
* 80% was OK

_Mimic oracle_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as oracle

* 1 failed
* 80% was OK

_Mimic mysql_
`setThreshold not implemented`

`Halted`

#### ☓ Ran 5 tests as mysql

* 1 failed
* 80% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 7 tests as Unspecified DB

* 2 failed
* 71% was OK

Time: 28ms

---- ---- ---- ---- ---- ---- ----
### 11/622 `test/evidence/slt_lang_replace.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT OR REPLACE INTO t1 VALUES(2, 'insert or replace')

Parse error on line 1:
INSERT OR REPLACE INTO t1 V
-------^
Expecting 'LITERAL', 'BRALITERAL', 'INTO', got 'OR'
```

```sql
REPLACE INTO t1 VALUES(2, 'replace')

Parse error on line 1:
REPLACE INTO t1 VALUES(2, 'r
--------^
Expecting 'EOF', 'COMMA', 'LPAR', 'RPAR', 'END', 'ELSE', 'COLONDASH', 'SEMICOLON', 'GO', got 'INTO'
```

#### ☓ Ran 14 tests as sqlite

* 4 failed
* 71% was OK

_Mimic postgresql_

`Halted`

_Mimic mssql_

`Halted`

_Mimic oracle_

`Halted`

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10 tests as mysql

* 2 failed
* 80% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 14 tests as Unspecified DB

* 4 failed
* 71% was OK

Time: 32ms

---- ---- ---- ---- ---- ---- ----
### 12/622 `test/evidence/slt_lang_update.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
UPDATE t1 SET z='foo'

No exception thrown
```

#### ☓ Ran 27 tests as sqlite

* 3 failed
* 88% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 27 tests as postgresql

* 3 failed
* 88% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 27 tests as mssql

* 3 failed
* 88% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 27 tests as oracle

* 3 failed
* 88% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 27 tests as mysql

* 3 failed
* 88% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 27 tests as Unspecified DB

* 3 failed
* 88% was OK

Time: 133ms

---- ---- ---- ---- ---- ---- ----
### 13/622 `test/index/between/1/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col4 IN (5.85,5.95,6.30,0.0,1.27) AND (col4 IN (9.41,4.56,2.55,0.83,3.95,6.92) AND (col1 = 6.24)) OR col0 IN (SELECT col3 FROM tab0 WHERE (((((col0 IN (8,1) AND col0 IS NULL AND col1 < 9.21) AND col4 > 8.64 AND (col3 >= 9) OR col0 < 5)))))) AND (col1 < 7.95 OR col0 < 0) AND col3 >= 9 AND col0 < 2 OR col4 BETWEEN 1.13 AND 0.71 AND (col3 > 9) AND (col0 < 3)

context is not defined
```

#### ☓ Ran 10022 tests as sqlite

* 88 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10022 tests as postgresql

* 88 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10022 tests as mssql

* 88 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10022 tests as oracle

* 88 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10022 tests as mysql

* 88 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10022 tests as Unspecified DB

* 88 failed
* 99% was OK

Time: 876819ms

---- ---- ---- ---- ---- ---- ----
### 14/622 `test/index/between/10/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col4 IN (SELECT col1 FROM tab0 WHERE (col1 > 13.14) AND (col3 < 54 AND col0 = 24) OR (col1 < 65.83 OR ((col1 BETWEEN 55.69 AND 90.94)) AND (col3 = 81) AND (col3 > 78)))

context is not defined
```

#### ☓ Ran 10033 tests as sqlite

* 106 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10027 tests as postgresql

* 106 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mssql

* 106 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as oracle

* 106 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mysql

* 106 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as Unspecified DB

* 106 failed
* 98% was OK

Time: 889821ms

---- ---- ---- ---- ---- ---- ----
### 15/622 `test/index/between/10/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 = 46 OR col0 <= 11 AND (col3 < 66) AND col4 < 3.81 OR (col3 < 45) OR col3 = 24 OR col3 < 65 OR (((col1 IN (SELECT col4 FROM tab0 WHERE col3 = 93) OR col0 > 29) AND ((col3 > 65)) OR (col0 > 0) OR (col1 >= 6.23) AND (col0 < 32 AND col3 >= 67) AND (((col0 > 40)) OR col1 > 46.72) OR col1 < 73.29 AND (col0 IS NULL) AND col3 > 71 AND (col4 IS NULL))) AND col0 = 58 AND ((col1 = 62.35)) OR (col1 < 23.37 AND col4 < 16.53 OR col1 IS NULL AND col3 < 34) OR ((col0 IS NULL) AND (col0 >= 54) OR (col3 <= 68 OR ((col4 > 81.10))) OR (((((col3 < 89))) OR col3 <= 24 OR col3 >= 35 AND (((col3 >= 64 OR col3 IS NULL)) AND (col1 >= 77.50)) AND ((col1 IS NULL OR col3 > 52) AND col1 <= 15.10)) OR (((col3 < 22)) OR ((col1 IN (51.53,28.36,45.1,14.14,61.41))) AND (col0 IN (79,52)) AND (col1 >= 17.36) OR (col3 <= 85 AND col3 >= 99 AND (col4 BETWEEN 98.55 AND 60.32 AND (col3 < 9)) AND col0 <= 84 AND col3 <= 44 AND (col4 BETWEEN 98.70 AND 58.66) OR ((col3 > 98) AND col0 < 7) OR col4 IS NULL OR col4 IS NULL AND (col3 > 81) OR col0 < 56))) OR (((((col0 > 38))) OR (col3 < 74) OR ((col1 >= 42.63 AND (col0 > 96 OR col4 < 49.67 OR col3 = 77 OR (col1 IS NULL) AND ((((((col3 > 91)) OR col3 < 66 OR (col3 <= 1) OR col3 >= 17)))) OR (col1 = 83.87) OR (((col1 >= 43.32) AND col1 BETWEEN 18.63 AND 97.66 AND col0 > 78) OR col4 > 30.68 AND col0 >= 10)) OR (col4 < 84.61)))))) OR (((col0 > 37)))

context is not defined
```

#### ☓ Ran 10029 tests as sqlite

* 124 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10019 tests as postgresql

* 124 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10029 tests as mssql

* 124 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10029 tests as oracle

* 124 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10029 tests as mysql

* 124 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10029 tests as Unspecified DB

* 124 failed
* 98% was OK

Time: 800894ms

---- ---- ---- ---- ---- ---- ----
### 16/622 `test/index/between/10/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 = 58 AND (col3 BETWEEN 3 AND 52 AND col0 IN (SELECT col3 FROM tab0 WHERE ((col0 < 22 OR col3 >= 66 OR col3 > 41)))) AND (((col0 IN (91,11,67,84,35,45) AND col3 < 27)) AND ((col3 IN (75,51,70)) OR col0 > 19)) AND (((col0 > 68))) AND col0 IS NULL AND (col1 < 77.50 OR (col1 < 78.65) AND col4 < 54.80) OR col4 > 40.35

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 132 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 132 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 132 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 132 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 132 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 132 failed
* 98% was OK

Time: 854094ms

---- ---- ---- ---- ---- ---- ----
### 17/622 `test/index/between/10/slt_good_3.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col0 <= 57 OR col1 IN (SELECT col4 FROM tab0 WHERE col3 = 43 AND col1 BETWEEN 62.29 AND 69.68 AND ((col0 >= 69 AND col0 IS NULL)) AND (col1 > 67.93 AND col3 > 99 OR col3 > 30 AND (col3 < 80) AND (col0 >= 88))) AND col3 < 78) OR col3 < 43

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 138 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 138 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 138 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 138 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 138 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
```sql
SELECT pk FROM tab0 WHERE (((col0 < 64 AND (col3 IS NULL) AND col0 > 22 AND (col3 > 8)) OR col1 IS NULL OR ((( col0 >= 24 AND col0 <= 74) AND col4 > 25.85 OR (((col3 > 40) OR col0 = 23 OR col0 < 88)) OR (col3 <= 2) OR col4 < 18.60 AND (((col0 IS NULL) OR ((col0 < 22)))) AND col0 IN (28,27,20) OR (col0 > 95))) AND col3 IN (SELECT col0 FROM tab0 WHERE col3 > 1))) OR col3 < 77

context is not defined
```

#### ☓ Ran 10032 tests as Unspecified DB

* 138 failed
* 98% was OK

Time: 904958ms

---- ---- ---- ---- ---- ---- ----
### 18/622 `test/index/between/10/slt_good_4.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 IN (SELECT col0 FROM tab0 WHERE (((col0 BETWEEN 33 AND 1))))

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 114 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10020 tests as postgresql

* 114 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 114 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 114 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 114 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 114 failed
* 98% was OK

Time: 872191ms

---- ---- ---- ---- ---- ---- ----
### 19/622 `test/index/between/10/slt_good_5.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col4 < 53.2 OR (col3 IN (SELECT col0 FROM tab0 WHERE col3 >= 21)) OR col3 >= 24)) OR (col0 > 91) AND (col1 BETWEEN 12.41 AND 14.37) AND (col3 > 76) AND col1 <= 32.8 OR col1 < 61.7

context is not defined
```

#### ☓ Ran 10031 tests as sqlite

* 132 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10023 tests as postgresql

* 132 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as mssql

* 132 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as oracle

* 132 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as mysql

* 132 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as Unspecified DB

* 132 failed
* 98% was OK

Time: 786006ms

---- ---- ---- ---- ---- ---- ----
### 20/622 `test/index/between/100/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 <= 50 AND col3 IN (SELECT col0 FROM tab0 WHERE (col0 = 307) AND col0 IN (SELECT col3 FROM tab0 WHERE (((col3 > 437)) AND col4 >= 364.33)) AND col1 <= 749.88 AND col4 > 248.44 OR (col0 >= 492) AND (col0 >= 673)) OR (col3 <= 465 OR (col1 BETWEEN 428.17 AND 578.38))

context is not defined
```

#### ☓ Ran 10123 tests as sqlite

* 148 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as postgresql

* 148 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mssql

* 148 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as oracle

* 148 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mysql

* 148 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as Unspecified DB

* 148 failed
* 98% was OK

Time: 908045ms

---- ---- ---- ---- ---- ---- ----
### 21/622 `test/index/between/100/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((((((col1 >= 600.68 AND ((col3 = 408) OR col3 = 43) AND (col3 <= 413) OR (col4 < 29.3 AND (col3 > 933)) OR col3 >= 992 AND col3 < 471 OR col0 IS NULL AND col3 <= 772 AND ((col3 >= 204)) AND col3 > 270 AND (((col0 < 968)) AND (col3 < 52)) OR col3 < 221 OR ((((col0 > 596)))) OR ((col0 > 37) AND ((col0 <= 263)) OR ((((((col0 < 444))))) AND col1 < 304.92 AND col3 >= 234 OR (col4 >= 58.70 OR col0 <= 757) AND col0 <= 367 AND col1 > 548.27 AND col0 IS NULL AND (col3 < 913) OR (col3 < 355 AND (col4 >= 301.69) AND (col0 > 581)) OR ((col3 IS NULL OR col3 IN (SELECT col0 FROM tab0 WHERE (col0 > 224))) OR col1 IS NULL) AND col3 >= 478 OR col4 > 121.5 OR col3 = 86)) AND col1 BETWEEN 28.47 AND 73.68))) OR col4 >= 985.69 OR (col3 > 526) AND (col0 >= 845 AND (col4 IS NULL) AND col3 > 717) AND (((col0 <= 270))) OR col0 BETWEEN 301 AND 182 OR (col3 >= 341 OR col0 >= 701 OR col0 IS NULL AND col4 >= 161.77) OR (col0 < 947))) AND (col3 > 281))

context is not defined
```

#### ☓ Ran 10125 tests as sqlite

* 144 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as postgresql

* 144 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as mssql

* 144 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as oracle

* 144 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as mysql

* 144 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as Unspecified DB

* 144 failed
* 98% was OK

Time: 863423ms

---- ---- ---- ---- ---- ---- ----
### 22/622 `test/index/between/100/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((((col4 >= 847.54))) OR ((((col3 > 174))) OR (col4 > 315.35)) OR ((col0 IN (SELECT col3 FROM tab0 WHERE col3 = 649 OR ((col1 >= 468.47))) AND (col0 >= 37 OR col1 >= 730.13) OR (col4 > 809.74))) AND col3 <= 812 AND col3 < 321 AND col1 >= 936.41 AND (col0 >= 337) OR ((col1 < 756.70))) AND ((((col0 <= 770 AND (col3 > 246 AND ((col3 <= 792)) AND col3 >= 826) AND col3 = 176 AND col0 <= 20 AND col4 > 610.7 OR (col0 >= 104 AND col1 IS NULL OR (col3 BETWEEN 549 AND 879))))) OR col3 <= 525))

context is not defined
```

#### ☓ Ran 10121 tests as sqlite

* 148 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as postgresql

* 148 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as mssql

* 148 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as oracle

* 148 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as mysql

* 148 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as Unspecified DB

* 148 failed
* 98% was OK

Time: 922831ms

---- ---- ---- ---- ---- ---- ----
### 23/622 `test/index/between/100/slt_good_3.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col4 >= 697.91) OR (col3 > 841) AND col3 > 305 OR col3 >= 627 OR col4 >= 275.24 AND col1 < 671.98 OR col1 BETWEEN 259.71 AND 481.65 AND col1 = 281.54 OR (col0 > 85) AND (col1 <= 527.71) AND ((col4 IN (SELECT col1 FROM tab0 WHERE col3 > 893 AND col0 > 868 AND (col0 > 755) OR col3 BETWEEN 118 AND 598 OR col1 < 871.42 AND (col1 <= 211.39) AND col0 <= 650 AND col0 > 501 AND col3 >= 12 AND col1 < 645.13 OR col0 >= 627 AND (((((col0 > 557 OR col0 < 356))) AND (col0 BETWEEN 930 AND 433))) OR (((col1 <= 617.88 AND col0 = 995))))))

context is not defined
```

#### ☓ Ran 10121 tests as sqlite

* 118 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10114 tests as postgresql

* 118 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as mssql

* 118 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as oracle

* 118 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as mysql

* 118 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as Unspecified DB

* 118 failed
* 98% was OK

Time: 834115ms

---- ---- ---- ---- ---- ---- ----
### 24/622 `test/index/between/100/slt_good_4.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col3 >= 667) OR col3 <= 38) OR (((((col4 >= 881.63 OR col4 BETWEEN 642.71 AND 297.95) OR col3 > 744 AND col0 > 701 AND ((((col0 >= 255)) OR (col3 <= 239 AND (col4 BETWEEN 287.34 AND 265.16) OR col3 >= 805) OR (col0 <= 182 AND (col0 < 522)) AND (((col0 >= 320 OR ((col0 > 0) AND ((((((col0 >= 292) OR col1 > 580.83 AND col0 IS NULL))) OR ((col3 > 621 OR col3 >= 777 AND col4 = 502.93 OR col0 < 354) AND col0 <= 713 AND col0 > 770) AND ((((col4 > 945.33)))) OR col0 <= 689 AND (col1 > 491.80))) OR (((col4 > 982.21))) AND (col1 >= 154.20)) AND col0 IS NULL OR (col3 IS NULL) AND col3 > 637 OR col3 < 381 AND col0 >= 693 AND col3 < 80 AND col0 < 397 AND col0 BETWEEN 293 AND 156 OR col3 IS NULL OR (((col3 >= 432 OR col3 >= 406))) AND col0 <= 170 OR col1 < 162.14 OR col0 < 642 AND (((((col0 <= 756)) AND (col4 = 486.97) OR col3 < 601 OR col3 >= 422 OR (((col0 > 158))) OR (col0 > 144 OR col1 < 814.3)))) AND col3 < 116 OR col0 <= 240 OR col3 = 710 AND ((col1 > 999.74)) OR col0 IS NULL AND (col0 < 101) OR col0 < 151 AND col1 IS NULL AND ((col1 IS NULL)))))))) OR col4 > 313.45)) AND ((col3 > 124)) AND col3 = 123 OR ((col4 >= 772.78 AND col0 <= 620 AND col0 IN (SELECT col3 FROM tab0 WHERE col4 < 633.0) AND ((((((((col3 < 453))))) AND col3 < 401 OR col0 IN (846,383,941,624,400) AND ((col1 < 112.26) AND ((col1 > 20.86)) OR col1 > 722.99 OR (((col0 IN (127,499,705,538))) AND col0 IN (472,698))) OR ((col0 < 21 AND col0 >= 105 OR (col0 < 640 OR (col3 >= 589)))) AND (col3 > 727) AND col0 IN (603,743) OR col0 < 638 OR (col0 <= 309) OR (col3 > 547) OR col0 > 366 OR col4 IS NULL OR ((col3 IS NULL) AND (col0 = 689)) OR col3 > 489) AND (col0 > 798) AND col0 = 458)) OR col0 > 669 OR (col3 < 95 AND col3 > 916 AND ((col0 < 684))))) OR ((((((col0 <= 515 OR col4 <= 349.21)))))) OR col0 < 765 AND col1 >= 775.97) OR col3 <= 29

context is not defined
```

#### ☓ Ran 10125 tests as sqlite

* 160 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as postgresql

* 160 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as mssql

* 160 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as oracle

* 160 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as mysql

* 160 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10125 tests as Unspecified DB

* 160 failed
* 98% was OK

Time: 873885ms

---- ---- ---- ---- ---- ---- ----
### 25/622 `test/index/between/1000/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE col3 BETWEEN 1310 AND 6737)

context is not defined
```

#### ☓ Ran 3792 tests as sqlite

* 45 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 3792 tests as postgresql

* 45 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 3792 tests as mssql

* 45 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 3792 tests as oracle

* 45 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 3792 tests as mysql

* 45 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 3792 tests as Unspecified DB

* 45 failed
* 98% was OK

Time: 239660ms

---- ---- ---- ---- ---- ---- ----
### 26/622 `test/index/commute/10/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((((col4 < 26.48))) AND col4 IN (SELECT col1 FROM tab0 WHERE (col3 < 55 OR ((col0 >= 53 AND (((((col0 > 8) AND (((col3 IN (SELECT col0 FROM tab0 WHERE col0 < 65 AND col1 > 42.32)) OR col1 IS NULL OR col3 > 84 OR (col4 IS NULL)) OR ((col0 <= 9))))) AND col0 IN (1))) OR col3 >= 2 OR ((col1 IS NULL)) AND col0 >= 55 OR col0 > 24 AND col0 > 63 OR col3 = 90))))) OR (col4 = 86.85) AND (col4 > 80.28) OR (((col0 IN (73,26,99))) AND col3 <= 73) OR ((((col4 < 0.98)))) OR col0 < 78 AND col0 >= 10

context is not defined
```

#### ☓ Ran 10034 tests as sqlite

* 44 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as postgresql

* 44 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mssql

* 44 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as oracle

* 44 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mysql

* 44 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as Unspecified DB

* 44 failed
* 99% was OK

Time: 266208ms

---- ---- ---- ---- ---- ---- ----
### 27/622 `test/index/commute/10/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col1 BETWEEN 33.32 AND 54.30 AND (col3 < 29) OR col0 IN (SELECT col3 FROM tab0 WHERE col1 >= 86.23) AND (col4 < 42.46) OR col1 = 74.64

context is not defined
```

#### ☓ Ran 10030 tests as sqlite

* 48 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as postgresql

* 48 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mssql

* 48 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as oracle

* 48 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mysql

* 48 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as Unspecified DB

* 48 failed
* 99% was OK

Time: 281136ms

---- ---- ---- ---- ---- ---- ----
### 28/622 `test/index/commute/10/slt_good_10.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col1 IN (SELECT col4 FROM tab0 WHERE ((col0 > 57) AND (((col3 >= 46) OR col0 = 19)) OR col3 < 42)) OR col4 <= 49.74 OR col3 = 26 AND col4 < 5.90

context is not defined
```

#### ☓ Ran 4261 tests as sqlite

* 20 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 4261 tests as postgresql

* 20 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 4261 tests as mssql

* 20 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 4261 tests as oracle

* 20 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 4261 tests as mysql

* 20 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 4261 tests as Unspecified DB

* 20 failed
* 99% was OK

Time: 132730ms

---- ---- ---- ---- ---- ---- ----
### 29/622 `test/index/commute/10/slt_good_11.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 IN (SELECT col0 FROM tab0 WHERE col0 = 5 AND (((col4 > 48.14)))) AND col4 <= 67.0

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 52 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 52 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 52 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 52 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 52 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 52 failed
* 99% was OK

Time: 314020ms

---- ---- ---- ---- ---- ---- ----
### 30/622 `test/index/commute/10/slt_good_12.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((((((((col0 = 28)) OR ((((col0 < 58 AND (col3 IN (SELECT col0 FROM tab0 WHERE col1 BETWEEN 65.94 AND 48.45) OR col0 IS NULL OR ((col0 <= 62 OR (col0 IN (92,26,18,9,43)))) OR (col0 <= 9)) AND (col0 > 80 AND (col4 <= 52.17 OR ((col3 = 28 OR col3 > 27 AND col1 = 94.96)) AND col4 = 40.43 AND col0 IS NULL))) OR col3 >= 69)) OR col0 >= 78 OR (col3 < 53) AND col3 >= 51 AND col3 = 88 AND col3 = 6 OR col4 < 41.93 AND (col4 <= 82.12 OR ((col4 < 99.97)) AND (col0 > 74) OR (col1 > 64.90) AND col3 < 37)) AND col0 > 90 AND col1 <= 46.86) OR ((col3 = 70)))) AND (col3 > 46)))) OR (col0 > 93 OR ((col3 < 82) OR (col3 > 97) AND (col1 = 60.63 AND col3 = 40 OR col4 <= 43.95 AND col4 < 94.68 OR col3 <= 79 OR col1 IN (29.8,34.77,32.30,54.5) OR col0 >= 35))) OR col0 > 7)

context is not defined
```

#### ☓ Ran 10031 tests as sqlite

* 80 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as postgresql

* 80 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as mssql

* 80 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as oracle

* 80 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as mysql

* 80 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as Unspecified DB

* 80 failed
* 99% was OK

Time: 339933ms

---- ---- ---- ---- ---- ---- ----
### 31/622 `test/index/commute/10/slt_good_13.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE col0 IN (42,31,88,70,42,7) AND col1 <= 23.6 OR (col3 > 8 OR col3 IS NULL))) AND (col0 > 99)

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 90 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 90 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 90 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 90 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 90 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 90 failed
* 99% was OK

Time: 379894ms

---- ---- ---- ---- ---- ---- ----
### 32/622 `test/index/commute/10/slt_good_14.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col1 > 72.87 OR (col3 < 59 AND ((col4 > 20.35))) OR col3 > 51 OR col0 IS NULL OR (col3 IS NULL AND col0 = 40 OR col3 IN (SELECT col0 FROM tab0 WHERE col0 > 32))

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 64 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 64 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 64 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 64 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 64 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 64 failed
* 99% was OK

Time: 349977ms

---- ---- ---- ---- ---- ---- ----
### 33/622 `test/index/commute/10/slt_good_15.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE col3 >= 33)

context is not defined
```

#### ☓ Ran 10030 tests as sqlite

* 74 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as postgresql

* 74 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mssql

* 74 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as oracle

* 74 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mysql

* 74 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as Unspecified DB

* 74 failed
* 99% was OK

Time: 328138ms

---- ---- ---- ---- ---- ---- ----
### 34/622 `test/index/commute/10/slt_good_16.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col4 IN (SELECT col1 FROM tab0 WHERE col3 >= 33 OR col0 > 37 OR col3 <= 94 AND col0 > 90) OR col4 > 69.13) OR col3 > 8

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 60 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 60 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 60 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 60 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 60 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 60 failed
* 99% was OK

Time: 343860ms

---- ---- ---- ---- ---- ---- ----
### 35/622 `test/index/commute/10/slt_good_17.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 IN (SELECT col0 FROM tab0 WHERE (col3 < 91))

context is not defined
```

#### ☓ Ran 10031 tests as sqlite

* 60 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10027 tests as postgresql

* 60 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
```sql
SELECT pk FROM tab0 WHERE ((col0 = 33 OR col1 = 21.89 OR col1 < 14.92 OR (col4 IN (SELECT col1 FROM tab0 WHERE ((col3 < 18 OR col3 >= 77 OR col1 > 4.18 OR col0 >= 7) AND (col1 IS NULL) OR (col0 >= 96) OR col3 < 14) AND (col1 = 73.18 OR col0 < 92 AND (col1 >= 63.78 OR col1 >= 14.86)) AND (col0 >= 10 AND (col3 > 84 OR col3 >= 72 AND col3 >= 64 AND col1 >= 86.50)) AND (col3 > 27)) AND col4 < 13.55 AND col4 < 57.99))) AND col3 > 83 OR col3 >= 94

context is not defined
```

#### ☓ Ran 10031 tests as mssql

* 60 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as oracle

* 60 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as mysql

* 60 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as Unspecified DB

* 60 failed
* 99% was OK

Time: 315912ms

---- ---- ---- ---- ---- ---- ----
### 36/622 `test/index/commute/10/slt_good_18.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 IN (SELECT col0 FROM tab0 WHERE (col3 >= 98 OR col0 < 78 AND (col3 < 49) AND (col1 <= 96.7) AND (col3 > 90 AND col4 <= 78.34 AND col1 = 78.22 OR (col0 >= 47 AND col4 IS NULL AND (col3 = 15) AND col0 = 47) AND ((col3 > 2) AND (((col4 > 95.21))) AND ((col1 > 64.93)) OR col4 > 55.63 OR col3 >= 48)) AND col4 = 69.5 AND (col0 <= 22)))

context is not defined
```

#### ☓ Ran 10034 tests as sqlite

* 54 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as postgresql

* 54 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mssql

* 54 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as oracle

* 54 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mysql

* 54 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as Unspecified DB

* 54 failed
* 99% was OK

Time: 305894ms

---- ---- ---- ---- ---- ---- ----
### 37/622 `test/index/commute/10/slt_good_19.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE col3 < 74)

context is not defined
```

#### ☓ Ran 10031 tests as sqlite

* 40 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as postgresql

* 40 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as mssql

* 40 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as oracle

* 40 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as mysql

* 40 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as Unspecified DB

* 40 failed
* 99% was OK

Time: 360876ms

---- ---- ---- ---- ---- ---- ----
### 38/622 `test/index/commute/10/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 > 19 AND ((col4 >= 85.9) OR col4 > 25.21) OR col3 > 31 OR col3 > 94) AND (((col3 IN (SELECT col0 FROM tab0 WHERE col1 > 96.78 OR ((col0 BETWEEN 21 AND 0 AND ((col3 >= 86 OR (((col4 <= 66.71))) OR (((col4 = 16.26) OR col4 IS NULL)) AND ((col1 >= 74.85)) AND (col4 IS NULL) AND ((((col0 > 27))) AND col3 > 49 AND (col4 <= 29.6 AND col3 < 4) AND col0 BETWEEN 53 AND 43) AND (((col0 < 14 OR col4 < 49.75))) AND (col4 IS NULL) AND col3 < 18 OR col0 BETWEEN 89 AND 11 OR col1 = 97.97) OR col0 = 43 AND ((((((col3 IS NULL)) AND (col1 = 87.0) OR (col0 < 61) AND col0 > 7)) AND col1 > 64.91 OR col1 < 55.32))))))) AND col1 > 45.47) AND col0 < 64)

context is not defined
```

#### ☓ Ran 10037 tests as sqlite

* 56 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as postgresql

* 56 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as mssql

* 56 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as oracle

* 56 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as mysql

* 56 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as Unspecified DB

* 56 failed
* 99% was OK

Time: 274986ms

---- ---- ---- ---- ---- ---- ----
### 39/622 `test/index/commute/10/slt_good_20.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((((((((col4 IN (33.89,9.44,68.6,75.65,35.32)))) AND col3 <= 40 AND col0 > 34 OR col3 >= 30 AND (col3 < 64 OR col4 > 52.64 OR (((col0 BETWEEN 11 AND 54)) AND col3 >= 37) AND col3 IN (78,86,27,77,55,40) AND col4 <= 39.26 AND (col1 >= 47.38 AND col4 >= 84.84 AND col3 > 16 AND col3 > 13) OR col0 > 60 OR col1 >= 50.31) OR col4 >= 70.37 AND col3 <= 24) AND (col0 IN (SELECT col3 FROM tab0 WHERE (((col3 < 66)))) OR (col0 = 44 AND col3 > 74))))))

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 48 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10026 tests as postgresql

* 48 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 48 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 48 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 48 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 48 failed
* 99% was OK

Time: 328046ms

---- ---- ---- ---- ---- ---- ----
### 40/622 `test/index/commute/10/slt_good_21.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 < 99 AND col3 >= 80 AND col4 IN (SELECT col1 FROM tab0 WHERE col0 < 90 AND col0 > 7) AND col0 <= 95 OR (col0 > 42 AND (col3 <= 73)) AND col3 < 15

context is not defined
```

#### ☓ Ran 10030 tests as sqlite

* 60 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as postgresql

* 60 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mssql

* 60 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as oracle

* 60 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mysql

* 60 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as Unspecified DB

* 60 failed
* 99% was OK

Time: 332952ms

---- ---- ---- ---- ---- ---- ----
### 41/622 `test/index/commute/10/slt_good_22.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col0 < 65 AND col1 IN (SELECT col4 FROM tab0 WHERE col1 = 99.41))

context is not defined
```

#### ☓ Ran 10033 tests as sqlite

* 56 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as postgresql

* 56 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mssql

* 56 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as oracle

* 56 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mysql

* 56 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as Unspecified DB

* 56 failed
* 99% was OK

Time: 305929ms

---- ---- ---- ---- ---- ---- ----
### 42/622 `test/index/commute/10/slt_good_23.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 <= 51 OR col0 IN (SELECT col3 FROM tab0 WHERE (col3 > 94))

context is not defined
```

#### ☓ Ran 10033 tests as sqlite

* 48 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as postgresql

* 48 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mssql

* 48 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as oracle

* 48 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mysql

* 48 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as Unspecified DB

* 48 failed
* 99% was OK

Time: 323395ms

---- ---- ---- ---- ---- ---- ----
### 43/622 `test/index/commute/10/slt_good_24.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((((col1 <= 44.21 OR ((col0 < 36) AND (col0 >= 83 AND col0 < 77) OR col1 = 18.32 OR (col3 = 79) OR col4 <= 54.76 OR col1 IN (SELECT col4 FROM tab0 WHERE col0 > 75))))) AND (col1 < 54.41)) AND (col0 = 68 OR col1 < 76.67))

context is not defined
```

#### ☓ Ran 10033 tests as sqlite

* 42 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as postgresql

* 42 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mssql

* 42 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as oracle

* 42 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mysql

* 42 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as Unspecified DB

* 42 failed
* 99% was OK

Time: 337432ms

---- ---- ---- ---- ---- ---- ----
### 44/622 `test/index/commute/10/slt_good_25.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col4 = 12.44 OR (col3 < 7) OR ((((col4 <= 13.23)) OR col3 <= 91)) AND col3 < 22 OR col4 IN (SELECT col1 FROM tab0 WHERE col1 > 79.85) OR col0 IS NULL AND (col0 > 57)

context is not defined
```

#### ☓ Ran 10030 tests as sqlite

* 40 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as postgresql

* 40 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mssql

* 40 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as oracle

* 40 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mysql

* 40 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as Unspecified DB

* 40 failed
* 99% was OK

Time: 323713ms

---- ---- ---- ---- ---- ---- ----
### 45/622 `test/index/commute/10/slt_good_26.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 < 54 OR col3 = 86 AND col0 <= 1 OR ((col4 > 24.53 AND (col0 >= 73 AND (((col1 IS NULL OR col0 < 18 OR (col4 >= 76.85)) AND (col3 <= 98 AND ((col1 BETWEEN 56.83 AND 77.5 AND col3 = 83)) OR col0 IN (SELECT col3 FROM tab0 WHERE (col0 IS NULL)) AND col1 IS NULL) AND (col0 = 31) AND (((((((col1 >= 61.5))))) OR col0 < 81 AND col3 < 67 AND col0 < 94)) AND col0 >= 60)) OR ((col0 <= 60))))) AND (col1 > 35.90)

context is not defined
```

#### ☓ Ran 10031 tests as sqlite

* 48 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as postgresql

* 48 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as mssql

* 48 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as oracle

* 48 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as mysql

* 48 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10031 tests as Unspecified DB

* 48 failed
* 99% was OK

Time: 309097ms

---- ---- ---- ---- ---- ---- ----
### 46/622 `test/index/commute/10/slt_good_27.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE col3 >= 55)

context is not defined
```

#### ☓ Ran 10033 tests as sqlite

* 54 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as postgresql

* 54 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mssql

* 54 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as oracle

* 54 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mysql

* 54 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as Unspecified DB

* 54 failed
* 99% was OK

Time: 375047ms

---- ---- ---- ---- ---- ---- ----
### 47/622 `test/index/commute/10/slt_good_28.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 IN (SELECT col0 FROM tab0 WHERE (col0 <= 20)))

context is not defined
```

#### ☓ Ran 10033 tests as sqlite

* 52 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as postgresql

* 52 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mssql

* 52 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as oracle

* 52 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mysql

* 52 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as Unspecified DB

* 52 failed
* 99% was OK

Time: 331920ms

---- ---- ---- ---- ---- ---- ----
### 48/622 `test/index/commute/10/slt_good_29.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE col0 > 85)

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 64 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10028 tests as postgresql

* 64 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 64 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 64 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 64 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 64 failed
* 99% was OK

Time: 355071ms

---- ---- ---- ---- ---- ---- ----
### 49/622 `test/index/commute/10/slt_good_3.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col0 >= 8) OR (col0 IN (SELECT col3 FROM tab0 WHERE (((col4 < 80.50) OR (col0 >= 42 AND col1 < 22.93 OR (col0 > 31) AND col0 IS NULL) OR (col4 <= 77.12 AND col1 BETWEEN 27.91 AND 9.60) AND col3 < 16 AND ((col1 < 84.70)) AND (col4 > 58.11) AND ((col3 > 62 AND col0 < 16))))) AND (col3 > 93) OR col0 IS NULL) OR col3 <= 56 OR col0 BETWEEN 24 AND 36 OR col4 IN (18.24,84.20)

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 42 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 42 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 42 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 42 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 42 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 42 failed
* 99% was OK

Time: 288381ms

---- ---- ---- ---- ---- ---- ----
### 50/622 `test/index/commute/10/slt_good_30.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col0 IN (SELECT col3 FROM tab0 WHERE ((col3 = 95)))) AND ((col3 > 47)) OR col3 > 90 AND col3 < 1 AND col0 <= 83 AND (col3 = 67 OR (col4 IS NULL) OR (col3 > 20) AND col0 = 53 OR (col3 < 86))

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 38 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 38 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 38 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 38 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 38 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 38 failed
* 99% was OK

Time: 328827ms

---- ---- ---- ---- ---- ---- ----
### 51/622 `test/index/commute/10/slt_good_31.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col4 >= 35.61 AND (col1 > 82.3 OR (col3 < 22 AND ((col3 > 35)) AND (col0 < 25) AND (col1 <= 58.0) AND col3 < 70 OR col4 > 20.3)) AND col0 IN (SELECT col3 FROM tab0 WHERE col3 > 57)

context is not defined
```

#### ☓ Ran 10033 tests as sqlite

* 44 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as postgresql

* 44 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mssql

* 44 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as oracle

* 44 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as mysql

* 44 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10033 tests as Unspecified DB

* 44 failed
* 99% was OK

Time: 330082ms

---- ---- ---- ---- ---- ---- ----
### 52/622 `test/index/commute/10/slt_good_32.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col1 IN (SELECT col4 FROM tab0 WHERE col3 < 76 OR (col0 < 25)))

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 68 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10024 tests as postgresql

* 68 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 68 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 68 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 68 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 68 failed
* 99% was OK

Time: 366648ms

---- ---- ---- ---- ---- ---- ----
### 53/622 `test/index/commute/10/slt_good_33.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col4 IN (SELECT col1 FROM tab0 WHERE col0 > 40))

context is not defined
```

#### ☓ Ran 10034 tests as sqlite

* 50 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10026 tests as postgresql

* 50 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mssql

* 50 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as oracle

* 50 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mysql

* 50 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
```sql
SELECT pk FROM tab0 WHERE col0 < 46 AND col4 IS NULL AND col0 > 72 OR (col0 IN (SELECT col3 FROM tab0 WHERE col3 > 31)) AND col3 = 85 AND (((col3 IN (86,73,54,43)) AND (col3 > 4) AND col4 IS NULL AND col4 > 93.25 AND (col0 < 35) AND (((col0 >= 83) OR (col0 < 20))) AND col3 >= 44) OR col0 < 48 AND col3 <= 85 AND col0 >= 13 OR col0 = 10 OR col0 IS NULL AND col1 < 53.59 OR (col3 > 24) OR col3 = 52 OR (col3 > 53) OR col0 >= 2) AND col1 < 19.57 OR col1 >= 13.46 OR (col1 BETWEEN 1.35 AND 76.96) AND col3 >= 28 OR col3 >= 56 OR col3 <= 19 AND col0 >= 93 AND (col4 <= 55.23)

context is not defined
```

#### ☓ Ran 10034 tests as Unspecified DB

* 50 failed
* 99% was OK

Time: 346973ms

---- ---- ---- ---- ---- ---- ----
### 54/622 `test/index/commute/10/slt_good_34.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col4 IN (SELECT col1 FROM tab0 WHERE col0 > 60)

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 66 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 66 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 66 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 66 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 66 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 66 failed
* 99% was OK

Time: 317275ms

---- ---- ---- ---- ---- ---- ----
### 55/622 `test/index/commute/10/slt_good_4.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 > 71) OR (((col1 IN (SELECT col4 FROM tab0 WHERE (col0 >= 47 OR col0 > 88 AND col3 <= 3 OR ((((col0 >= 82))) AND (col0 = 42 AND (col0 = 92 AND col0 < 54 OR col0 > 96)) AND col3 > 8 OR col4 > 35.19))) AND ((col0 > 33 AND (col0 <= 47 OR col0 < 70 AND (col3 > 74) AND col0 > 65 AND col1 > 59.56 OR (col4 < 70.94) OR (col4 >= 3.14) OR col3 IS NULL AND col1 < 22.22 AND ((((col0 IS NULL) AND col4 >= 97.67 AND col3 IN (SELECT col0 FROM tab0 WHERE col1 IS NULL AND (col3 = 88) AND (((col0 >= 43 AND (col3 > 39)))) OR col0 >= 51 AND (col1 < 24.45 OR col3 < 42) OR (col0 > 88) OR col0 = 26 AND col0 IN (53,24,92,90,99,87) OR col4 >= 67.89 AND (col4 > 43.68) AND col1 > 78.51 AND (col4 > 62.83) AND (col4 < 28.72) OR col3 >= 52 AND col1 BETWEEN 26.84 AND 67.10 AND col3 < 5 AND (col3 < 43))) AND ((col3 >= 24) AND (((col3 > 1))) OR col1 < 85.87 AND (col3 > 3) OR col0 = 7 AND col4 > 43.16 OR col0 < 22) AND col1 IS NULL AND (col3 < 23 AND (col0 > 28) AND ((col3 > 10))) OR col0 < 21 AND col3 > 39 AND col3 <= 71 AND col3 > 67 OR col1 > 90.35 AND ((col1 = 29.64 AND (col0 <= 90) OR col3 <= 99)) OR (col3 BETWEEN 88 AND 19 OR (col4 < 13.35)))) AND col0 < 72 OR col1 > 38.7 AND col3 < 19) AND (col3 > 68)) AND col3 < 4 OR (col4 IN (14.55,73.32,21.90,77.41)) AND col0 IS NULL AND col3 < 3 AND col0 = 38 AND col4 < 32.5 AND col4 > 79.47 AND col1 < 7.95) OR (col4 = 64.28) OR col0 > 71) AND (col3 >= 36)))

context is not defined
```

#### ☓ Ran 10030 tests as sqlite

* 60 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as postgresql

* 60 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mssql

* 60 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as oracle

* 60 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as mysql

* 60 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10030 tests as Unspecified DB

* 60 failed
* 99% was OK

Time: 299611ms

---- ---- ---- ---- ---- ---- ----
### 56/622 `test/index/commute/10/slt_good_5.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col1 IN (SELECT col4 FROM tab0 WHERE (col1 >= 3.89 OR (col3 >= 23 AND col1 > 10.55 OR col0 > 8) OR col3 > 54)) OR (col4 < 32.54 OR col3 < 89 AND col0 <= 44 OR col1 > 48.52 AND (((col0 < 84))))))

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 68 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 68 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 68 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 68 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 68 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 68 failed
* 99% was OK

Time: 269138ms

---- ---- ---- ---- ---- ---- ----
### 57/622 `test/index/commute/10/slt_good_6.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col3 = 15 AND col1 < 71.6)) AND (col0 >= 48) AND col1 > 48.67 OR (col3 >= 33) AND col3 IN (SELECT col0 FROM tab0 WHERE col3 IS NULL) AND col1 >= 99.23

context is not defined
```

#### ☓ Ran 10036 tests as sqlite

* 56 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
```sql
SELECT pk FROM tab0 WHERE 92 > col3 AND col3 IN (SELECT col0 FROM tab0 WHERE (45 = col3 AND 43 <= col0 AND 21.3 = col1 OR col1 IN (7.9,71.35)) OR 31 <= col0 OR col3 BETWEEN 93 AND 67) AND ((26 > col3) OR 64 > col3 AND 49.24 <= col4 OR ((1 > col3 AND (10 > col3)) AND (89 <= col3) OR col4 IN (10.47,62.3) AND 2 < col0) AND (19.57 > col1) AND (87 >= col3) OR 38 > col0 AND (col4 IS NULL) OR (0 < col3 AND 2 >= col0)) AND 38.41 < col1

context is not defined
```

#### ☓ Ran 10036 tests as postgresql

* 56 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10036 tests as mssql

* 56 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10036 tests as oracle

* 56 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10036 tests as mysql

* 56 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10036 tests as Unspecified DB

* 56 failed
* 99% was OK

Time: 313910ms

---- ---- ---- ---- ---- ---- ----
### 58/622 `test/index/commute/10/slt_good_7.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col1 = 35.92 AND col4 < 7.27)) AND col0 IN (SELECT col3 FROM tab0 WHERE ((col4 < 6.3 AND col0 >= 22))) OR ((col3 < 83 AND (col3 IS NULL AND (col0 > 86)) AND col1 <= 91.73 AND ((col3 IS NULL)) OR col4 IS NULL OR (col1 <= 61.73 OR (col1 IN (SELECT col4 FROM tab0 WHERE col0 > 75)) OR (((col4 IN (45.62,97.82,92.85,39.41) AND ((col0 < 71)) AND col3 > 50)) AND col1 > 30.30 OR col1 > 93.35)) AND ((col4 = 32.71 OR col3 > 62 OR ((col4 < 33.80))))))

context is not defined
```

#### ☓ Ran 10034 tests as sqlite

* 60 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as postgresql

* 60 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mssql

* 60 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as oracle

* 60 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mysql

* 60 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as Unspecified DB

* 60 failed
* 99% was OK

Time: 288089ms

---- ---- ---- ---- ---- ---- ----
### 59/622 `test/index/commute/10/slt_good_8.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((col0 < 53 OR col0 IN (SELECT col3 FROM tab0 WHERE col4 >= 74.91) AND ((col0 > 54 AND ((col0 < 16 AND col4 IS NULL OR col3 < 91 AND col0 >= 12 OR col3 >= 14 OR col3 < 36 AND (((((col3 <= 26 AND (col3 IN (SELECT col0 FROM tab0 WHERE (col1 IS NULL AND col1 IN (74.63,32.73)))) OR (col1 IS NULL))) OR col3 < 99 OR col0 BETWEEN 74 AND 82))) AND (col0 > 36 AND ((col3 >= 15) AND col4 = 7.8 OR ((col3 <= 0) OR col0 < 23)) AND col4 < 62.10) AND (col3 < 87) OR col1 >= 90.59) AND (col1 IS NULL)) AND col3 > 33 OR col1 > 1.99 AND col3 < 1)))))

context is not defined
```

#### ☓ Ran 10032 tests as sqlite

* 60 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as postgresql

* 60 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mssql

* 60 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as oracle

* 60 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as mysql

* 60 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10032 tests as Unspecified DB

* 60 failed
* 99% was OK

Time: 334766ms

---- ---- ---- ---- ---- ---- ----
### 60/622 `test/index/commute/10/slt_good_9.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE col3 < 92)

context is not defined
```

#### ☓ Ran 10034 tests as sqlite

* 58 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as postgresql

* 58 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mssql

* 58 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as oracle

* 58 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as mysql

* 58 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10034 tests as Unspecified DB

* 58 failed
* 99% was OK

Time: 365097ms

---- ---- ---- ---- ---- ---- ----
### 61/622 `test/index/commute/100/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col3 IN (SELECT col0 FROM tab0 WHERE (col0 >= 267 AND col3 IN (563,442,384,658) AND col0 < 910 AND (((col4 >= 308.91)) AND col1 BETWEEN 754.24 AND 574.61 OR (col0 IS NULL) AND (col0 <= 220 OR col1 < 896.76 AND ((col0 >= 887))) OR (col3 IS NULL OR (col0 = 152) AND col3 >= 732) AND (col0 < 992)) OR col3 >= 485 AND col4 > 888.39 OR (col0 >= 552) AND (((col0 >= 124))) OR col4 = 732.74 AND col0 < 194 AND col3 = 87) OR ((((((((col3 = 431)) AND col0 >= 68 AND (col3 < 691) AND (col1 >= 902.12)) OR col1 > 60.56 AND col3 > 35 AND col4 < 456.29 OR (((col1 < 987.85) AND col4 BETWEEN 629.44 AND 39.73) AND col0 = 872 OR (col4 > 296.3) OR (col0 >= 467 OR col1 >= 666.0 AND ((col1 < 91.69)) OR col0 < 413 OR (col4 < 135.39) OR col3 > 608))) AND col3 < 700)) AND col3 BETWEEN 253 AND 189)) OR col0 > 247 OR col4 > 888.76)) AND col1 <= 884.57)

context is not defined
```

#### ☓ Ran 10122 tests as sqlite

* 62 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as postgresql

* 62 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as mssql

* 62 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as oracle

* 62 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as mysql

* 62 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as Unspecified DB

* 62 failed
* 99% was OK

Time: 272826ms

---- ---- ---- ---- ---- ---- ----
### 62/622 `test/index/commute/100/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((((col1 IN (38.36,33.69)) OR col0 >= 698 OR col3 IN (SELECT col0 FROM tab0 WHERE col3 > 466) AND col0 > 556 AND col0 < 420 OR col1 > 919.80 OR (col4 <= 988.99 OR (col3 <= 323))))) AND col3 <= 489)

context is not defined
```

#### ☓ Ran 10120 tests as sqlite

* 32 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10114 tests as postgresql

* 32 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10120 tests as mssql

* 32 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10120 tests as oracle

* 32 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10120 tests as mysql

* 32 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10120 tests as Unspecified DB

* 32 failed
* 99% was OK

Time: 237915ms

---- ---- ---- ---- ---- ---- ----
### 63/622 `test/index/commute/100/slt_good_10.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 IN (514,732,702) OR col0 IN (SELECT col3 FROM tab0 WHERE (col0 < 317)) AND col1 > 847.33 AND (col3 < 407)

context is not defined
```

#### ☓ Ran 10124 tests as sqlite

* 56 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as postgresql

* 56 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as mssql

* 56 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as oracle

* 56 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as mysql

* 56 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as Unspecified DB

* 56 failed
* 99% was OK

Time: 305028ms

---- ---- ---- ---- ---- ---- ----
### 64/622 `test/index/commute/100/slt_good_11.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((((col4 > 20.38 AND (col4 > 871.10) AND (col0 IN (SELECT col3 FROM tab0 WHERE ((((((col3 < 474 OR (col1 > 996.62) AND (col0 >= 335))) OR (col3 > 940 AND (col4 > 281.64))) OR col4 >= 989.75)) AND (((col3 BETWEEN 177 AND 950 AND (col1 >= 348.94) AND (((col0 < 917))) AND (col4 = 82.80) OR col3 > 478))) AND (((col1 < 697.17))) AND col1 >= 231.66))) OR col0 IN (803,239,159) OR col0 >= 991 OR col0 >= 493 AND ((col1 >= 752.91)) AND (col1 > 688.76))) AND ((col0 < 662 OR ((((((col3 > 855 OR ((col1 IN (959.34,689.30,945.62)) OR col1 < 827.79))) OR col1 = 787.88)))))) OR col3 >= 485) OR col3 = 187) AND col0 <= 242 OR ((col3 IS NULL)) OR col0 > 110 OR ((col4 > 17.58) OR col0 >= 670)

context is not defined
```

#### ☓ Ran 10123 tests as sqlite

* 40 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as postgresql

* 40 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mssql

* 40 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as oracle

* 40 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mysql

* 40 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as Unspecified DB

* 40 failed
* 99% was OK

Time: 272237ms

---- ---- ---- ---- ---- ---- ----
### 65/622 `test/index/commute/100/slt_good_12.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE (col3 <= 811) AND col3 < 893 OR col0 > 21) AND col1 < 589.29 OR col4 < 407.85

context is not defined
```

#### ☓ Ran 10123 tests as sqlite

* 50 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10115 tests as postgresql

* 50 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mssql

* 50 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as oracle

* 50 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mysql

* 50 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as Unspecified DB

* 50 failed
* 99% was OK

Time: 263556ms

---- ---- ---- ---- ---- ---- ----
### 66/622 `test/index/commute/100/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((((((col3 < 989 AND col3 < 294 AND (((col0 IS NULL) AND col3 > 290 AND col3 = 201 AND ((col4 < 62.34) OR (col0 > 584) AND col4 > 222.46 AND (col1 > 496.52) AND ((col3 >= 358))))) AND col0 <= 936 AND (col0 BETWEEN 53 AND 619 AND ((col3 = 706 AND col3 = 243)) AND col4 <= 955.89 AND (col0 > 571) AND col3 IS NULL AND (col0 < 450) OR (((col3 > 918) OR ((col0 <= 317)) OR col1 > 111.81 AND col4 > 295.69))) AND col0 IS NULL AND col1 BETWEEN 684.21 AND 48.62 OR col3 < 931))) OR ((col0 > 44 OR col3 >= 273) AND (col3 IN (SELECT col0 FROM tab0 WHERE col3 = 179)))) OR col3 <= 81 OR col3 >= 294 AND col3 < 971 AND (col3 IS NULL) AND col0 >= 318 OR col0 = 858) AND col1 IN (640.31,231.44,520.71)) AND col3 < 249)

context is not defined
```

#### ☓ Ran 10123 tests as sqlite

* 56 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as postgresql

* 56 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mssql

* 56 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as oracle

* 56 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mysql

* 56 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as Unspecified DB

* 56 failed
* 99% was OK

Time: 291329ms

---- ---- ---- ---- ---- ---- ----
### 67/622 `test/index/commute/100/slt_good_3.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col3 > 517 AND (col4 BETWEEN 635.3 AND 67.93) OR col1 > 650.73)) AND ((((((col0 > 163) OR (col0 < 70 AND col3 IN (89,578)) AND (col4 IS NULL) AND col1 < 230.65 AND col0 < 261))) AND col3 <= 818 OR (col0 > 822) OR (((col0 < 878 AND col0 = 152 OR col3 > 638) AND col3 >= 69 OR ((col0 < 469 OR (col0 = 587 AND col4 <= 78.65))) AND col1 IS NULL)) OR col0 > 630 OR col3 > 149) AND (((col0 > 700 AND col4 > 317.8))) AND col3 IN (SELECT col0 FROM tab0 WHERE (col0 < 828)) AND ((col1 >= 360.39))) AND col1 > 996.98 AND (col1 >= 173.89)

context is not defined
```

#### ☓ Ran 10121 tests as sqlite

* 50 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as postgresql

* 50 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as mssql

* 50 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as oracle

* 50 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as mysql

* 50 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as Unspecified DB

* 50 failed
* 99% was OK

Time: 275829ms

---- ---- ---- ---- ---- ---- ----
### 68/622 `test/index/commute/100/slt_good_4.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col4 < 773.76 AND (col0 IN (SELECT col3 FROM tab0 WHERE col4 > 391.1) AND col0 > 48 OR (col3 <= 295)) AND (col0 = 826) AND (col0 <= 78) OR col4 IS NULL AND col4 >= 720.18 AND col0 < 958 OR (col0 > 940))

context is not defined
```

#### ☓ Ran 10124 tests as sqlite

* 74 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as postgresql

* 74 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as mssql

* 74 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as oracle

* 74 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as mysql

* 74 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10124 tests as Unspecified DB

* 74 failed
* 99% was OK

Time: 267020ms

---- ---- ---- ---- ---- ---- ----
### 69/622 `test/index/commute/100/slt_good_5.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 > 701 AND (col0 >= 907) OR col3 >= 688 AND col0 < 630 AND col3 < 618 AND (col3 > 890) OR col3 > 34 OR ((((col3 < 671 AND (col3 IS NULL) OR col3 IS NULL AND (col1 IS NULL AND ((col0 >= 231 AND ((((col3 < 315)) AND col0 > 413)) AND col0 < 767) AND (col0 >= 338) OR ((col4 = 246.55))) AND col4 > 6.57) AND ((col0 < 492 OR col4 > 356.87)))) OR col1 IN (SELECT col4 FROM tab0 WHERE col1 <= 946.34 OR col3 BETWEEN 515 AND 426 OR col3 >= 914) AND col0 >= 916)) OR (col0 >= 781 OR col1 < 95.57)

context is not defined
```

#### ☓ Ran 10121 tests as sqlite

* 46 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10119 tests as postgresql

* 46 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as mssql

* 46 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as oracle

* 46 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as mysql

* 46 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10121 tests as Unspecified DB

* 46 failed
* 99% was OK

Time: 255091ms

---- ---- ---- ---- ---- ---- ----
### 70/622 `test/index/commute/100/slt_good_6.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((col3 <= 768 AND col1 IS NULL OR col1 IN (SELECT col4 FROM tab0 WHERE col0 > 920 AND col0 < 882) AND ((col3 IS NULL AND (((((col3 = 255)) OR (col0 BETWEEN 545 AND 214))) OR (col4 = 880.74) OR col1 <= 576.79 AND col3 <= 924 AND col0 > 230))))))

context is not defined
```

#### ☓ Ran 10122 tests as sqlite

* 56 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as postgresql

* 56 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as mssql

* 56 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as oracle

* 56 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as mysql

* 56 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as Unspecified DB

* 56 failed
* 99% was OK

Time: 259356ms

---- ---- ---- ---- ---- ---- ----
### 71/622 `test/index/commute/100/slt_good_7.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 < 538 OR col0 < 114 AND (col1 > 272.4 AND col3 IS NULL AND (col4 >= 905.86) OR col3 > 496 OR col1 > 676.48) AND col3 <= 0 AND col0 IN (695,732,368,427,239) AND col1 <= 453.76 OR (col0 > 863 OR col0 IN (SELECT col3 FROM tab0 WHERE col0 < 778 OR (col1 > 758.1 AND col3 >= 977)) AND ((col4 > 582.75 OR col0 >= 930 OR ((col3 > 504)) OR (col3 >= 669 AND col4 >= 569.44 OR col0 > 305) OR col4 >= 792.5 OR col3 > 446 OR (((col3 >= 33) AND ((col4 > 324.35)) AND ((col4 = 393.4 AND col0 IN (SELECT col3 FROM tab0 WHERE col1 > 113.82) AND col0 > 963) OR (col4 >= 43.96 AND col3 < 954) OR col1 >= 498.88 AND ((col3 >= 822)) AND ((col4 IS NULL)) AND col3 IN (14) AND (col0 IN (948,877,324,80,634,670))) OR col0 >= 512)) AND col4 = 423.81 AND col1 > 910.86 AND ((col1 IS NULL) OR col0 < 71 AND (col3 = 589) AND ((col3 <= 612)) OR ((((col3 IS NULL)) OR (col0 <= 288) AND col3 >= 754)) AND (col3 > 350)) AND (col1 IN (385.2,5.58,381.82,913.95,377.32,221.67)) OR col3 > 53 OR col3 = 98 OR col0 < 875) OR col4 > 505.1) OR col3 <= 717) AND col4 >= 124.72 AND col0 = 540) OR (col3 < 579) AND (col0 >= 30)

context is not defined
```

#### ☓ Ran 10123 tests as sqlite

* 62 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as postgresql

* 62 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mssql

* 62 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as oracle

* 62 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mysql

* 62 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as Unspecified DB

* 62 failed
* 99% was OK

Time: 266866ms

---- ---- ---- ---- ---- ---- ----
### 72/622 `test/index/commute/100/slt_good_8.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 > 287 OR (((col3 > 258 AND (col0 = 739)))) AND ((col3 = 360)) OR ((col0 = 618 AND (col1 < 96.13) AND col3 >= 656)) OR (col4 < 71.73) OR (col1 IN (SELECT col4 FROM tab0 WHERE (((((col1 >= 146.95)) AND ((((col0 = 671)) OR (((col0 IS NULL))))) OR (col4 <= 554.42) AND (col3 < 453) AND col0 < 118) OR ((((col1 >= 268.5 OR col1 <= 90.2))))) OR (col0 < 666 AND (col0 > 916 OR col0 > 906) AND col1 <= 60.7 AND (col1 < 963.16)) OR (col0 = 548) OR col4 = 69.28 OR ((col4 <= 323.69)) OR col3 BETWEEN 560 AND 1 OR ((col1 >= 116.43) OR (col4 <= 286.37)))))) OR (col3 IN (741,973,42)) OR (col1 < 217.11 AND col3 >= 833) AND col3 IN (372)

context is not defined
```

#### ☓ Ran 10122 tests as sqlite

* 76 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as postgresql

* 76 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as mssql

* 76 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as oracle

* 76 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10122 tests as mysql

* 76 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
```sql
SELECT pk FROM tab0 WHERE col4 IN (SELECT col1 FROM tab0 WHERE ((287.57 < col1 AND 61.17 <= col4 AND (153 < col3) AND 82.66 = col4 AND (((352 = col3))))) AND 163.37 < col1) AND 114.65 > col4

context is not defined
```

#### ☓ Ran 10122 tests as Unspecified DB

* 76 failed
* 99% was OK

Time: 278171ms

---- ---- ---- ---- ---- ---- ----
### 73/622 `test/index/commute/100/slt_good_9.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 < 479 OR col0 = 273 AND (col4 >= 63.32) AND (col0 < 669) OR col0 > 521 OR (col3 IN (SELECT col0 FROM tab0 WHERE (col0 > 216 AND col3 = 160) OR col3 IS NULL AND (col3 < 554) OR col3 > 486 AND col0 IS NULL)) OR (col3 IS NULL)

context is not defined
```

#### ☓ Ran 10123 tests as sqlite

* 44 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as postgresql

* 44 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mssql

* 44 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as oracle

* 44 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as mysql

* 44 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10123 tests as Unspecified DB

* 44 failed
* 99% was OK

Time: 271165ms

---- ---- ---- ---- ---- ---- ----
### 74/622 `test/index/commute/1000/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 IS NULL AND ((col1 = 2057.22) AND col0 <= 5806) AND (col3 <= 8527) AND ((col0 > 7789))) OR col0 < 6697 AND (col1 IN (SELECT col4 FROM tab0 WHERE col4 <= 7981.68 AND col1 >= 4796.8)) AND col1 IS NULL AND (col0 >= 7121) OR col1 BETWEEN 1123.62 AND 1048.5 AND ((col1 > 3200.9 OR col1 < 6900.25 OR col0 < 5759) OR (col3 = 9174)) AND (col0 <= 4747) AND col3 >= 3218

context is not defined
```

#### ☓ Ran 4741 tests as sqlite

* 20 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 4741 tests as postgresql

* 20 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 4741 tests as mssql

* 20 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 4741 tests as oracle

* 20 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 4741 tests as mysql

* 20 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 4741 tests as Unspecified DB

* 20 failed
* 99% was OK

Time: 120895ms

---- ---- ---- ---- ---- ---- ----
### 75/622 `test/index/commute/1000/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 <= 9299 AND (col0 >= 1802 OR col1 IS NULL AND (col0 < 8565) AND col0 IS NULL AND col3 IS NULL OR (col4 > 8184.82 AND col0 = 600 AND (((col3 <= 3570))) OR ((col0 IN (SELECT col3 FROM tab0 WHERE (col4 < 1506.19) AND col1 > 5845.13 AND col1 >= 76.38 AND col3 <= 7941 OR col4 < 2750.20 AND col4 IN (3908.69,7253.47,7352.68) AND col0 >= 2635 AND col0 IS NULL AND (col3 > 6559) AND col1 = 2758.35))) AND col0 > 4083 AND (col3 > 35 AND col3 > 8351) AND col0 >= 9055) OR col0 = 6743 AND (col0 >= 2194) AND col4 >= 5567.61 AND col3 < 6558 AND (col0 > 1605) OR (col0 >= 3261) AND (col4 >= 3287.57 AND (col1 <= 8769.20)) AND (col0 < 5712 OR (col4 < 6340.50 AND col4 >= 2076.46 AND (col1 IS NULL))) OR col0 = 1055)

context is not defined
```

#### ☓ Ran 10583 tests as sqlite

* 46 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10583 tests as postgresql

* 46 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10583 tests as mssql

* 46 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10583 tests as oracle

* 46 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10583 tests as mysql

* 46 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10583 tests as Unspecified DB

* 46 failed
* 99% was OK

Time: 276190ms

---- ---- ---- ---- ---- ---- ----
### 76/622 `test/index/commute/1000/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col1 > 7833.51) OR (col3 < 2560 AND ((((col1 <= 8674.96))) AND ((col0 IN (SELECT col3 FROM tab0 WHERE ((((col3 < 96)))) AND (col1 IS NULL)) OR (col0 IN (SELECT col3 FROM tab0 WHERE col0 > 142 AND col0 > 2114 OR col0 < 8108 AND (((col0 < 5964))) AND col1 = 4623.73 AND (col4 < 9688.78 AND col3 >= 4860)) OR (col0 >= 3) AND col3 <= 2027 OR col4 = 9892.75) OR col0 >= 338 AND col4 <= 545.2 OR (col3 IS NULL)))) AND col0 >= 9193 AND col1 >= 8651.86 OR col0 > 6562 OR (col0 > 729 OR (col3 BETWEEN 7944 AND 526 OR (col0 < 6814) AND (col1 IN (7486.67,5000.91,1361.78,131.8,9710.86)) OR col1 > 6392.37) OR col0 > 4258 OR ((col0 >= 8240 AND (col3 >= 1800 AND col3 > 1397) AND col0 >= 1986 AND col3 < 7059 AND col4 <= 4400.99 AND (col4 <= 1111.8 OR (col4 < 1663.43) OR (col3 >= 9498 AND ((col1 BETWEEN 7091.46 AND 4005.80 AND col0 < 6894 AND col1 > 6922.92 OR col3 > 8437 OR (((col3 <= 5628)) OR (col4 > 861.94))) AND col0 > 5377 AND (((col3 > 4806))) OR col0 > 2747 AND col0 > 1959 AND col1 = 1010.97 AND col4 < 2417.89 OR col1 >= 6517.8))) OR col1 > 1555.35)) AND col4 >= 2422.43) OR (col3 <= 1638))

context is not defined
```

#### ☓ Ran 11021 tests as sqlite

* 42 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 11021 tests as postgresql

* 42 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 11021 tests as mssql

* 42 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 11021 tests as oracle

* 42 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 11021 tests as mysql

* 42 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 11021 tests as Unspecified DB

* 42 failed
* 99% was OK

Time: 310895ms

---- ---- ---- ---- ---- ---- ----
### 77/622 `test/index/commute/1000/slt_good_3.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col0 >= 6684 OR col3 = 4011 AND col3 > 7341 AND col3 <= 9398) OR (col3 IN (SELECT col0 FROM tab0 WHERE col0 > 8140) AND col1 < 468.73 AND col0 > 1660 OR col1 <= 8749.41 AND ((col0 > 6893 AND col0 <= 377)) AND col1 > 3898.69 OR col4 < 6932.28 AND col4 > 6457.71 AND (col3 <= 4160) AND col3 > 2954) OR col0 BETWEEN 27 AND 9175

context is not defined
```

#### ☓ Ran 11025 tests as sqlite

* 68 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 11025 tests as postgresql

* 68 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 11025 tests as mssql

* 68 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 11025 tests as oracle

* 68 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 11025 tests as mysql

* 68 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 11025 tests as Unspecified DB

* 68 failed
* 99% was OK

Time: 283040ms

---- ---- ---- ---- ---- ---- ----
### 78/622 `test/index/delete/1/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10907 tests as sqlite

* 764 failed
* 92% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10907 tests as postgresql

* 764 failed
* 92% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10907 tests as mssql

* 764 failed
* 92% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10907 tests as oracle

* 764 failed
* 92% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10907 tests as mysql

* 764 failed
* 92% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10907 tests as Unspecified DB

* 764 failed
* 92% was OK

Time: 170608ms

---- ---- ---- ---- ---- ---- ----
### 79/622 `test/index/delete/10/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10730 tests as sqlite

* 468 failed
* 95% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10730 tests as postgresql

* 468 failed
* 95% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10730 tests as mssql

* 468 failed
* 95% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10730 tests as oracle

* 468 failed
* 95% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10730 tests as mysql

* 468 failed
* 95% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10730 tests as Unspecified DB

* 468 failed
* 95% was OK

Time: 172005ms

---- ---- ---- ---- ---- ---- ----
### 80/622 `test/index/delete/10/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10774 tests as sqlite

* 480 failed
* 95% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10774 tests as postgresql

* 480 failed
* 95% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10774 tests as mssql

* 480 failed
* 95% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10774 tests as oracle

* 480 failed
* 95% was OK

_Mimic mysql_
`setThreshold not implemented`
```sql
INSERT INTO tab3 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10774 tests as mysql

* 480 failed
* 95% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10774 tests as Unspecified DB

* 480 failed
* 95% was OK

Time: 170918ms

---- ---- ---- ---- ---- ---- ----
### 81/622 `test/index/delete/10/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 9390 tests as sqlite

* 408 failed
* 95% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 9390 tests as postgresql

* 408 failed
* 95% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 9390 tests as mssql

* 408 failed
* 95% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 9390 tests as oracle

* 408 failed
* 95% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 9390 tests as mysql

* 408 failed
* 95% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 9390 tests as Unspecified DB

* 408 failed
* 95% was OK

Time: 175107ms

---- ---- ---- ---- ---- ---- ----
### 82/622 `test/index/delete/10/slt_good_3.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10065 tests as sqlite

* 460 failed
* 95% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10065 tests as postgresql

* 460 failed
* 95% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10065 tests as mssql

* 460 failed
* 95% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10065 tests as oracle

* 460 failed
* 95% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10065 tests as mysql

* 460 failed
* 95% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10065 tests as Unspecified DB

* 460 failed
* 95% was OK

Time: 175749ms

---- ---- ---- ---- ---- ---- ----
### 83/622 `test/index/delete/10/slt_good_4.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10599 tests as sqlite

* 500 failed
* 95% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10599 tests as postgresql

* 500 failed
* 95% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10599 tests as mssql

* 500 failed
* 95% was OK

_Mimic oracle_
`setThreshold not implemented`
```sql
INSERT INTO tab4 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10599 tests as oracle

* 500 failed
* 95% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10599 tests as mysql

* 500 failed
* 95% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10599 tests as Unspecified DB

* 500 failed
* 95% was OK

Time: 170932ms

---- ---- ---- ---- ---- ---- ----
### 84/622 `test/index/delete/10/slt_good_5.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10353 tests as sqlite

* 444 failed
* 95% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10353 tests as postgresql

* 444 failed
* 95% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10353 tests as mssql

* 444 failed
* 95% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10353 tests as oracle

* 444 failed
* 95% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10353 tests as mysql

* 444 failed
* 95% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
```sql
INSERT INTO tab4 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10353 tests as Unspecified DB

* 444 failed
* 95% was OK

Time: 171256ms

---- ---- ---- ---- ---- ---- ----
### 85/622 `test/index/delete/100/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 11145 tests as sqlite

* 204 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 11145 tests as postgresql

* 204 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 11145 tests as mssql

* 204 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 11145 tests as oracle

* 204 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 11145 tests as mysql

* 204 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 11145 tests as Unspecified DB

* 204 failed
* 98% was OK

Time: 173627ms

---- ---- ---- ---- ---- ---- ----
### 86/622 `test/index/delete/100/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10895 tests as sqlite

* 220 failed
* 97% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10895 tests as postgresql

* 220 failed
* 97% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10895 tests as mssql

* 220 failed
* 97% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10895 tests as oracle

* 220 failed
* 97% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10895 tests as mysql

* 220 failed
* 97% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10895 tests as Unspecified DB

* 220 failed
* 97% was OK

Time: 178222ms

---- ---- ---- ---- ---- ---- ----
### 87/622 `test/index/delete/100/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 11033 tests as sqlite

* 208 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 11033 tests as postgresql

* 208 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 11033 tests as mssql

* 208 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 11033 tests as oracle

* 208 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 11033 tests as mysql

* 208 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 11033 tests as Unspecified DB

* 208 failed
* 98% was OK

Time: 175919ms

---- ---- ---- ---- ---- ---- ----
### 88/622 `test/index/delete/100/slt_good_3.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 10942 tests as sqlite

* 216 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10942 tests as postgresql

* 216 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10942 tests as mssql

* 216 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10942 tests as oracle

* 216 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10942 tests as mysql

* 216 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10942 tests as Unspecified DB

* 216 failed
* 98% was OK

Time: 178810ms

---- ---- ---- ---- ---- ---- ----
### 89/622 `test/index/delete/1000/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 11924 tests as sqlite

* 44 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 11924 tests as postgresql

* 44 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 11924 tests as mssql

* 44 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 11924 tests as oracle

* 44 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 11924 tests as mysql

* 44 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 11924 tests as Unspecified DB

* 44 failed
* 99% was OK

Time: 176900ms

---- ---- ---- ---- ---- ---- ----
### 90/622 `test/index/delete/1000/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 11838 tests as sqlite

* 44 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 11838 tests as postgresql

* 44 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 11838 tests as mssql

* 44 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 11838 tests as oracle

* 44 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 11838 tests as mysql

* 44 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 11838 tests as Unspecified DB

* 44 failed
* 99% was OK

Time: 173345ms

---- ---- ---- ---- ---- ---- ----
### 91/622 `test/index/delete/10000/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

#### ☓ Ran 20347 tests as sqlite

* 8 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 20347 tests as postgresql

* 8 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 20347 tests as mssql

* 8 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 20347 tests as oracle

* 8 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 20347 tests as mysql

* 8 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 20347 tests as Unspecified DB

* 8 failed
* 99% was OK

Time: 296218ms

---- ---- ---- ---- ---- ---- ----
### 92/622 `test/index/in/10/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col0 > 27 OR col1 <= 41.57 AND col0 <= 46 OR (col3 IS NULL) OR col3 > 87) AND ((col1 IN (SELECT col4 FROM tab0 WHERE (col0 < 85 OR ((col4 <= 45.40)) OR (((col4 >= 8.27 AND col3 IN (25,17) OR col0 >= 0 OR col0 >= 74 OR col3 IN (47,25) AND col3 > 18 OR col4 >= 61.28 OR (col1 IN (97.94,69.95,11.4)) OR col3 = 64) AND col3 > 49 AND col3 <= 20 OR (((((col0 > 93) AND col3 IN (66,33,66,90,14,1)))))) AND ((col1 IS NULL)) AND col3 < 93) OR col0 = 81 AND (col3 >= 84) OR col0 < 61) OR col1 = 65.10 OR (col0 <= 50 OR col3 < 28)) AND (col3 BETWEEN 11 AND 39) AND ((col3 BETWEEN 26 AND 3) AND (((col4 IN (SELECT col1 FROM tab0 WHERE (((col0 < 80 OR col1 IS NULL) AND col4 > 82.55 OR (col0 > 58)))) AND (col0 IN (46,4))) OR (col3 > 51) OR ((col0 > 88) OR col4 >= 99.61) OR ((col3 < 0)) AND col0 = 44 AND ((col0 = 7)) OR ((col4 > 64.58 OR (col3 >= 72 AND (((col3 <= 41 OR (col3 = 66 AND (col0 > 77 AND col3 > 79 AND (col3 >= 27))) OR ((col3 > 99))) OR (col0 IN (86,87,4,30) AND col3 > 63) AND col3 <= 60 AND col4 <= 54.47 OR (col3 IS NULL) AND (col3 > 12) OR (((col0 > 86 AND col1 IS NULL)) AND ((col0 >= 50))) OR col3 >= 66))) OR (col3 < 7) AND (col0 <= 23))) AND col0 >= 17 AND col3 > 2 AND col3 IS NULL OR col0 > 43))) AND col3 BETWEEN 29 AND 63))

context is not defined
```

#### ☓ Ran 10035 tests as sqlite

* 142 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10035 tests as postgresql

* 142 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10035 tests as mssql

* 142 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10035 tests as oracle

* 142 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10035 tests as mysql

* 142 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10035 tests as Unspecified DB

* 142 failed
* 98% was OK

Time: 887735ms

---- ---- ---- ---- ---- ---- ----
### 93/622 `test/index/in/10/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col1 >= 88.39) OR col1 IN (SELECT col4 FROM tab0 WHERE col3 < 46) AND col1 IS NULL OR col0 IN (94,63,3,33,55) AND ((((col3 > 12)))) AND ((col0 <= 95)) OR col4 IS NULL AND (((((col3 > 40 OR (col3 IN (59,68,91,47,49,47) AND (col0 >= 36 AND col1 = 20.8 AND col1 > 88.32)) AND (col0 <= 10 OR col0 >= 60)))))) OR col4 > 16.23 OR col4 < 81.56 AND col3 < 76 AND col3 IS NULL OR (col0 < 27) AND (col0 > 81) OR col0 > 99 OR (((col3 > 32)))

context is not defined
```

#### ☓ Ran 10036 tests as sqlite

* 112 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10036 tests as postgresql

* 112 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10036 tests as mssql

* 112 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10036 tests as oracle

* 112 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10036 tests as mysql

* 112 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10036 tests as Unspecified DB

* 112 failed
* 98% was OK

Time: 909228ms

---- ---- ---- ---- ---- ---- ----
### 94/622 `test/index/in/10/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col1 IN (SELECT col4 FROM tab0 WHERE col3 > 94)) OR col3 > 37 AND (col1 IN (13.32,86.76))) AND col3 > 44

context is not defined
```

#### ☓ Ran 10035 tests as sqlite

* 103 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10035 tests as postgresql

* 103 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10035 tests as mssql

* 103 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10035 tests as oracle

* 103 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
```sql
SELECT pk FROM tab0 WHERE (col1 < 43.33) AND ((((((((col3 < 3) OR ((col3 = 69)) AND col4 < 80.80))))) AND ((col3 > 58 AND col1 <= 5.39 AND col0 < 15)) AND col1 <= 24.43 AND ((col3 <= 6 AND ((((col0 <= 31 OR col3 > 57) OR col1 IS NULL OR (col3 > 50))) AND col0 > 71))) OR col4 IN (SELECT col1 FROM tab0 WHERE col0 >= 91) AND (((((((col0 IN (73,12,60,42,65)))) AND col1 < 13.73) AND (col0 BETWEEN 93 AND 1) AND col3 < 31 AND (col4 < 76.99) AND col1 IS NULL OR (((col4 IS NULL))) AND col0 > 0 OR (((col0 = 54 OR (col3 < 93 AND col0 < 70) OR (col3 = 97 AND (col1 < 2.44 OR col4 >= 74.53 OR col1 BETWEEN 19.87 AND 61.48 AND col0 > 66 OR (col0 > 61) OR ((((col3 < 17)))) OR (col4 IS NULL) OR (((col3 = 27 OR col0 > 80 OR (col3 > 77) AND col0 >= 95 OR col1 < 34.84 OR (col3 <= 28 OR (col1 <= 63.29 AND col0 <= 96) OR ((((((col3 < 89) AND (col4 = 24.1)))) AND col0 > 13 AND (col1 > 16.79) AND col1 < 13.48 OR (col3 > 7))) AND col1 <= 0.40 OR (col4 > 4.72 OR ((col0 >= 39))) AND (col0 = 5)) AND (col4 >= 24.39) OR ((((col0 >= 34) AND (col3 IS NULL) AND col3 = 27))) AND col0 >= 42 AND col3 <= 91 OR col3 = 8 AND col0 <= 54 OR col0 < 61) AND (col3 <= 56))) OR col1 < 0.77 OR col0 > 66 OR col0 < 23 AND col3 > 46 AND ((col1 >= 68.96)) AND (col4 IN (30.51,77.90)) AND (col1 IS NULL OR col1 >= 64.92) AND col1 >= 12.18 OR ((col0 < 65 AND (col0 <= 31 AND col3 = 54))) AND ((col3 <= 25)) AND (col3 <= 57) OR col0 <= 86)) OR (col0 = 71 OR ((col3 > 11))) AND (col1 >= 96.94)) OR (col4 >= 14.68) AND (col4 = 54.28 AND col3 = 23) AND col3 < 38)) AND col4 >= 22.83))) AND col4 >= 13.91 AND (col3 >= 25) AND col3 >= 79 OR (col0 = 88)))

context is not defined
```

#### ☓ Ran 10035 tests as mysql

* 103 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10035 tests as Unspecified DB

* 103 failed
* 98% was OK

Time: 921756ms

---- ---- ---- ---- ---- ---- ----
### 95/622 `test/index/in/10/slt_good_3.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col0 < 12 OR (col1 > 73.76 AND col4 > 27.56 AND col4 > 78.54) AND col0 > 17 AND (col4 <= 84.75 OR col0 >= 62 AND col0 < 85 AND col0 < 0 AND col0 > 20 OR col0 IS NULL AND (col4 >= 92.35 AND col3 < 85 OR col3 < 29) OR col0 < 70 AND ((col4 IN (63.71,22.52,17.76,39.58,18.13,96.18)))) OR (col0 > 83 AND col0 <= 47 OR col0 < 63 AND col0 > 79 OR ((col0 IN (SELECT col3 FROM tab0 WHERE (col3 < 7)) AND col1 > 29.3))) AND col4 < 81.57)

context is not defined
```

#### ☓ Ran 10037 tests as sqlite

* 124 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as postgresql

* 124 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as mssql

* 124 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as oracle

* 124 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as mysql

* 124 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10037 tests as Unspecified DB

* 124 failed
* 98% was OK

Time: 877162ms

---- ---- ---- ---- ---- ---- ----
### 96/622 `test/index/in/10/slt_good_4.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col0 <= 20 OR col0 IN (SELECT col3 FROM tab0 WHERE col3 IS NULL AND ((col3 > 58)) AND ((col0 < 69)) OR ((((col3 < 73) OR col4 < 36.62) OR col3 >= 60)) OR ((col1 IN (36.28,52.39,78.56) OR (col4 <= 86.71))) AND col1 >= 27.26 AND col1 <= 96.67 OR col3 > 31 OR ((col3 > 8) AND ((col1 >= 2.94 AND (col0 >= 11) AND col3 < 44)))) OR col4 > 91.91 OR (col0 IS NULL) AND (col1 > 5.2))

context is not defined
```

#### ☓ Ran 10038 tests as sqlite

* 130 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as postgresql

* 130 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as mssql

* 130 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as oracle

* 130 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as mysql

* 130 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as Unspecified DB

* 130 failed
* 98% was OK

Time: 906078ms

---- ---- ---- ---- ---- ---- ----
### 97/622 `test/index/in/10/slt_good_5.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col4 > 87.16 OR ((col3 >= 36) OR col0 < 40 OR (col1 <= 26.97) OR (col3 IN (59,50,61,94,4,84)) AND col0 <= 59 OR (((col0 <= 44) AND col3 < 19 AND (col1 IS NULL) OR (col0 IN (51)) OR ((col1 <= 3.28 OR ((col1 < 96.29)) AND col3 = 31 AND (((((col3 >= 33))))) OR col0 >= 62)))) AND col0 >= 53 AND (((col1 IS NULL OR col0 > 5)))) OR col0 < 99 AND (((col3 < 19))) OR col1 = 38.60 OR (((col4 < 53.72))) OR ((col4 IN (SELECT col1 FROM tab0 WHERE col4 = 5.68))) AND (col0 < 80 AND (((col3 >= 0)))))

context is not defined
```

#### ☓ Ran 10038 tests as sqlite

* 148 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as postgresql

* 148 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as mssql

* 148 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as oracle

* 148 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as mysql

* 148 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10038 tests as Unspecified DB

* 148 failed
* 98% was OK

Time: 878955ms

---- ---- ---- ---- ---- ---- ----
### 98/622 `test/index/in/100/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col1 IN (SELECT col4 FROM tab0 WHERE ((col3 IN (925,303,759)) OR col3 < 527)) OR (col1 IS NULL) AND col1 >= 53.87)) OR (col4 IN (88.49,65.43,965.90,709.68,638.39,196.65))

context is not defined
```

#### ☓ Ran 10128 tests as sqlite

* 136 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as postgresql

* 136 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as mssql

* 136 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as oracle

* 136 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as mysql

* 136 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as Unspecified DB

* 136 failed
* 98% was OK

Time: 847289ms

---- ---- ---- ---- ---- ---- ----
### 99/622 `test/index/in/100/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 < 789 AND ((col4 > 882.7 AND col0 < 765)) AND ((col0 IS NULL AND ((((col3 IN (752,856))))))) AND (col4 IS NULL) OR col0 = 39 AND (col3 >= 621) AND col3 >= 288 AND col3 = 362 OR (col0 >= 70 AND (col0 > 597 OR col1 >= 529.56)) AND col3 > 736 OR ((col3 IN (109,380,496,588,815,662) OR col4 IN (SELECT col1 FROM tab0 WHERE col0 <= 935 AND col1 <= 692.88)) AND col3 < 586) OR (col4 < 531.58 OR ((col3 < 82) AND (col3 < 630) OR col0 > 676 OR (col0 <= 282) AND (col0 >= 134 OR col3 < 572) OR ((col1 > 512.12) OR (col3 = 318) AND col3 > 130) OR ((col0 <= 150)) OR col0 > 298 AND col4 <= 642.54 AND col3 IS NULL) AND col3 > 553) AND (((col3 >= 863 OR (col3 > 753) OR ((col3 = 248)) AND col3 IS NULL OR col0 <= 987 OR col0 IS NULL))) OR col3 = 398 OR col0 IS NULL AND col0 <= 54 OR col0 < 448 AND col3 < 517 AND col1 IS NULL OR ((col1 IS NULL)) AND (col0 < 902) OR col1 < 713.45 AND col3 = 627 AND ((col3 <= 562)) OR col3 < 50 AND (col0 IN (341,447)) AND (col0 < 362) AND (col4 <= 787.11)

context is not defined
```

#### ☓ Ran 10127 tests as sqlite

* 160 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as postgresql

* 160 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as mssql

* 160 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as oracle

* 160 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as mysql

* 160 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as Unspecified DB

* 160 failed
* 98% was OK

Time: 928338ms

---- ---- ---- ---- ---- ---- ----
### 100/622 `test/index/in/100/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 IN (SELECT col0 FROM tab0 WHERE col0 IN (378,868,269,215,142)) AND col4 IN (983.98,999.55)

context is not defined
```

#### ☓ Ran 10128 tests as sqlite

* 169 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as postgresql

* 169 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as mssql

* 169 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as oracle

* 169 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as mysql

* 169 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10128 tests as Unspecified DB

* 169 failed
* 98% was OK

Time: 921697ms

---- ---- ---- ---- ---- ---- ----
### 101/622 `test/index/in/100/slt_good_3.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((((((col0 <= 382))) AND col4 IN (SELECT col1 FROM tab0 WHERE (col0 <= 332 OR (((col1 < 576.83)) OR col1 <= 724.21 OR col0 BETWEEN 587 AND 730 OR (col3 > 794 AND col1 IN (SELECT col4 FROM tab0 WHERE col1 IN (0.79,673.92,13.18,990.13) AND col4 >= 532.39))))))))) AND (((col0 > 66))) AND col0 > 328 OR col4 IN (139.49,540.58,8.48)

context is not defined
```

#### ☓ Ran 10126 tests as sqlite

* 124 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10126 tests as postgresql

* 124 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10126 tests as mssql

* 124 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10126 tests as oracle

* 124 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10126 tests as mysql

* 124 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10126 tests as Unspecified DB

* 124 failed
* 98% was OK

Time: 890157ms

---- ---- ---- ---- ---- ---- ----
### 102/622 `test/index/in/100/slt_good_4.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col0 IN (SELECT col3 FROM tab0 WHERE col1 < 551.34 AND col3 < 854) OR (col4 IN (289.55,34.33,397.17,386.31,250.87,133.69)))

context is not defined
```

#### ☓ Ran 10127 tests as sqlite

* 145 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as postgresql

* 145 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as mssql

* 145 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as oracle

* 145 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as mysql

* 145 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10127 tests as Unspecified DB

* 145 failed
* 98% was OK

Time: 966021ms

---- ---- ---- ---- ---- ---- ----
### 103/622 `test/index/in/1000/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 >= 1851 OR (col3 >= 2200) OR col4 < 8895.38 OR ((col0 < 3478 OR col0 > 1393 AND col0 IN (SELECT col3 FROM tab0 WHERE (((((col1 < 9268.74)) OR col3 < 253 AND col4 >= 6287.68 AND col0 IS NULL AND col4 BETWEEN 9052.7 AND 2883.57 AND col0 <= 5633) AND col4 = 1309.32) OR col3 <= 6351)) AND col1 >= 5993.61)) AND ((col1 = 1500.20)) AND col0 BETWEEN 2528 AND 1917 OR (((((((((col0 IN (9033))) AND (col3 IN (3853,7973,8080,934,6108))))) AND col3 > 4124))) OR (col0 IS NULL)) AND col4 = 123.13 AND (col0 <= 7804 OR col0 = 7668) AND (col0 < 3469 AND (col4 <= 887.38)) AND col3 >= 3873

context is not defined
```

#### ☓ Ran 11028 tests as sqlite

* 154 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 11028 tests as postgresql

* 154 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 11028 tests as mssql

* 154 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 11028 tests as oracle

* 154 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 11028 tests as mysql

* 154 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 11028 tests as Unspecified DB

* 154 failed
* 98% was OK

Time: 947126ms

---- ---- ---- ---- ---- ---- ----
### 104/622 `test/index/in/1000/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((((col1 = 3602.19 AND (col0 = 1745) OR (col3 >= 6363) OR col3 > 1560) AND (col0 <= 4175) AND (((col3 BETWEEN 5474 AND 5002) OR (col3 < 2324 AND col4 IS NULL AND col3 <= 8916 AND ((((((col0 > 7149 AND ((((col3 IS NULL OR col3 >= 1029 AND (col3 > 6606))) AND col0 = 3130)) AND (col1 BETWEEN 3350.91 AND 546.4 OR col1 = 8290.84))))) AND (col0 IS NULL)) OR (col3 = 275 OR (col4 >= 7921.0 AND (((col4 >= 7051.71))) OR (((((((col0 IN (5501,4250,1339,2622) OR col0 < 8181 OR (col0 < 1177 OR (col3 <= 3271 AND (col3 > 8132 AND col4 IN (9124.89,8323.11) AND col3 < 5652))) OR (col0 >= 6713) AND (col0 > 7431) OR ((col1 < 2106.4))) AND col3 > 9277)) OR (col0 < 4953 AND col1 >= 8328.2))) OR (col3 > 6312) OR col1 >= 5351.21 AND (col0 < 9337 OR col1 = 6016.25 AND col3 >= 7589) AND ((((col1 = 7795.73) AND col3 > 8868)) OR col0 <= 9937 AND ((col0 >= 8737)) AND (col4 < 6557.2) OR col3 >= 2380 AND (col3 IN (3354) AND (col4 >= 3742.2) AND col0 > 9493 AND col0 IN (SELECT col3 FROM tab0 WHERE col1 > 1715.56)))) OR col0 > 4997 AND col4 IS NULL OR (((col3 > 7012)))) AND col3 > 4627))) AND col0 < 2046) AND (col1 <= 1899.4) AND col1 <= 9909.72 OR col3 <= 2973)))) OR col3 < 6113)) AND col3 <= 2098 OR col1 > 4423.81 OR col1 <= 6142.22 AND ((col3 >= 6248 OR (col0 <= 6386 AND col4 < 4887.24 AND (col3 > 498) AND col3 < 9140 AND col3 <= 534 AND (col1 >= 8082.68 OR col1 >= 7706.12))) AND ((col1 >= 5727.68) OR ((col0 > 2874) AND col3 IS NULL OR col1 = 6420.65) OR (col3 <= 9150) AND ((col0 >= 3270) AND col0 < 8473 AND col4 IS NULL)) OR col0 = 8185 AND col0 > 3012) AND (col3 > 6156 OR col3 > 1365) OR (((col3 < 9020) AND (col1 IS NULL) AND col4 = 9736.62 OR col4 < 6101.56 AND col0 IS NULL AND col4 >= 7820.58 OR (col4 > 1950.91) AND ((col0 IN (SELECT col3 FROM tab0 WHERE (col3 IS NULL AND col1 <= 2480.94) AND col0 > 766 AND (col4 >= 3833.81 OR col0 < 3815 OR ((((col3 > 9700 OR col4 = 5459.80) OR ((col3 >= 6058 AND col3 = 8291) AND (((col3 >= 7181))) OR (col3 < 6181) AND (col4 <= 7151.98 AND col1 < 3951.36 OR col0 < 2999 AND (col3 > 1982 OR ((col0 = 5386 AND col0 < 238))) AND col0 IN (2677,9671,4560,3511,7127,5903) AND ((col0 < 378) OR ((((col0 > 9848 AND (col3 > 5233)))) OR col1 <= 5590.7)))) AND ((col0 IS NULL) OR col0 > 3465) OR col1 <= 2346.16 AND col3 < 4666 OR ((col0 > 1326 AND col0 >= 2379)) AND col1 >= 6484.42 AND col0 < 4790 AND (((col0 = 1112))))) OR (col0 > 8075)) AND col3 > 3164 AND (col0 > 5346 OR col0 >= 5360) OR col1 < 7129.15)))))) OR ((((col0 > 4875) AND col3 BETWEEN 7310 AND 3338 OR (col3 = 9971) AND ((col3 = 205)))) OR col3 > 4941) OR col3 < 8807

context is not defined
```

#### ☓ Ran 11024 tests as sqlite

* 115 failed
* 98% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 11024 tests as postgresql

* 115 failed
* 98% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 11024 tests as mssql

* 115 failed
* 98% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 11024 tests as oracle

* 115 failed
* 98% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 11024 tests as mysql

* 115 failed
* 98% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 11024 tests as Unspecified DB

* 115 failed
* 98% was OK

Time: 948018ms

---- ---- ---- ---- ---- ---- ----
### 105/622 `test/index/orderby/10/slt_good_0.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 < 204) AND col3 IN (SELECT col0 FROM tab0 WHERE col3 >= 218) AND col4 IN (SELECT col1 FROM tab0 WHERE (((((col3 IN (427) OR col3 <= 404)))) OR ((col0 IS NULL AND (col4 > 802.10 AND col0 = 651))) OR col3 BETWEEN 851 AND 573)) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10053 tests as sqlite

* 52 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as postgresql

* 52 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mssql

* 52 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as oracle

* 52 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mysql

* 52 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as Unspecified DB

* 52 failed
* 99% was OK

Time: 288814ms

---- ---- ---- ---- ---- ---- ----
### 106/622 `test/index/orderby/10/slt_good_1.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col3 <= 161) OR (col0 IN (SELECT col3 FROM tab0 WHERE (col1 > 857.76 OR (col1 >= 322.83) AND ((col4 > 795.47)) AND col0 >= 884 OR ((col3 > 853)) AND (col0 <= 291) AND (col1 <= 344.78 OR col3 > 697 AND ((col0 > 13 OR col0 < 76)) AND col4 IS NULL AND (col3 >= 434 AND col3 < 98 AND col3 BETWEEN 812 AND 2))) AND col0 >= 886)) OR ((col1 = 866.5 AND col1 >= 74.62 AND ((col0 >= 278))))) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10054 tests as sqlite

* 40 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as postgresql

* 40 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as mssql

* 40 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as oracle

* 40 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as mysql

* 40 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as Unspecified DB

* 40 failed
* 99% was OK

Time: 289252ms

---- ---- ---- ---- ---- ---- ----
### 107/622 `test/index/orderby/10/slt_good_10.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (((col3 IN (SELECT col0 FROM tab0 WHERE ((col3 = 724)))) OR col1 >= 830.50)) AND col4 > 904.52 AND col4 >= 767.1 ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10051 tests as sqlite

* 88 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as postgresql

* 88 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as mssql

* 88 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as oracle

* 88 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as mysql

* 88 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as Unspecified DB

* 88 failed
* 99% was OK

Time: 325526ms

---- ---- ---- ---- ---- ---- ----
### 108/622 `test/index/orderby/10/slt_good_11.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col1 >= 733.61) AND col0 IN (SELECT col3 FROM tab0 WHERE (col3 > 678 AND col0 IN (557,100,457,895,170,737)))) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10053 tests as sqlite

* 40 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as postgresql

* 40 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mssql

* 40 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as oracle

* 40 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mysql

* 40 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as Unspecified DB

* 40 failed
* 99% was OK

Time: 280014ms

---- ---- ---- ---- ---- ---- ----
### 109/622 `test/index/orderby/10/slt_good_12.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col4 IN (SELECT col1 FROM tab0 WHERE ((col0 IN (72,353))) AND col4 < 456.52)) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10053 tests as sqlite

* 64 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as postgresql

* 64 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mssql

* 64 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as oracle

* 64 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mysql

* 64 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as Unspecified DB

* 64 failed
* 99% was OK

Time: 299976ms

---- ---- ---- ---- ---- ---- ----
### 110/622 `test/index/orderby/10/slt_good_13.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE ((col3 = 171)) OR col4 <= 664.8 OR (col4 IN (869.18,522.11,258.67,710.78,584.22,767.7)) AND col4 <= 133.72 AND col4 IS NULL AND col0 >= 298) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10051 tests as sqlite

* 76 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as postgresql

* 76 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as mssql

* 76 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as oracle

* 76 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as mysql

* 76 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as Unspecified DB

* 76 failed
* 99% was OK

Time: 324853ms

---- ---- ---- ---- ---- ---- ----
### 111/622 `test/index/orderby/10/slt_good_14.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 IN (SELECT col0 FROM tab0 WHERE col0 IS NULL) AND col0 >= 68 AND ((col1 > 985.18) OR col3 >= 451 AND (((((((col0 = 183))) OR ((col4 = 731.44)))))) OR col4 < 254.82 AND col1 > 391.70) OR col0 <= 586 AND col3 <= 383 ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10053 tests as sqlite

* 16 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as postgresql

* 16 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mssql

* 16 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as oracle

* 16 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mysql

* 16 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as Unspecified DB

* 16 failed
* 99% was OK

Time: 262378ms

---- ---- ---- ---- ---- ---- ----
### 112/622 `test/index/orderby/10/slt_good_15.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col3 = 313) AND col4 <= 677.13 OR (col1 <= 414.39 AND col0 IN (SELECT col3 FROM tab0 WHERE (col3 <= 272 AND col0 > 93))) AND col3 >= 806) AND col0 > 123 ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10052 tests as sqlite

* 28 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as postgresql

* 28 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as mssql

* 28 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as oracle

* 28 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as mysql

* 28 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as Unspecified DB

* 28 failed
* 99% was OK

Time: 372252ms

---- ---- ---- ---- ---- ---- ----
### 113/622 `test/index/orderby/10/slt_good_16.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE (col4 = 445.54) AND (col0 >= 283)) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10050 tests as sqlite

* 52 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10050 tests as postgresql

* 52 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10050 tests as mssql

* 52 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10050 tests as oracle

* 52 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10050 tests as mysql

* 52 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10050 tests as Unspecified DB

* 52 failed
* 99% was OK

Time: 322036ms

---- ---- ---- ---- ---- ---- ----
### 114/622 `test/index/orderby/10/slt_good_17.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col1 IN (SELECT col4 FROM tab0 WHERE col0 = 747) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10054 tests as sqlite

* 64 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as postgresql

* 64 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as mssql

* 64 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as oracle

* 64 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as mysql

* 64 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10054 tests as Unspecified DB

* 64 failed
* 99% was OK

Time: 385605ms

---- ---- ---- ---- ---- ---- ----
### 115/622 `test/index/orderby/10/slt_good_18.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 IN (SELECT col0 FROM tab0 WHERE col0 < 407) OR (col0 >= 779 OR col3 <= 968)) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10053 tests as sqlite

* 76 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as postgresql

* 76 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mssql

* 76 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as oracle

* 76 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mysql

* 76 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as Unspecified DB

* 76 failed
* 99% was OK

Time: 354008ms

---- ---- ---- ---- ---- ---- ----
### 116/622 `test/index/orderby/10/slt_good_19.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col3 IN (SELECT col0 FROM tab0 WHERE col1 > 464.89 OR col0 IS NULL) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10052 tests as sqlite

* 64 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as postgresql

* 64 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as mssql

* 64 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as oracle

* 64 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as mysql

* 64 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as Unspecified DB

* 64 failed
* 99% was OK

Time: 254985ms

---- ---- ---- ---- ---- ---- ----
### 117/622 `test/index/orderby/10/slt_good_2.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((col0 < 262 OR (col0 <= 778 AND col0 >= 217 AND col4 IS NULL) AND col3 <= 204 OR col0 >= 31) AND (col0 < 751) AND (col1 = 369.16) OR (col1 IN (SELECT col4 FROM tab0 WHERE ((col3 IS NULL))) AND col0 IS NULL AND col0 > 521) OR col3 BETWEEN 552 AND 745) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10051 tests as sqlite

* 16 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as postgresql

* 16 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as mssql

* 16 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as oracle

* 16 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as mysql

* 16 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as Unspecified DB

* 16 failed
* 99% was OK

Time: 324944ms

---- ---- ---- ---- ---- ---- ----
### 118/622 `test/index/orderby/10/slt_good_20.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col4 < 384.93 OR col1 < 239.78 OR col4 = 233.10 OR (col3 IN (SELECT col0 FROM tab0 WHERE (col0 > 428) OR col3 > 471 AND col3 IN (SELECT col0 FROM tab0 WHERE col0 < 986 AND (col3 < 892)) OR col0 = 201 AND col1 >= 908.84))) OR col4 = 925.62 OR col3 >= 628 AND col1 > 669.11 ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10052 tests as sqlite

* 28 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as postgresql

* 28 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as mssql

* 28 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as oracle

* 28 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as mysql

* 28 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as Unspecified DB

* 28 failed
* 99% was OK

Time: 293140ms

---- ---- ---- ---- ---- ---- ----
### 119/622 `test/index/orderby/10/slt_good_21.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE col0 IN (SELECT col3 FROM tab0 WHERE col3 > 495) OR col3 < 582 ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10053 tests as sqlite

* 52 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as postgresql

* 52 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mssql

* 52 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as oracle

* 52 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mysql

* 52 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as Unspecified DB

* 52 failed
* 99% was OK

Time: 342645ms

---- ---- ---- ---- ---- ---- ----
### 120/622 `test/index/orderby/10/slt_good_22.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE ((((col4 IN (SELECT col1 FROM tab0 WHERE ((col0 > 878)) AND col4 < 887.83 OR (col0 >= 738) AND col3 BETWEEN 56 AND 175 OR col4 < 884.89 AND col3 > 601) OR (col3 > 386))))) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10052 tests as sqlite

* 76 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as postgresql

* 76 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as mssql

* 76 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as oracle

* 76 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as mysql

* 76 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10052 tests as Unspecified DB

* 76 failed
* 99% was OK

Time: 312930ms

---- ---- ---- ---- ---- ---- ----
### 121/622 `test/index/orderby/10/slt_good_23.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 < 831 OR col0 IN (SELECT col3 FROM tab0 WHERE col3 > 139)) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10053 tests as sqlite

* 16 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as postgresql

* 16 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mssql

* 16 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as oracle

* 16 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as mysql

* 16 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
#### ☓ Ran 10053 tests as Unspecified DB

* 16 failed
* 99% was OK

Time: 279931ms

---- ---- ---- ---- ---- ---- ----
### 122/622 `test/index/orderby/10/slt_good_24.test`

_Mimic sqlite_
`setThreshold not implemented`
```sql
INSERT INTO tab1 SELECT * FROM tab0

Wrong NULL value in NOT NULL column pk
```

```sql
SELECT pk FROM tab0 WHERE (col3 > 199 OR col0 > 75 AND col3 < 285 AND ((((((col3 < 749))) AND (col0 > 688))) AND (col0 BETWEEN 296 AND 153) AND col1 = 400.59 AND col4 BETWEEN 785.71 AND 944.30 OR (((col1 > 94.52 AND col3 < 88 AND col1 BETWEEN 148.70 AND 716.83 AND ((col0 >= 578))) AND col4 IN (SELECT col1 FROM tab0 WHERE (col1 > 107.60 OR col0 <= 350 AND (col3 = 741))))) OR col3 <= 818)) ORDER BY 1 DESC

context is not defined
```

#### ☓ Ran 10051 tests as sqlite

* 40 failed
* 99% was OK

_Mimic postgresql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as postgresql

* 40 failed
* 99% was OK

_Mimic mssql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as mssql

* 40 failed
* 99% was OK

_Mimic oracle_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as oracle

* 40 failed
* 99% was OK

_Mimic mysql_
`setThreshold not implemented`
#### ☓ Ran 10051 tests as mysql

* 40 failed
* 99% was OK

_Mimic Unspecified DB_
`setThreshold not implemented`
