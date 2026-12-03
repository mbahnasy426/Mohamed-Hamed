# Module 05 — Normalization vs. Denormalization

**Mohamed Hamed — HSBI Databases Portfolio**

## Introduction

In this module, the main idea was to understand the difference between normalization and denormalization and how different database structures affect performance, storage and data integrity.

This module is connected to the previous modules, where we studied database relationships, constraints, indexes and query performance.

Since I missed the live session, I worked on the exercises independently to understand the concepts and reproduce the experiments.

## Learning Goals — What I Want to Learn

- Understand the difference between normalization and denormalization in databases. — Evidence: [Task 1](#task-1) and [Task 3](#task-3).
- Learn how to organize database tables using 1NF, 2NF and 3NF. — Evidence: [Task 1](#task-1) and [Task 3](#task-3).
- Understand how normalization reduces data redundancy and prevents data anomalies. — Evidence: [Task 2](#task-2) and [Task 3](#task-3).
- Learn how denormalization can improve query performance. — Evidence: [Task 4](#task-4).
- Learn how to compare normalized and denormalized databases in terms of execution time and storage size. — Evidence: [Task 4](#task-4) and [Task 5](#task-5).
- Understand how indexes affect query performance. — Evidence: [Task 5](#task-5).
- Learn when to use normalization and when to use denormalization in real-world applications. — Evidence: [Task 6](#task-6).

My main goal was to understand how different database structures affect performance, storage and data integrity, and how to choose the most suitable structure for different applications.

## Evidence by Task

### Task 1

**See It — Understanding Normalization**

In this task, I studied the basic concepts of normalization, denormalization and functional dependencies.

The three main normal forms are:

- **1NF:** Each column should contain atomic values, without multiple values stored together.
- **2NF:** Every non-key attribute should depend on the entire primary key.
- **3NF:** Non-key attributes should not depend on other non-key attributes.

The task also includes two ER diagrams to compare different database structures.

This helped me understand how database tables can be organized to reduce duplicated information.

Evidence: [Normalization Notes](normalization-notes.md).

### Task 2

**Break It — Data Anomalies**

In this task, the main goal was to understand the problems that can happen when a database is not properly normalized.

The three main problems are:

- **Insertion anomaly:** Difficulties adding new information without providing unrelated information.
- **Update anomaly:** The same information must be updated in multiple places.
- **Deletion anomaly:** Deleting one record can accidentally remove other important information.

The Python script demonstrates these problems using SQL statements.

This helped me understand why storing the same information multiple times can cause problems with data integrity.

Evidence: [Module 05 Runner](run_module5.py).

### Task 3

**Build It — Creating a Normalized Database**

In this task, the main goal was to build a normalized database and compare it with a denormalized reporting structure.

The database contains 200,000 records, which are used to study the differences between the two structures.

The normalized database separates information into related tables, while the denormalized structure stores information together to simplify reporting queries.

The scripts also check the number of records and verify foreign key relationships.

This helped me understand how normalization can reduce data redundancy and improve database consistency.

Evidence: [Database Setup](setup.sql) and [Module 05 Runner](run_module5.py).

### Task 4

**Race It — Comparing Query Performance**

In this task, we compare the performance of normalized and denormalized databases by running equivalent queries.

The comparison includes:

- Query execution time.
- Query execution plans.
- Aggregation results.
- The effect of combining information from different tables.

Five interleaved runs are performed for each approach to make the comparison more reliable.

It is important to verify that both approaches return the same results before comparing their performance.

This helped me understand why denormalized databases can sometimes be faster for reporting and analytical queries.

Evidence: [Experimental Results](results.txt) and [Module 05 Runner](run_module5.py).

### Task 5

**Price It — Storage, Updates and Indexes**

In this task, the main goal was to compare the additional costs of normalization and denormalization.

The comparison includes:

- Database storage size.
- Update costs.
- Index performance.
- Query execution time.

The site update experiment compares updating one row in the normalized database with updating 4,000 rows in the denormalized structure.

The `dbstat` tool is used to examine database storage requirements.

The experiment also compares query performance with and without the report index.

This helped me understand that improving query performance can sometimes increase storage requirements and maintenance costs.

Evidence: [Experimental Results](results.txt) and [Module 05 Runner](run_module5.py).

### Task 6

**Decide — Choosing the Right Database Structure**

In this task, the main goal was to decide when normalization or denormalization should be used.

| Normalization | Denormalization |
|---|---|
| Reduces data redundancy | Can contain duplicated information |
| Improves data consistency | Can simplify reporting queries |
| Easier to maintain consistent updates | May require multiple updates |
| Often requires more JOINs | Can reduce the number of JOINs |
| Suitable for operational databases | Suitable for reporting and analytical workloads |

I would use a normalized database for storing and regularly updating information. I would consider using a denormalized structure when faster reporting and analytical queries are important.

This helped me understand that neither approach is always better. The decision depends on the requirements of the application.

Evidence: [Decision Memo to Yasmin Kaya](memo.md).

### Task 7

**Harvest — Curiosity and Knowledge Sharing**

In this task, the main goal was to reflect on the experiments, prepare questions and exchange knowledge with another pod.

Some questions I prepared are:

- Is denormalization always faster than normalization?
- How much additional storage does denormalization require?
- Can indexes improve normalized database performance enough to avoid denormalization?
- Can normalization and denormalization be used together in the same project?

This task helped me think about how database design decisions can affect real-world applications.

Evidence: [Normalization Notes](normalization-notes.md) and [Reflection 05](../Reflections/ref05.md).

Status: Questions prepared. The actual discussion with another pod still needs to be completed.

## How to Run the Experiments

From the root of my `Mohamed-Hamed` portfolio, run:

```powershell
uv sync
uv run python Module05/run_module5.py
```

On the first run, the script creates `Module05/normalize.db` using `setup.sql`. Later runs reuse the database.

If a clean rebuild is necessary, back up the existing database before running:

```powershell
uv run python Module05/run_module5.py --rebuild
```

The experimental results are saved in `results.txt`.

The script checks:

- Database row counts.
- Foreign key relationships.
- Matching query results.
- Query execution times.
- Storage requirements.
- Update costs.
- Index performance.

The generated `normalize.db` file is ignored by Git because it can be recreated using the setup script.

**Important:** The `normalize.db` file should be kept because it will be used again in Module 06a.

## Module Files

| File | Description |
|---|---|
| [setup.sql](setup.sql) | Creates the normalized and denormalized database structures |
| [run_module5.py](run_module5.py) | Runs the experiments and verifies the results |
| [normalization-notes.md](normalization-notes.md) | Normalization concepts, ER diagrams and curiosity questions |
| [results.txt](results.txt) | Experimental results and performance measurements |
| [memo.md](memo.md) | Database recommendation and decision |
| `normalize.db` | Generated database used for the experiments |

## My Takeaway

The most important thing I learned in this module was the difference between normalization and denormalization.

Before this module, I mainly focused on how to store information and retrieve it using SQL. Now I understand that the structure of a database can also have a significant effect on its performance and storage requirements.

Normalization helps reduce duplicated information and makes it easier to maintain data consistency. Denormalization can make reporting queries faster, but it can also require more storage and additional work when updating information.

I also learned that indexes can improve database performance and should be considered before deciding to denormalize a database.

My main takeaway is that we should understand the requirements of an application before choosing its database structure.

## Reflection 05

[My Reflection 05](../Reflections/ref05.md)
