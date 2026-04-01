# CLAUDE.md — Data Engineering with Databricks (English)

## Project Overview

This is a **Databricks Academy training course repository** for the *Data Engineering with Databricks* certification prep course (version 2.3.5, built Sep 13 2022). It contains 50+ interactive Databricks notebooks across 12 modules that prepare students for the Databricks Certified Associate Data Engineer exam.

- **Course code:** `dewd`
- **Course name:** `data-engineering-with-databricks`
- **Data source version:** `v02`
- **License:** Databricks, Inc. (see `LICENSE`)

---

## Repository Structure

```
/
├── 00 - Course Agenda.py              # Master course index / navigable outline
├── Version Info.py                    # Version metadata
├── README.md                          # Basic import instructions
├── LICENSE
├── .gitignore
│
├── Includes/                          # Shared setup scripts and utilities (46 files)
│   ├── _utility-methods.py            # Core utilities; defines DBAcademyHelper extensions
│   ├── _remote_files.py               # Enumeration of remote dataset files (~83KB)
│   ├── Workspace-Setup.py             # Instructor-run workspace provisioning script
│   ├── Classroom-Setup-XX.Y.py        # Per-lesson initialization (40+ files)
│   ├── Reset.py                       # Environment reset utilities
│   ├── Configure-Permissions.py       # Permission configuration
│   ├── Print-Dataset-Copyrights.py    # Dataset copyright information
│   └── setup-entities.py             # Entity setup helper
│
├── 01 - Databricks Workspace and Services/
├── 02 - Delta Lake/
├── 03 - Relational Entities on Databricks/
├── 04 - ETL with Spark SQL/
├── 05 - OPTIONAL Python for Spark SQL/
├── 06 - Incremental Data Processing/
├── 07 - Multi-Hop Architecture/
├── 08 - Delta Live Tables/
├── 09 - Task Orchestration with Jobs/
├── 10 - Running a DBSQL Query/
├── 11 - Managing Permissions/
├── 12 - Productionalizing Dashboards and Queries in DBSQL/
│
└── Solutions/                         # Mirror of all modules with complete solutions
```

---

## Notebook Conventions

### File Format

Notebooks are stored as plain-text Databricks source files — **not** `.ipynb` files.

- **Python notebooks:** `.py` extension, begin with `# Databricks notebook source`
- **SQL notebooks:** `.sql` extension, begin with `-- Databricks notebook source`

### Cell Delimiters

```python
# COMMAND ----------       # Python notebooks: separates cells
-- COMMAND ----------      # SQL notebooks: separates cells
```

### Magic Commands

```python
# MAGIC %md               # Markdown cell
# MAGIC %md-sandbox       # Markdown with HTML rendering
# MAGIC %run ./path       # Include another notebook
# MAGIC %pip install ...  # Install packages
# MAGIC %python           # Python cell inside SQL notebook
# MAGIC %sql              # SQL cell inside Python notebook
```

In SQL notebooks, magic command lines use `-- MAGIC` prefix.

### Internationalization

All user-facing markdown cells include an i18n marker for translation tooling:

```python
# MAGIC %md <i18n value="uuid-here"/>
# MAGIC
# MAGIC # Heading
```

Do not remove or alter these `<i18n value="..."/>` markers.

---

## Notebook Naming Conventions

| Pattern | Meaning |
|---------|---------|
| `DE X.Y - Topic Name` | Regular lesson notebook |
| `DE X.YL - Topic Name Lab` | Lab exercise notebook |
| `DE X.2A`, `DE X.2B` | Sequential variations within a lesson |
| Files ending in `Lab` | Student hands-on exercises (incomplete by design) |
| `Solutions/` prefix | Complete reference implementations |

Module numbers (01–12) correspond to the two-day course schedule.

---

## Setup Pattern

Every lesson notebook starts with a `%run` to its corresponding setup script:

```python
# MAGIC %run ../Includes/Classroom-Setup-02.1
```

This initializes `DA` (a `DBAcademyHelper` instance) providing:

- `DA.paths.datasets` — path to course datasets on cloud storage
- `DA.paths.working_dir` — student-specific working directory
- `DA.paths.checkpoints` — streaming checkpoint directories
- `DA.username` / `DA.db_name` — student-scoped identifiers

Never hard-code paths — always use `DA.paths.*` references.

---

## External Dependencies

Installed via `%pip install` at the top of `Includes/_utility-methods.py`:

