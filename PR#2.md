# Whitespace


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Whitespace |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/0_whitespace.xml) |
| **Publisher**       | [Heidelberg GAVO Data Center](http://dc.g-vo.org) |
| **Contact**         | [Jon Juaristi Campillo](mailto:juaristi@uni-heidelberg.de) |
| **Description**     | ADQL whitespace and related trivial syntax test queries |
| **Available tests** | 34 |


## Summary

| GLOBAL RESULT             | 1 FAILED |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 33 (97%) |
| **Total duration**        | 0.16029279s |
| **Average test duration** | 4.714493ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:56 PM |


## Validation tests

### Listing

|    #    |                    UUID                    |    Status    |
| :-----: | :----------------------------------------: | :----------: |
| [33](#33) | [a66c56e6-f18d-11e8-96df-28d244962af0](#33) | [FAILED](#33) |



### 33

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

  * **Duration:** 0.853904ms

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
| **Total duration**        | 0.009397645s |
| **Average test duration** | 0.552802ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:56 PM |
# 2. FROM


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 2. FROM |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/2_from.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries aiming to test the FROM clause (single table, join, subquery). |
| **Available tests** | 16 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 16 (100%) |
| **Total duration**        | 0.007311835s |
| **Average test duration** | 0.456989ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:56 PM |
# 3. WHERE


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 3. WHERE |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/3_where.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries with simple native (i.e. mandatory) rows constraints. |
| **Available tests** | 10 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 10 (100%) |
| **Total duration**        | 0.004649023s |
| **Average test duration** | 0.464902ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
# 4. Math functions


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 4. Math functions |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/4_math_functions.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries using the mandatory mathematical and trigonometrical functions (cf 2.3 in ADQL-2.1). |
| **Available tests** | 2 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 2 (100%) |
| **Total duration**        | 0.004667623s |
| **Average test duration** | 2.333811ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
# 5. Aggregate functions


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 5. Aggregate functions |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/5_aggregation.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries with aggregate functions. |
| **Available tests** | 3 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 3 (100%) |
| **Total duration**        | 0.044654217s |
| **Average test duration** | 14.884739ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
# 6. ORDER BY


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | 6. ORDER BY |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/6_order_by.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | ADQL queries aiming to test the ORDER BY clause. |
| **Available tests** | 3 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 3 (100%) |
| **Total duration**        | 0.001705508s |
| **Average test duration** | 0.568502ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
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

| GLOBAL RESULT             | 2 FAILED |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 31 (93%) |
| **Total duration**        | 0.022615008s |
| **Average test duration** | 0.685303ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |


## Validation tests

### Listing

|    #    |                    UUID                    |    Status    |
| :-----: | :----------------------------------------: | :----------: |
| [1](#1) | [ccd99070-4508-11e6-b60c-9d2c33f9b7a2](#1) | [FAILED](#1) |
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

  * **Duration:** 0.570502ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error:  Encountered "NULL". Was expecting one of: "(" "+" "-" "AVG" "MAX" "MIN" "SUM" "COUNT" "\'" <SCIENTIFIC_NUMBER> <UNSIGNED_FLOAT> <UNSIGNED_INTEGER> "\"" <REGULAR_IDENTIFIER_CANDIDATE> <REGULAR_IDENTIFIER_CANDIDATE> 
    > (HINT: "NULL" is a reserved ADQL word in v2.1. To use it as a column/table/schema name/alias, write it between double quotes.)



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

  * **Duration:** 0.190901ms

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
| **Total duration**        | 9.39005E-4s |
| **Average test duration** | 0.939005ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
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
| **Total duration**        | 0.001218205s |
| **Average test duration** | 0.406068ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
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
| **Total duration**        | 0.003351416s |
| **Average test duration** | 1.117138ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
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
| **Total duration**        | 0.007637938s |
| **Average test duration** | 0.763793ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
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
| **Total duration**        | 0.006852434s |
| **Average test duration** | 0.978919ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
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
| **Total duration**        | 0.001388206s |
| **Average test duration** | 0.347051ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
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
| **Total duration**        | 0.001164406s |
| **Average test duration** | 0.582203ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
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
| **Total duration**        | 0.009144444s |
| **Average test duration** | 3.048148ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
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
| **Total duration**        | 0.07485926s |
| **Average test duration** | 1.701346ms |
| **Execution date (UTC)**  | Jan 27, 2023 5:20:57 PM |
