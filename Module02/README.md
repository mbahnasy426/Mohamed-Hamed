# Module 02 — Data Contracts & Reading Legacy Schemas

**Focus:** inspect a broken maintenance database, reconstruct its intended ER model, prove defects using SQL, and describe a corrected executable contract.

## Learning goals and evidence

| Learning goal | Evidence |
|---|---|
| Reconstruct entities, keys, relationships and cardinality | [ER audit with Mermaid diagram](er-audit.md) |
| Distinguish 1:1, 1:n and m:n and draw examples | [Four ER sketches and SQL proof](er-examples.md) |
| Find defects using real queries, not guesses | [SQL for five defects](defect-queries.sql) and [recorded results](er-audit.md) |
| Explain natural vs surrogate keys | [ER audit — key choices](er-audit.md) |
| Implement a code-first data contract | [Pydantic + SQLAlchemy contract](contract.py) |
| Describe the missing business requirements | [Business rules](er-audit.md) |
| Record sources, verification and learning | [Study log](study-log.md) and [Reflection 02](../Reflections/ref02.md) |

## Reproduce the legacy database and tests

From the repository root (SQLite CLI installed):

```powershell
sqlite3 Module02/legacy.db ".read Module02/setup.sql"
sqlite3 -header -column Module02/legacy.db ".read Module02/defect-queries.sql"
uv run python Module02/contract.py
```

The `setup.sql` is rerunnable and intentionally creates an **incorrect** schema. It must not be mistaken for the repaired one. Database files (`*.db`) are ignored by Git.

## Evidence by Task

### Task A

**Study and Research**

I studied the basic concepts of ER models, entities, attributes, relationships, cardinality, and different types of keys. This helped me understand the structure of databases before starting the practical tasks.

Evidence: [Study Log](study-log.md)

### Task B

**ER Diagrams and Cardinality**

I practiced understanding and drawing different types of relationships:

- 1:1 — Machine and nameplate.
- 1:n — Machine and sensors.
- m:n — Maintenance jobs and parts.
- Entities, attributes and relationships — Maintenance jobs and technicians.

This helped me understand how different tables are connected.

Evidence: [ER Examples](er-examples.md)

### Task C

**Discussion with Another Pod**

The purpose of this task is to exchange knowledge, compare ER diagrams and discuss important findings with another pod.

Status: Not yet completed.

### Task 1

**Reconstructing the ER Model**

I analyzed the legacy maintenance database and identified its entities, attributes, intended primary keys and relationships. I also explored how cardinalities can be identified using SQL queries.

Evidence: [ER Audit](er-audit.md)

### Task 2

**Finding Data Integrity Defects**

I explored five problems in the legacy database:

- A maintenance job references a missing machine.
- Duplicate part numbers exist.
- Prices are stored as TEXT instead of numeric values.
- An installation date contains an invalid value.
- Multiple parts are stored in a single column.

This helped me understand how SQL queries can be used to identify database problems.

Evidence: [Defect Queries](defect-queries.sql) and [ER Audit](er-audit.md)

### Task 3

**Implementing a Data Contract**

I explored how Pydantic and SQLAlchemy can be used to define a corrected database structure, validate information and prevent invalid data.

Evidence: [Data Contract](contract.py)

Status: Local execution and runtime DDL output still need to be verified.

### Task 4

**EER Inheritance — Optional Task**

This task focuses on modeling inheritance and comparing different database structures.

Status: Not completed.

### Task 5

**Mermaid ER Diagrams — Optional Task**

This task focuses on exploring, comparing and converting ER diagrams using Mermaid.

Status: Not completed.

### Reflection 02

I reflected on what I learned during this module, the difficulties I faced and how I improved my understanding of database relationships and data integrity.

Evidence: [My Reflection 02](../Reflections/ref02.md)



[Course Module 2](https://github.com/iotempire/iotempire-teaching/blob/main/full-classes/hsbi-databases-10d/modules/02-data-contracts-and-legacy-schemas.md) · [Back to main portfolio](../README.md)
