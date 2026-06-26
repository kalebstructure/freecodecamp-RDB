# Celestial Bodies Database

This repository contains my submission for the **Build a Celestial Bodies Database** project, which is part of the freeCodeCamp Relational Database Certification course.

## Project Overview
The goal of this project was to design and populate a relational database containing information about the universe using PostgreSQL.

### Database Structure
The database consists of 5 related tables:
* `galaxy`
* `star`
* `planet`
* `moon`
* `space_mission` (Custom fifth table)

### Features & Constraints Applied
* **Primary Keys:** Automatically incrementing using `SERIAL` (`table_name_id`).
* **Foreign Keys:** Correctly established connections (`galaxy_id`, `star_id`, `planet_id`) enforcing data integrity.
* **Data Types Used:** `VARCHAR`, `INT`, `NUMERIC`, `TEXT`, and `BOOLEAN`.
* **Constraints:** Strict utilization of `NOT NULL` and `UNIQUE` fields.

## How to Rebuild the Database
If you have PostgreSQL installed, you can rebuild this database by running:
```bash
psql -U postgres < universe.sql