```
git+https://github.com/databricks-academy/dbacademy-gems@e8183eed9481624f25b34436810cf6666b4438c0
git+https://github.com/databricks-academy/dbacademy-rest@bc48bdb21810c4fd69d27154bfff2076cc4d02cc
git+https://github.com/databricks-academy/dbacademy-helper@e0e819d661e6bf972c6fb1872c1ae1a7d2a74b23
```

These are pinned to specific git commits. Do not change the pinned hashes without testing.

---

## Key Technologies

- **Apache Spark / PySpark** — distributed data processing
- **Delta Lake** — ACID table format (default for all tables in course)
- **Delta Live Tables (DLT)** — declarative pipeline framework
- **Databricks SQL (DBSQL)** — SQL analytics and dashboards
- **Auto Loader / Cloud Files** — incremental file ingestion
- **Databricks Jobs** — workflow orchestration
- **Unity Catalog** — (referenced in course objectives)

---

## Code Conventions

### Python / PySpark

- `spark` — SparkSession (injected by Databricks runtime, never instantiated manually)
- `dbutils` — Databricks utilities for file system, widgets, secrets
- `DA` — DBAcademyHelper instance from setup scripts
- Use `DA.paths.*` for all file paths; never hard-code `/FileStore/` or `/tmp/` paths
- Streaming checkpoints go in `DA.paths.checkpoints`

### SQL

- Default table format is **Delta** — no need to specify `USING DELTA`
- Use `CREATE OR REPLACE TABLE` and `CREATE OR REFRESH STREAMING LIVE TABLE` patterns
- Multi-hop (medallion) architecture: bronze → silver → gold layers
- DLT pipeline SQL syntax:
  ```sql
  CREATE OR REFRESH STREAMING LIVE TABLE table_name
  COMMENT "description"
  AS SELECT ...
  FROM cloud_files("path", "json", map("schema", "col1 type, col2 type"))
  ```

### Auto Loader

```python
spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.schemaLocation", checkpoint_path)
    .load(source_path)
```

---

## Course Modules

### Day 1

| Module | Topic | Key Concepts |
|--------|-------|-------------|
| 01 | Databricks Workspace & Services | Notebooks, clusters, Repos |
| 02 | Delta Lake | ACID transactions, time travel, OPTIMIZE, VACUUM |
| 03 | Relational Entities | Databases, tables, views, managed vs external |
| 04 | ETL with Spark SQL | CTEs, higher-order functions, UDFs |
| 05 | Python for Spark SQL (optional) | Python UDFs, pandas UDFs |
| 06 | Incremental Data Processing | Structured Streaming, Auto Loader |

### Day 2

| Module | Topic | Key Concepts |
|--------|-------|-------------|
| 07 | Multi-Hop Architecture | Bronze/silver/gold pattern |
| 08 | Delta Live Tables | DLT pipelines, expectations, CDC |
| 09 | Task Orchestration | Jobs UI, multi-task jobs, repair runs |
| 10 | DBSQL Queries | Query editor, dashboards |
| 11 | Managing Permissions | Table ACLs, data governance |
| 12 | Productionalizing DBSQL | Scheduled dashboards, capstone |

---

## Solutions Directory

`Solutions/` mirrors the entire course structure with fully completed notebooks. When modifying a lesson notebook, the corresponding solution in `Solutions/` should be updated to match (except the lab-specific incomplete sections which should remain complete in Solutions).

---

## What to Avoid

- **Do not modify `Includes/_remote_files.py`** — auto-generated; lists dataset files on remote storage
- **Do not change pinned dependency commits** in `_utility-methods.py` without testing
- **Do not remove `<i18n value="..."/>` markers** — used by translation tooling
- **Do not hard-code file paths** — always use `DA.paths.*`
- **Do not alter `%run` setup calls** at notebook tops — required for environment initialization
- **Do not add CI/CD or test infrastructure** — course runs in instructor-managed Databricks workspaces; there is no local test runner

---

## Development Workflow

This repository is intended to be imported into a Databricks workspace via **Databricks Repos** (Git integration). Notebooks are edited in the Databricks UI and changes synced back to git, or edited locally and pushed.

1. Import repo into Databricks workspace via Repos
2. Run `Includes/Workspace-Setup.py` as instructor to provision environment
3. Students run notebooks sequentially within each module
4. Each notebook runs `%run ../Includes/Classroom-Setup-XX.Y` first to initialize `DA`
5. Lab notebooks (`*L` suffix) have intentional gaps for student completion
6. Solutions are in `Solutions/` for reference

---

## Git Branch

Active development branch: `claude/add-claude-documentation-4wKp0`
