# Assignment 2: PostgreSQL as SQL + NoSQL: Working with JSONB

**Course:** Backend Development  
**Author:** Kapil Bansal  
**SAP ID:** 590013479

## Overview

This assignment demonstrates how PostgreSQL combines traditional typed relational columns with flexible document-style `jsonb` storage in the same table, and compares `jsonb` queries and indexing against MongoDB.

## Contents

1. **[products_jsonb.sql](products_jsonb.sql)** — PostgreSQL script covering:
   - Hybrid `products` table schema with `attributes JSONB`
   - Sample product inserts across `book`, `laptop`, and `accessory` categories
   - Attribute extraction and filtering (`->>` with type casting)
   - Containment queries (`@>`)
   - In-place JSONB updates (`||`)
   - GIN indexing (`CREATE INDEX ... USING GIN`) and `EXPLAIN ANALYZE` queries
2. **[590013479_assignment2.md](590013479_assignment2.md)** — Complete written responses, PostgreSQL queries, MongoDB comparison, and analysis.

## Core JSONB Example

```sql
CREATE TABLE products (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    category VARCHAR(50) NOT NULL,
    price NUMERIC(10,2) NOT NULL,
    attributes JSONB
);

SELECT name, attributes ->> 'cpu' AS cpu
FROM products
WHERE category = 'laptop'
  AND (attributes ->> 'ram_gb')::int >= 16;
```
