# Whitespace


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Whitespace |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/0_whitespace.xml) |
| **Publisher**       | [Heidelberg GAVO Data Center](http://dc.g-vo.org) |
| **Contact**         | [Jon Juaristi Campillo](mailto:juaristi@uni-heidelberg.de) |
| **Description**     | ADQL whitespace and related trivial syntax test queries |
| **Available tests** | 36 |


## Summary

| GLOBAL RESULT             | 7 FAILED |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 29 (80%) |
| **Total duration**        | 0.12056267s |
| **Average test duration** | 3.348963ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |


## Validation tests

### Listing

|    #    |                    UUID                    |    Status    |
| :-----: | :----------------------------------------: | :----------: |
| [9](#9) | [118c7d86-4509-11e6-b60c-9d2c33f9b7a2](#9) | [FAILED](#9) |
| [10](#10) | [1aa0786e-4509-11e6-b60c-9d2c33f9b7a2](#10) | [FAILED](#10) |
| [11](#11) | [e48c4834-450d-11e6-b20b-6d529bdffd4c](#11) | [FAILED](#11) |
| [23](#23) | [d4c3a72c-4458-11e6-96e2-28b2bdcff70b](#23) | [FAILED](#23) |
| [24](#24) | [dbef92f4-4458-11e6-96e2-28b2bdcff70b](#24) | [FAILED](#24) |
| [31](#31) | [1f5d27dc-450c-11e6-8564-332de33a5c03](#31) | [FAILED](#31) |
| [35](#35) | [a66c56e6-f18d-11e8-96df-28d244962af0](#35) | [FAILED](#35) |



### 9

* **UUID:** `118c7d86-4509-11e6-b60c-9d2c33f9b7a2`

* **Description:**

  > Simple whitespace predicates

* **Query:**

  ```sql
  select x from y where CENTROID( 3 )=x
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 0.313801ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error:  Encountered "3". Was expecting one of: "BOX" "CENTROID" "CIRCLE" "POINT" "POLYGON" "REGION" "CAST" "\"" <REGULAR_IDENTIFIER_CANDIDATE> <REGULAR_IDENTIFIER_CANDIDATE> 



### 10

* **UUID:** `1aa0786e-4509-11e6-b60c-9d2c33f9b7a2`

* **Description:**

  > Invalid simple whitespace predicates

* **Query:**

  ```sql
  select x from y where COUNT( * ) > 5
  ```

* **ADQL version:** v2.1

* **Expected:** failure

* **Test:**

  * **Duration:** 1.094501ms

  * **Status:** FAILED

  * **Error:**

    > Unexpected test result.



### 11

* **UUID:** `e48c4834-450d-11e6-b20b-6d529bdffd4c`

* **Description:**

  > misc bad queries for error message optimization

* **Query:**

  ```sql
  SELECT POINT( 'junk' , 3, 4) FROM z
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 1.135802ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error: 1 unsupported expressions!
    >   - Incorrect syntax: "junk" was unexpected! Expected syntax: "[(ECLIPTIC|FK4|FK5|J2000|GALACTIC|ICRS|UNKNOWNFRAME)] [(BARYCENTER|GEOCENTER|HELIOCENTER|LSR|TOPOCENTER|RELOCATABLE|UNKNOWNREFPOS)] [(CARTESIAN2|CARTESIAN3|SPHERICAL2)]" ; an empty string is also allowed and will be interpreted as the coordinate system locally used.



### 23

* **UUID:** `d4c3a72c-4458-11e6-96e2-28b2bdcff70b`

* **Description:**

  > Various join forms

* **Query:**

  ```sql
  select x from t1 INNER JOIN (t2
  		JOIN
  
  		t3)
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 0.390101ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error:  Encountered ")". Was expecting one of: "." "AS" "ON" "USING" "\"" <REGULAR_IDENTIFIER_CANDIDATE> 



### 24

* **UUID:** `dbef92f4-4458-11e6-96e2-28b2bdcff70b`

* **Description:**

  > Various join forms

* **Query:**

  ```sql
  select x from (
  		t1 JOIN t4
  
  		) FULL OUTER JOIN (
  		t2 JOIN t3
  
  		)
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 0.3023ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error:  Encountered ")". Was expecting one of: "." "AS" "ON" "USING" "\"" <REGULAR_IDENTIFIER_CANDIDATE> 



### 31

* **UUID:** `1f5d27dc-450c-11e6-8564-332de33a5c03`

* **Description:**

  > subqueries join

* **Query:**

  ```sql
  select * from ( select * from urks.a, b, ( select * from c, monk.d ) as q ) as r join ( select * from x, y ) as p
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 0.788302ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error:  Encountered "<EOF>". Was expecting one of: "ON" "USING" 



### 35

* **UUID:** `a66c56e6-f18d-11e8-96df-28d244962af0`

* **Description:**

  > Order by internal whitespace and stuck sort direction

* **Query:**

  ```sql
  select * from bar order   by foo asc, 2desc
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 0.732601ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error: Invalid ADQL regular identifier: "2desc"!
    >  (HINT: If it aims to be a column/table name/alias, you should write it between double quotes.)
# 1. SELECT


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 1. SELECT |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/1_select.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries aiming to test the SELECT clause (column names, *, label/AS, DISTINCT, ...). |
| **Available tests** | 17 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 17 (100%) |
| **Total duration**        | 0.005570108s |
| **Average test duration** | 0.327653ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# 2. WHERE


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 2. WHERE |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/2_where.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries with simple native (i.e. mandatory) rows constraints. |
| **Available tests** | 10 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 10 (100%) |
| **Total duration**        | 0.003259305s |
| **Average test duration** | 0.32593ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# 3. Math functions


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 3. Math functions |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/3_math_functions.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries using the mandatory mathematical and trigonometrical functions (cf 2.3 in ADQL-2.1). |
| **Available tests** | 2 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 2 (100%) |
| **Total duration**        | 0.003395005s |
| **Average test duration** | 1.697502ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# 4. Aggregate functions


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 4. Aggregate functions |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/4_aggregation.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries with aggregate functions. |
| **Available tests** | 3 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 3 (100%) |
| **Total duration**        | 0.029354341s |
| **Average test duration** | 9.78478ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# 5. ORDER BY


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 5. ORDER BY |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/5_order_by.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries aiming to test the ORDER BY clause. |
| **Available tests** | 3 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 3 (100%) |
| **Total duration**        | 0.001419902s |
| **Average test duration** | 0.4733ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# Optional 1 - Geometries


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 1 - Geometries |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O1_geometrical_functions.xml) |
| **Publisher**       | [Heidelberg GAVO Data Center](http://dc.g-vo.org) |
| **Contact**         | [Markus Demleitner](mailto:msdemlei@ari.uni-heidelberg.de) |
| **Description**     | ADQL geometry test queries (cf 4.2 in ADQL-2.1): AREA, BOX, CENTROID, CIRCLE, CONTAINS, COORD1, COORD2, COORDSYS, DISTANCE, INTERSECTS, POINT, POLYGON, REGION. |
| **Available tests** | 33 |


## Summary

| GLOBAL RESULT             | 5 FAILED |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 28 (84%) |
| **Total duration**        | 0.015390221s |
| **Average test duration** | 0.46637ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |


## Validation tests

### Listing

|    #    |                    UUID                    |    Status    |
| :-----: | :----------------------------------------: | :----------: |
| [1](#1) | [ccd99070-4508-11e6-b60c-9d2c33f9b7a2](#1) | [FAILED](#1) |
| [8](#8) | [052cd50e-4509-11e6-b60c-9d2c33f9b7a2](#8) | [FAILED](#8) |
| [12](#12) | [898cf934-450c-11e6-8564-332de33a5c03](#12) | [FAILED](#12) |
| [13](#13) | [dfd90750-450d-11e6-b20b-6d529bdffd4c](#13) | [FAILED](#13) |
| [21](#21) | [b8bca746-4cfe-11e6-b1bc-3d3af74034fa](#21) | [FAILED](#21) |



### 1

* **UUID:** `ccd99070-4508-11e6-b60c-9d2c33f9b7a2`

* **Description:**

  > Simple geometry predicates

* **Query:**

  ```sql
  select x from y where Point(NULL, 2, 3)=x
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 0.4118ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error:  Encountered "NULL". Was expecting one of: "(" "+" "-" "AVG" "MAX" "MIN" "SUM" "COUNT" "\'" <SCIENTIFIC_NUMBER> <UNSIGNED_FLOAT> <UNSIGNED_INTEGER> "\"" <REGULAR_IDENTIFIER_CANDIDATE> <REGULAR_IDENTIFIER_CANDIDATE> 
    > (HINT: "NULL" is a reserved ADQL word in v2.1. To use it as a column/table/schema name/alias, write it between double quotes.)



### 8

* **UUID:** `052cd50e-4509-11e6-b60c-9d2c33f9b7a2`

* **Description:**

  > Invalid simple geometry predicates

* **Query:**

  ```sql
  select x from y where Point(2,3)=x
  ```

* **ADQL version:** v2.1

* **Expected:** failure

* **Test:**

  * **Duration:** 0.3853ms

  * **Status:** FAILED

  * **Error:**

    > Unexpected test result.



### 12

* **UUID:** `898cf934-450c-11e6-8564-332de33a5c03`

* **Description:**

  > bad coordinate system accepted at the grammar level

* **Query:**

  ```sql
  select point('QUARK', 1, 2) from spatial
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 0.3202ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error: 1 unsupported expressions!
    >   - Incorrect syntax: "QUARK" was unexpected! Expected syntax: "[(ECLIPTIC|FK4|FK5|J2000|GALACTIC|ICRS|UNKNOWNFRAME)] [(BARYCENTER|GEOCENTER|HELIOCENTER|LSR|TOPOCENTER|RELOCATABLE|UNKNOWNREFPOS)] [(CARTESIAN2|CARTESIAN3|SPHERICAL2)]" ; an empty string is also allowed and will be interpreted as the coordinate system locally used.



### 13

* **UUID:** `dfd90750-450d-11e6-b20b-6d529bdffd4c`

* **Description:**

  > misc bad queries for error message optimization

* **Query:**

  ```sql
  select POINT(3,4) FROM z
  ```

* **ADQL version:** v2.1

* **Expected:** failure

* **Test:**

  * **Duration:** 0.257801ms

  * **Status:** FAILED

  * **Error:**

    > Unexpected test result.



### 21

* **UUID:** `b8bca746-4cfe-11e6-b1bc-3d3af74034fa`

* **Description:**

  > metadata inference samples

* **Query:**

  ```sql
  select point(NULL, ra1, 2) from spatial
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 0.203301ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error:  Encountered "NULL". Was expecting one of: "(" "+" "-" "AVG" "MAX" "MIN" "SUM" "COUNT" "\'" <SCIENTIFIC_NUMBER> <UNSIGNED_FLOAT> <UNSIGNED_INTEGER> "\"" <REGULAR_IDENTIFIER_CANDIDATE> <REGULAR_IDENTIFIER_CANDIDATE> 
    > (HINT: "NULL" is a reserved ADQL word in v2.1. To use it as a column/table/schema name/alias, write it between double quotes.)
# Optional 2 - User Defined Functions


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 2 - User Defined Functions |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O2_user_defined_functions.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | Optional User Defined Functions (UDF) (cf 4.3 in ADQL-2.1). |
| **Available tests** | 1 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 1 (100%) |
| **Total duration**        | 6.20101E-4s |
| **Average test duration** | 0.620101ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# Optional 3. String functions and operators


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 3. String functions and operators |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O3_string_functions_and_operators.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | Optional string functions (cf 4.4 in ADQL-2.1): LOWER, UPPER, ILIKE. |
| **Available tests** | 3 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 3 (100%) |
| **Total duration**        | 8.17501E-4s |
| **Average test duration** | 0.2725ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# Optional 4 - Common Table Expressions


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 4 - Common Table Expressions |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O4_common_table_expression.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | Optional Common Table Expressions (CTE) (cf 4.5 in ADQL-2.1): WITH. |
| **Available tests** | 3 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 3 (100%) |
| **Total duration**        | 0.001841102s |
| **Average test duration** | 0.6137ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# Optional 5 - Set operators


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 5 - Set operators |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O5_set_operators.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | Optional Set operators (cf 4.6 in ADQL-2.1): UNION, EXCEPT, INTERSECT. |
| **Available tests** | 10 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 10 (100%) |
| **Total duration**        | 0.005464608s |
| **Average test duration** | 0.54646ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# Optional 6 - Type operations


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 6 - Type operations |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O6_type_operations.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | Optional type operations (cf 4.7 in ADQL-2.1): CAST. |
| **Available tests** | 7 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 7 (100%) |
| **Total duration**        | 0.003331705s |
| **Average test duration** | 0.475957ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# Optional 7 - Conditional functions.


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 7 - Conditional functions. |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O7_conditional_functions.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | Optional conditional functions (cf 4.8 in ADQL-2.1): COALESCE. |
| **Available tests** | 4 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 4 (100%) |
| **Total duration**        | 0.001243702s |
| **Average test duration** | 0.310925ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# Optional 8 - Unit operations.


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 8 - Unit operations. |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O8_unit_operations.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | Optional unit operations (cf 4.9 in ADQL-2.1): IN_UNIT. Most of the errors can only be generated with a working ADQL service since unit has to be provided and then checked against the desired output unit. |
| **Available tests** | 2 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 2 (100%) |
| **Total duration**        | 0.004936407s |
| **Average test duration** | 2.468203ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# Optional 9 - Cardinality


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 9 - Cardinality |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O9_cardinality.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | Optional cardinality operators (cf 4.10 in ADQL-2.1): OFFSET. |
| **Available tests** | 3 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 3 (100%) |
| **Total duration**        | 7.66301E-4s |
| **Average test duration** | 0.255433ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
# Extra 1 - ESO's Obscore queries sample


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Extra 1 - ESO's Obscore queries sample |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/X1_obscore_eso.xml) |
| **Publisher**       | [ESO](http://archive.eso.org/programmatic/#TAP) |
| **Contact**         | [Alberto Micol](mailto:amicol@eso.org) |
| **Description**     | ADQL-2.1 queries on ivoa.ObsCore at ESO's TAP service. |
| **Available tests** | 44 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 44 (100%) |
| **Total duration**        | 0.046310365s |
| **Average test duration** | 1.052508ms |
| **Execution date (UTC)**  | Jan 23, 2023 2:01:14 PM |
