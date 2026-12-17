# Week 02 – PySpark and Databricks Fundamentals

## Overview

This assignment is part of the **Celebal Technologies CLE Data Engineering Training**. It covers the Databricks platform, Unity Catalog and PySpark basics, ending with a Bronze-layer Delta table built from raw files.

## Contents

| File | Description |
| :--- | :--- |
| `PySpark_Databricks_Assignment_Report.pdf` | Answers to Q1 to Q8 with code, explanations and screenshots |
| `key_learning_week_02.pdf` | Week 2 learning report: topics, key learnings, practical work and resources |
| `Notebooks/01_Bronze.ipynb` | Databricks notebook with the code for Q2 and Q4 to Q8 |

## Topics Covered

### Section A – Databricks Platform
- Workspace, Compute, Catalog and Notebooks in Databricks Free Edition
- Unity Catalog three-level namespace (`catalog.schema.object`)
- Creating the schema `workspace.assignment` and the volume `raw_files`
- Tables vs volumes, with a use case for each
- SparkContext vs SparkSession and checking the Spark version

### Section B – PySpark and Bronze Layer
- Uploading `orders.csv` and `customers.json` to a volume
- Listing and previewing files with `dbutils.fs.ls()` and `dbutils.fs.head()`
- Reading CSV with `inferSchema` and with an explicit `StructType` schema
- Comparing the two schemas column by column
- `display()`, `printSchema()`, `count()`, `select()` and `filter()`
- Adding `_source_file` and `_ingested_at` metadata columns
- Saving a Delta table and testing the append, overwrite, ignore and error write modes

## Objects Created

| Object | Name |
| :--- | :--- |
| Schema | `workspace.assignment` |
| Volume | `/Volumes/workspace/assignment/raw_files` |
| Bronze Delta table | `workspace.assignment.orders_bronze` |

## Repository Structure

```text
Assignment_02/
│
├── Notebooks/
│   ├── 01_Bronze.ipynb
│   └── readme.md
│
├── PySpark_Databricks_Assignment_Report.pdf
├── key_learning_week_02.pdf
└── readme.md
```

## Learning Outcome

Learned to work inside Databricks: organizing data with Unity Catalog, reading raw files with a controlled schema, using basic DataFrame operations and landing traceable data in a Bronze Delta table.

---

**Training:** Celebal Technologies – CLE Data Engineering Training  
**Assignment:** Week 02 – PySpark and Databricks Fundamentals
