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
| **Total duration**        | 0.12532246s |
| **Average test duration** | 3.685954ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |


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

  * **Duration:** 0.698902ms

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
| **Total duration**        | 0.00544362s |
| **Average test duration** | 0.320212ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 0.004601516s |
| **Average test duration** | 0.287594ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 0.003296112s |
| **Average test duration** | 0.329611ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 0.003231812s |
| **Average test duration** | 1.615906ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 0.00273601s |
| **Average test duration** | 0.912003ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 0.001357505s |
| **Average test duration** | 0.452501ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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

| GLOBAL RESULT             | 1 FAILED |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 32 (96%) |
| **Total duration**        | 0.02325478s |
| **Average test duration** | 0.70469ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |


## Validation tests

### Listing

|    #    |                    UUID                    |    Status    |
| :-----: | :----------------------------------------: | :----------: |
| [32](#32) | [1655f288-4d02-11e6-8c9d-819288b39233](#32) | [FAILED](#32) |



### 32

* **UUID:** `1655f288-4d02-11e6-8c9d-819288b39233`

* **Description:**

  > STC-S

* **Query:**

  ```sql
  select * from foo where 1=CONTAINS(
          REGION('Union ICRS (Position 1 2 Intersection (circle  1 2 3 box 1 2 3 4 circle 30 40 2))'),
  
          REGION('circle GALACTIC 1 2 3')
        )
  ```

* **ADQL version:** v2.1

* **Expected:** success

* **Test:**

  * **Duration:** 2.217408ms

  * **Status:** FAILED

  * **Error:**

    > Parsing error: 2 unsupported expressions!
    >   - Unsupported region type: "UNION"!
    >   - Unsupported region type: "INTERSECTION"!
# Optional 2 - User Defined Functions


## About the validation set

| _Key_               | _Value_                                                      |
| ------------------- | ------------------------------------------------------------ |
| **Title**           | Optional 2 - User Defined Functions |
| **Origin**          | File (/home/runner/work/lyonetia/lyonetia/src/adql/ivoa/O2_user_defined_functions.xml) |
| **Publisher**       | [CDS](http://cds.unistra.fr) |
| **Contact**         | [Gregory Mantelet](mailto:gmantelet@astro.unistra.fr) |
| **Description**     | Optional User Defined Functions (UDF) (cf 4.3 in ADQL-2.1). |
| **Available tests** | 2 |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 2 (100%) |
| **Total duration**        | 0.002062808s |
| **Average test duration** | 1.031404ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 8.91304E-4s |
| **Average test duration** | 0.297101ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 0.001850206s |
| **Average test duration** | 0.616735ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 0.00557002s |
| **Average test duration** | 0.557002ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 0.003233812s |
| **Average test duration** | 0.461973ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 0.001015004s |
| **Average test duration** | 0.253751ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 8.32703E-4s |
| **Average test duration** | 0.416351ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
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
| **Total duration**        | 7.89403E-4s |
| **Average test duration** | 0.263134ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |


## Summary

| GLOBAL RESULT             | OK |
| ------------------------- | ------------------------------------------------------------ |
| **Successful tests**      | 0 (100%) |
| **Total duration**        | 0.0s |
| **Average test duration** | 0.0ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |



## General errors

* Error #1:
  > Incorrect XML syntax! Cause: org.xml.sax.SAXParseException; lineNumber: 1; columnNumber: 1; Content is not allowed in prolog.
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
| **Total duration**        | 0.059623215s |
| **Average test duration** | 1.355073ms |
| **Execution date (UTC)**  | Feb 3, 2023 3:52:15 PM |
