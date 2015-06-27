# SQLlogictest results for AlaSQL 0.1.10-dev

_2015-06-27T21:56:57.285Z_

Results from 622 test files:

-----------------------------
### 1/622 `test/evidence/in1.test`

#### ✔ Ran 0 tests

* 0 failed
* 0% was OK

Time: 102ms

-----------------------------
### 2/622 `test/evidence/in2.test`

```sql
CREATE TABLE t1( x INTEGER, y VARCHAR(8) )

Can not create table 't1', because it already exists in the database 'test_evidence_in__test'
```

```sql
SELECT 1 FROM t1 WHERE 1 IN (2)

Query was expected to return results (but did not): []
```

```sql
SELECT 1 FROM t1 WHERE 1 NOT IN (2)

List of result did not match expected. Check the sorting
```

```sql
SELECT 1 FROM t1 WHERE 1 IN (SELECT 1)

context is not defined
```

#### ☓ Ran 50 tests

* 37 failed
* 26% was OK

Time: 328ms

-----------------------------
### 3/622 `test/evidence/slt_lang_aggfunc.test`

```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

#### ☓ Ran 5 tests

* 1 failed
* 80% was OK

Time: 137ms

-----------------------------
### 4/622 `test/evidence/slt_lang_createtrigger.test`

```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

#### ☓ Ran 5 tests

* 1 failed
* 80% was OK

Time: 61ms

-----------------------------
### 5/622 `test/evidence/slt_lang_createview.test`

```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
SELECT x FROM t1 WHERE x>0

List of result did not match expected. Check the sorting
```

#### ☓ Ran 15 tests

* 3 failed
* 80% was OK

Time: 127ms

-----------------------------
### 6/622 `test/evidence/slt_lang_dropindex.test`

```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

#### ☓ Ran 6 tests

* 1 failed
* 83% was OK

Time: 38ms

-----------------------------
### 7/622 `test/evidence/slt_lang_droptable.test`

```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

#### ☓ Ran 9 tests

* 1 failed
* 88% was OK

Time: 69ms

-----------------------------
### 8/622 `test/evidence/slt_lang_droptrigger.test`

```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

#### ☓ Ran 5 tests

* 1 failed
* 80% was OK

Time: 79ms

-----------------------------
### 9/622 `test/evidence/slt_lang_dropview.test`

```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
SELECT x FROM view2

List of result did not match expected. Check the sorting
```

#### ☓ Ran 11 tests

* 3 failed
* 72% was OK

Time: 167ms

-----------------------------
### 10/622 `test/evidence/slt_lang_reindex.test`

```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

#### ☓ Ran 5 tests

* 1 failed
* 80% was OK

Time: 35ms

-----------------------------
### 11/622 `test/evidence/slt_lang_replace.test`

#### ✔ Ran 0 tests

* 0 failed
* 0% was OK

Time: 64ms

-----------------------------
### 12/622 `test/evidence/slt_lang_update.test`

```sql
CREATE INDEX t1i1 ON t1(x)

string is not a function
```

```sql
SELECT count(*) FROM t1 WHERE x=3

List of result did not match expected. Check the sorting
```

#### ☓ Ran 25 tests

* 10 failed
* 60% was OK

Time: 172ms

-----------------------------
### 13/622 `test/index/between/1/slt_good_0.test`

```sql
SELECT pk FROM tab0 WHERE col3 < 6 OR col3 < 1 AND col3 BETWEEN 2 AND 7

Query was expected to return results (but did not): []
```

```sql
SELECT pk FROM tab0 WHERE (col4 BETWEEN 6.51 AND 4.36) AND ((((col4 > 1.61)))) OR (col0 > 5) AND col0 > 9 OR col1 > 4.37 OR (col3 <= 4 AND col3 < 3 AND col0 >= 6) AND col1 = 3.2

List of result did not match expected. Check the sorting
```

```sql
SELECT pk FROM tab0 WHERE (col4 IN (5.85,5.95,6.30,0.0,1.27) AND (col4 IN (9.41,4.56,2.55,0.83,3.95,6.92) AND (col1 = 6.24)) OR col0 IN (SELECT col3 FROM tab0 WHERE (((((col0 IN (8,1) AND col0 IS NULL AND col1 < 9.21) AND col4 > 8.64 AND (col3 >= 9) OR col0 < 5)))))) AND (col1 < 7.95 OR col0 < 0) AND col3 >= 9 AND col0 < 2 OR col4 BETWEEN 1.13 AND 0.71 AND (col3 > 9) AND (col0 < 3)

context is not defined
```

