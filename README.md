# Company Database Queries

SQL queries written against a company schema with `Employee`, `Departments` and `Project` tables.

## What the queries do

- Full table and column projections
- A computed full name, and an annual commission column (12 × salary × 10%)
- Salary thresholds, monthly and annual (`Salary >= 1000`, `Salary * 12 >= 10000`)
- Filtering by sex
- Department lookup by manager SSN
- Projects that belong to a given department

## Files

- `company-db-queries.sql` — the queries

## Notes

The tables and their data are not in this repo; the queries are written against the standard company database schema used in the course exercise.
