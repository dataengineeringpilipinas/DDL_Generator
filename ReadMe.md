I am just fucking sick of creating scripts based on the dialect. So here's a generator. Feel free to test and send me a
message for feedback :)

A standalone Python Tkinter application that lets you **upload a CSV**, choose an SQL dialect, and generate SQL scripts:

- **CREATE TABLE**
- **INSERT** (with row limit)
- **DELETE** (with optional WHERE)
- **TRUNCATE**
- **DROP TABLE**

Supports **PostgreSQL**, **MySQL/MariaDB**, **Snowflake**, **BigQuery**, and **SQL Server**.

---

## Features

### 📂 CSV Upload
- Browse and select your CSV file directly from the GUI.
- Supports auto or manual delimiter selection (Comma, Semicolon, Tab, Pipe).
- Choose encoding (Auto, UTF-8, UTF-8-SIG, Latin-1).
- Option to toggle header row detection.
- This is initially tested to support CSV files, feel free to use files using pipe delimiter

### 🛠 SQL Output Options
- **CREATE TABLE** — auto-infers column types from data:
  - Detects integers, floats, timestamps, booleans.
  - Auto-sizes VARCHAR columns to 50, 100, 255, 500, or 1000 characters (or unbounded types).
- **INSERT** — generates multi-row INSERT statements with configurable row limit.
- **DELETE** — includes a WHERE clause or template to prevent accidental full deletes.
- **TRUNCATE** — uses TRUNCATE TABLE (or DELETE FROM … WHERE TRUE for BigQuery).
- **DROP TABLE** — safely removes a table.

### 💾 Saving Options
- **Save .sql…** — Save the current generated SQL to a chosen file.
- **Choose Output Folder… + Save All Variants** — Generates and saves all script types in one folder.
- **Copy CSV to folder** — Optional: copies the uploaded CSV into the same folder for reference.

---

## Installation

1. Ensure Python 3.7+ is installed.
2. No external dependencies required (uses built-in Tkinter and csv modules).

---

## Usage

1. Download the script:

