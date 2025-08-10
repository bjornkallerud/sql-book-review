# SQL for Data Analytics — Notes & Exercises

**[SQL for Data Analysis: Advanced Techniques for Transforming Data into Insights](https://www.amazon.com/SQL-Data-Analysis-Advanced-Techniques-Transforming/dp/1492088781)**  
by **Cathy Tanimura** — O’Reilly Media, 2021

This repository contains my personal notes and code exercises from the book.  
It is designed as a quick reference and practical guide while I work through each chapter.

---

## 📚 Chapters

<details>
<summary><strong>Chapter 1 — SQL Basics & Database Concepts</strong></summary>

### Data Query Language (DQL)
- **Purpose:** Retrieve data from databases.
- **Common Commands:**
  - `SELECT` – Retrieve specific columns or all (`*`) from a table.
  - `WHERE` – Filter results based on conditions.
  - `ORDER BY` – Sort results.
  - `GROUP BY` – Group rows.
  - `HAVING` – Filter grouped rows.
  - `LIMIT` / `OFFSET` – Limit number of results.

### Data Definition Language (DDL)
- **Purpose:** Define and modify database structure.
- **Common Commands:**
  - `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`, `TRUNCATE TABLE`
  - `CREATE INDEX`, `DROP INDEX`

### Data Manipulation Language (DML)
- **Purpose:** Manage data within tables.
- **Common Commands:**
  - `INSERT INTO`, `UPDATE`, `DELETE FROM`, `MERGE`

### Data Control Language (DCL)
- **Purpose:** Manage permissions and user rights.
- **Common Commands:**
  - `GRANT`, `REVOKE`, `DENY`

### Transaction Control (TCL)
- **Purpose:** Manage transaction flow and integrity.
- **Common Commands:**
  - `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET TRANSACTION`

### Row-Store Databases
- **Definition:** Transactional databases designed for efficient `INSERT`, `UPDATE`, and `DELETE` operations.
- **Normalization:** Often structured in **Third Normal Form (3NF)** to reduce redundancy and improve consistency.
- **Primary Key:** Unique identifier for each record.
- **Foreign Key:** Enforces referential integrity by linking to a primary key in another table.
- **Indexes:** Speed up data access; improve read performance with some write cost overhead.

### Column-Store Databases
- **Definition:** Store data by column rather than row.
- **Use Case:** Ideal for analytical workloads that scan large datasets but access few columns.
- **Performance:**
  - Superior compression (similar to techniques in Apache Arrow).
  - Updates and deletes are costly.
  - Considered the **gold standard for fast analytic querying**.

### Other Database Types
- **NoSQL:** Key-value (Redis), document (MongoDB), graph (Neo4j).
- **Hadoop Ecosystem:** Distributed big data processing (HDFS, Hive, Spark).

</details>

<details>
<summary><strong>Chapter 2 — Placeholder</strong></summary>
Work in progress...
</details>

<details>
<summary><strong>Chapter 3 — Placeholder</strong></summary>
Work in progress...
</details>

<details>
<summary><strong>Chapter 4 — Placeholder</strong></summary>
Work in progress...
</details>

<details>
<summary><strong>Chapter 5 — Placeholder</strong></summary>
Work in progress...
</details>

<details>
<summary><strong>Chapter 6 — Placeholder</strong></summary>
Work in progress...
</details>

<details>
<summary><strong>Chapter 7 — Placeholder</strong></summary>
Work in progress...
</details>

<details>
<summary><strong>Chapter 8 — Placeholder</strong></summary>
Work in progress...
</details>

<details>
<summary><strong>Chapter 9 — Placeholder</strong></summary>
Work in progress...
</details>
