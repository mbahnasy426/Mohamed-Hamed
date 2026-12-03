# Module 03 — LLM-Assisted SQL & Query Profiling

This module follows the [HSBI course instructions](https://github.com/iotempire/iotempire-teaching/blob/main/full-classes/hsbi-databases-10d/modules/03-llm-assisted-sql-and-query-profiling.md), uses the **same warehouse schema and dataset** as [Mohamed Nassar's work](https://github.com/nassarrrrr/M.Nassar-HSBI-Database-Portofolio/tree/main/Module03), and is consistent with [Mohamed Hamed's Module 3 reflection](https://github.com/mbahnasy426/Mohamed-Hamed/blob/main/Reflections/ref03.md). Scripts and explanations are maintained in this portfolio; numerical timings should be measured on each machine.

## Learning-goal evidence

| Goal | My evidence |
| --- | --- |
| Advanced DQL: joins, groups, subqueries and windows | [AI-assisted query](llm_query.sql), [optional rewrites](stretcher_queries.sql) |
| Explain SCAN, SEARCH, COVERING, and temp B-trees | [Recorded query plans](results.txt), [study notes](sql-notes.md) |
| Measure index effects with medians and negative tests | [Benchmark code](bench.py), [results](results.txt) |
| Check AI-generated SQL for accuracy, performance and edge cases | [Runner assertions](run_module3.py), [correctness notes](sql-notes.md) |
| Demonstrate SQL injection and the safe fix | [Injection demonstration](injection_demo.py), [results](results.txt) |
| Translate SQL into relational algebra | [Algebra notes](algebra.md) |

## Completed in the reproducible scripts

- **Pod study Task A:** predict and inspect scans/searches on the Module02 sample, with and without an index.
- **Task B:** write the algebra translation and compare to SQL.
- **Task 1:** run the AI-assisted city report, compare its entire result to the provided reference, examine a real query plan, and prove the no-orders edge case.
- **Task 2:** measure dashboard and single-day lookup at four indexing stages. Three runs per stage, medians, and batched small query. Save the actual plans.
- **Task 3:** show a malicious name string returning 2,000 customers in an intentionally unsafe query and zero with a bound parameter; demonstrate apostrophe crash.
- **Task 4:** translate the query into σ, π, ⋈ and γ.
- **Optional Task 5:** run and compare aggregation, correlated subquery, and window function versions of a late-orders report.

**Not done by a script:** Task C (talking to a neighboring pod), real in-class discussion/curiosity swap, or any Discord post. Add honest evidence only when it happens.

## Evidence by Task

### Task A

**Query Plans and Indexes**

This task focuses on predicting and checking query execution plans using the Module02 database. It helped me understand the difference between SCAN and SEARCH and how adding an index can improve query performance.

Evidence: [Study Notes](sql-notes.md) and [Recorded Results](results.txt).

### Task B

**Relational Algebra**

This task focuses on translating SQL queries into relational algebra and comparing both representations. It helped me understand the mathematical operations behind SQL queries.

Evidence: [Algebra Notes](algebra.md).

### Task C

**Discussion with Another Pod**

The purpose of this task is to share knowledge, compare findings and discuss different approaches with another pod.

Status: Not yet completed.

### Task 1

**AI-Assisted SQL Queries**

This task uses an AI-generated SQL query to calculate customer counts and revenue by city. The results are compared with the reference query to verify their correctness. The query execution plan and the no-orders edge case are also examined.

This helped me understand why AI-generated queries should always be verified.

Evidence: [AI-Assisted Query](llm_query.sql), [Verification Script](run_module3.py) and [Results](results.txt).

### Task 2

**Query Profiling and Index Performance**

This task compares database performance at four different indexing stages. Each benchmark is executed three times, and the median execution time is calculated.

This helped me understand how indexes affect query performance and why an index is not always used by the database.

Evidence: [Benchmark Code](bench.py) and [Recorded Results](results.txt).

### Task 3

**SQL Injection and Bound Parameters**

This task demonstrates the difference between unsafe SQL queries and safe queries using bound parameters. It also shows how an apostrophe in user input can cause problems in an unsafe query.

This helped me understand the importance of database security and safe SQL programming.

Evidence: [Injection Demonstration](injection_demo.py) and [Results](results.txt).

### Task 4

**SQL and Relational Algebra**

This task translates SQL queries into relational algebra using the following operations:

- σ — Selection.
- π — Projection.
- ⋈ — Join.
- γ — Grouping and aggregation.

This helped me understand how SQL queries process and combine information from different tables.

Evidence: [Algebra Notes](algebra.md).

### Task 5

**Advanced SQL Queries — Optional Task**

This task compares three different approaches to generating a late-orders report:

- Aggregation.
- Correlated subqueries.
- Window functions.

This helped me understand that the same result can be achieved using different SQL approaches.

Evidence: [Optional SQL Queries](stretcher_queries.sql).


## Pod compatibility

- [Adam Salman](https://github.com/adamhsalman-droid/Adam.Salman-Portfolio): reproducible Module 3 scripts, checking and documentation.
- [Mohamed Nassar](https://github.com/nassarrrrr/M.Nassar-HSBI-Database-Portofolio/tree/main/Module03): warehouse benchmark and injection demo; same dataset and principles.
- [Mohamed Hamed](https://github.com/mbahnasy426/Mohamed-Hamed/blob/main/Reflections/ref03.md): learning notes on relational algebra, SCAN vs SEARCH, and AI checking.

[Main portfolio](../README.md) · [Reflection 03](../Reflections/ref03.md) · [Study notes](sql-notes.md).
