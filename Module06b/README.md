# Module 06a — The Analytical Engine (DuckDB)

**Mohamed Hamed — HSBI Databases Portfolio**

## Introduction

In this module, the main idea was to learn about DuckDB and understand the difference between analytical and operational databases.

This module is connected to Module 05, where we studied normalization and denormalization. Here, we use a larger amount of data to compare SQLite and DuckDB and understand which one is better for different situations.

## Learning Goals — What I Want to Learn

- Understand the difference between SQLite and DuckDB and between operational and analytical databases. — Evidence: [Task 1](#task-1), [Task 3](#task-3) and [Task 5](#task-5).
- Learn how to convert data from SQLite to Parquet and understand the advantages of column-based storage. — Evidence: [Task 2](#task-2).
- Learn how to compare the performance of both databases when working with large amounts of data. — Evidence: [Task 3](#task-3).
- Understand how to read and compare query execution plans. — Evidence: [Task 4](#task-4).
- Learn when we should and should not use DuckDB. — Evidence: [Task 5](#task-5) and [Task 6](#task-6).
- Understand how to keep analytical data updated and reduce storage size using compression. — Evidence: [Task 6](#task-6) and [Homework](#homework).

My main goal was to understand the difference between operational and analytical databases, compare their performance and learn how to choose the right database for different applications.

## Evidence by Task

### Task 1

**Preparing the Data**

In this part, we use the data from Module 05 and increase the number of records from 200,000 to 2,000,000.

The reason for increasing the amount of data is to see the difference in performance when working with a large database.

The `prepare.py` file creates the historical database and exports the data into a CSV file.

This helped me understand why larger datasets are useful when comparing database performance.

Evidence: [Preparing the Data](prepare.py).

### Task 2

**Converting to Parquet**

In this task, the main goal was to understand how Parquet works and why it is useful for analytical databases.

Parquet stores data by columns instead of rows, which makes it useful when we only need specific columns from a large amount of data.

The `to_parquet.py` file converts the data to Parquet and checks that the number of rows and the total price are the same after the conversion.

This helped me understand the advantages of column-based storage for analytical queries.

Evidence: [Parquet Conversion](to_parquet.py).

### Task 3

**Comparing SQLite and DuckDB**

In this task, we compare the performance of SQLite and DuckDB by running similar queries on the same data.

The comparison includes:

- Dashboard queries.
- Monthly reports.
- Queries for a specific day.
- Aggregation queries.

An important thing in this task is to make sure that both databases return the same results before comparing their execution times.

The experiment is repeated five times, and the median execution time is used to make the comparison more reliable.

This helped me understand how different database engines perform when working with large amounts of data.

Evidence: [Performance Comparison](race.py), [Results](results.txt) and [Performance Measurements](metrics.json).

### Task 4

**Execution Plans**

This part is connected to what we studied in Module 03 about query execution plans.

SQLite uses `EXPLAIN QUERY PLAN`, while DuckDB uses `EXPLAIN ANALYZE`.

These commands help us understand how the database executes a query and how much work is needed to return the results.

This helped me understand how execution plans can explain why one query is faster than another.

Evidence: [Execution Plans](plan.py) and [Results](results.txt).

### Task 5

**When Not to Use DuckDB**

In this task, we compare SQLite and DuckDB when inserting 1,000 individual records and searching for specific records.

DuckDB is designed mainly for analytical queries and processing large amounts of data. However, this does not mean that it is better in every situation.

| SQLite | DuckDB |
|---|---|
| Operational databases | Analytical databases |
| Frequent small transactions | Large analytical queries |
| Individual record updates | Processing large datasets |
| Indexed lookups | Aggregations and reports |
| Row-based storage | Column-oriented processing |

I would use SQLite for collecting and updating data regularly, while I would use DuckDB for analysing historical data and creating reports.

This helped me understand that choosing a database depends on the type of work we want to perform.

Evidence: [Boundary Tests](boundary.py) and [Results](results.txt).

### Task 6

**Database Decision**

For this task, the main goal was to decide how we could use both databases together.

My choice would be to use SQLite as the main operational database and DuckDB for analysing the data.

Instead of running large reports directly on SQLite, we can create a Parquet copy of the data and use DuckDB to analyse it.

However, we need to refresh the analytical copy regularly to make sure that the reports are not using old information.

This helped me understand how different database engines can work together in the same project.

Evidence: [Database Recommendation](memo.md).

## Homework

### Parquet Compression

The `compress.py` file compares two compression methods:

- Snappy
- Zstandard (Zstd)

The main goal is to understand how compression can reduce the file size while keeping the same information.

Evidence: [Compression Comparison](compress.py).

### Refreshing the Data

The `refresh.py` file demonstrates how we can update the analytical copy and check that the data is correct.

This is important because the original SQLite database can change, and we need the analytical database to have updated information.

Evidence: [Data Refresh](refresh.py).

## How to Run the Experiments

From the main repository folder:

```powershell
uv sync
uv run python Module06a/run_module6a.py
```

If the Module 05 database is missing:

```powershell
uv run python Module05/run_module5.py
```

The experimental results are stored in `results.txt` and `metrics.json` after running the experiments successfully.

## Module Files

| File | Description |
|---|---|
| [prepare.py](prepare.py) | Prepares the historical data |
| [to_parquet.py](to_parquet.py) | Converts data to Parquet |
| [race.py](race.py) | Compares database performance |
| [plan.py](plan.py) | Compares execution plans |
| [boundary.py](boundary.py) | Tests individual inserts and lookups |
| [compress.py](compress.py) | Compares compression methods |
| [refresh.py](refresh.py) | Updates the analytical data |
| [memo.md](memo.md) | Database recommendation |
| [duckdb-notes.md](duckdb-notes.md) | Module notes |
| [results.txt](results.txt) | Experimental results |
| [metrics.json](metrics.json) | Performance measurements |
| [run_module6a.py](run_module6a.py) | Runs all the experiments |

## My Takeaway

The most important thing in this module is understanding the difference between operational and analytical databases.

Before choosing a database, we need to understand what kind of data we are working with and what we want to do with it.

I also found it interesting that we can use two different databases in the same project, where each database has its own purpose.

SQLite is more suitable for daily operations, while DuckDB is more suitable for analysing large amounts of data and creating reports.

## References

- [Official Module 06a — DuckDB Analytical Engine](https://github.com/iotempire/iotempire-teaching/blob/main/full-classes/hsbi-databases-10d/modules/06a-duckdb-analytical-engine.md)
- [Module 05](../Module05/)
- Adam Salman — Task Pod reference.
- [Mohamed Nassar — Module 06a](https://github.com/nassarrrrr/M.Nassar-HSBI-Database-Portofolio/tree/main/Module06a)
- [Reflection 06a](../Reflections/ref06a.md)
