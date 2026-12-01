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

## How to Make It (Step by Step)
1. Create `Theory/Assignment 2/` with `products_jsonb.sql` and `590013479_assignment2.md`.
2. In `products_jsonb.sql`, define the `products` table with relational columns (`id`, `name`, `category`, `price`) plus an `attributes JSONB` column.
3. Insert sample records for `book`, `laptop`, and `accessory` categories with category-specific JSON objects in `attributes`.
4. Write queries using `->>` (with `::int` / `::boolean` casts), containment (`@>`), in-place JSONB merge updates (`||`), and a GIN index (`CREATE INDEX idx_products_attributes ON products USING GIN (attributes)`).
5. Document conceptual answers, query outputs, `EXPLAIN ANALYZE` comparisons, and equivalent MongoDB queries in `590013479_assignment2.md`.

## How to Do / Run It (Step by Step)
1. Ensure PostgreSQL is running and create or connect to a practice database:
   ```bash
   createdb jsonb_assignment
   psql -d jsonb_assignment -f "Theory/Assignment 2/products_jsonb.sql"
   ```
2. Inspect the query outputs and `EXPLAIN ANALYZE` execution plans printed by `psql`.
3. Optionally test the equivalent MongoDB queries listed in `590013479_assignment2.md` using `mongosh`.

