# PostgreSQL Operation and Scalability Labs

Reproducing PostgreSQL Write Amplification, HOT Updates & Zero-Downtime PK Migrations.

This hands-on lab covers two Postgres scalability scenarios you can run end-to-end in `psql`:
1. **Lab 1: HOT (Heap-only Tuples) Updates & Write Amplification** — single-row vs. bulk updates, using `fillfactor` and packing pages to 100%.
2. **Lab 2: Zero-Downtime Primary Key Migration** — avoiding `ACCESS EXCLUSIVE` table rewrite error at 2.14 billion rows.

---

# Lab 1: HOT Updates & Write Amplification

## 1. Set up the Lab Table

Spin up a table with 5 indexes (`status` is **not** indexed yet) and `fillfactor = 80` so each 8 KB page keeps 20% free headroom for HOT updates.

```sql
DROP TABLE IF EXISTS orders_lab;
CREATE TABLE orders_lab (
    id          bigserial PRIMARY KEY,
    user_id     bigint NOT NULL,
    region      text NOT NULL,
    total_cents int NOT NULL,
    created_at  timestamptz NOT NULL,
    status      text NOT NULL,
    notes       text NOT NULL
) WITH (fillfactor = 80);

CREATE INDEX idx_lab_user    ON orders_lab (user_id);
CREATE INDEX idx_lab_region  ON orders_lab (region);
CREATE INDEX idx_lab_total   ON orders_lab (total_cents);
CREATE INDEX idx_lab_created ON orders_lab (created_at);

INSERT INTO orders_lab (user_id, region, total_cents, created_at, status, notes)
SELECT g % 1000, 'au-vic', floor(random() * 5000 + 1)::int, now(), 'new', repeat('x', 100)
FROM generate_series(1, 50000) g;
```

By default, Postgres on disk page size is 8KB. You can verify by running:

```sql
SHOW block_size;
```

---

## 2. Experiment A: Single-Row HOT Update (`status` unindexed)

Run a `CHECKPOINT` to reset the Full-Page Write window, then update one row.

```sql
CHECKPOINT;

EXPLAIN (ANALYZE, BUFFERS, WAL)
UPDATE orders_lab SET status = 'paid' WHERE id = 25000;
```

**Actual output:**
```text
 Update on orders_lab  (cost=0.29..8.31 rows=0 width=0) (actual time=0.056..0.056 rows=0.00 loops=1)
   Buffers: shared hit=8 dirtied=1
   WAL: records=2 fpi=1 bytes=6628 fpi bytes=6504
   ->  Index Scan using orders_lab_pkey on orders_lab  (cost=0.29..8.31 rows=1 width=38) (actual time=0.031..0.031 rows=1.00 loops=1)
         Index Cond: (id = 25000)
         Index Searches: 1
         Buffers: shared hit=6 dirtied=1
         WAL: records=1 fpi=1 bytes=6553 fpi bytes=6504
```

**What the result shows:**
* **Only 1 page dirtied (`dirtied=1`):** Just the 8 KB heap page holding `id = 25000`. All 5 index pages stayed untouched.
* **Why `fpi=1` (`6,504` bytes):** The first time any page is modified after a `CHECKPOINT`, Postgres writes a compressed Full-Page Image (FPI) to WAL to protect against half-written torn pages on crash. The actual update delta is only ~75 bytes (`6,628 - 6,553`).
* *(Note: If you run `ANALYZE` before `CHECKPOINT`, `dirtied` becomes `2` and `fpi` becomes `2` (~14.9 KB) because Postgres also dirties the Visibility Map (`_vm`) page to clear the `all_visible` bit.)*

---

## 3. Experiment B: Add 1 Index on `status` -> HOT Breaks

Now index `status`, checkpoint again, and run the exact same single-row update.

```sql
CREATE INDEX idx_lab_status ON orders_lab (status);
CHECKPOINT;

EXPLAIN (ANALYZE, BUFFERS, WAL)
UPDATE orders_lab SET status = 'shipped' WHERE id = 25000;
```

**Actual output:**
```text
 Update on orders_lab  (cost=0.29..8.31 rows=0 width=0) (actual time=0.182..0.183 rows=0.00 loops=1)
   Buffers: shared hit=17 read=2 dirtied=7
   WAL: records=8 fpi=7 bytes=47683 fpi bytes=47232
```

**What this proves:**
* **7 pages dirtied (`dirtied=7`):** 1 heap page + 6 indexes (`orders_lab_pkey` + 5 secondary indexes). Even though the other 4 indexed columns didn't change, the row moved to a new physical `ctid` slot (`(694,37)`), so every index needed a new pointer.
* **~7.2x WAL jump:** `6,628 bytes` jumped to **`47,683 bytes` (~47.7 KB)** just to update a 7-character string.

Drop `idx_lab_status` before moving to Experiment C:
```sql
DROP INDEX idx_lab_status;
```

---

## 4. Experiment C: Bulk Updates, Understand `fillfactor`

> **Lab Gotcha on Stats Timing:** Postgres buffers `pg_stat_user_tables` counters in backend memory and flushes them when returning to the `postgres=#` prompt. Always run the `UPDATE` first, let the prompt return, and run the `SELECT` as a separate command.

### Step C1: Update 5,000 consecutive rows (all rows on the same pages)
```sql
SELECT pg_stat_reset_single_table_counters('orders_lab'::regclass);
UPDATE orders_lab SET status = 'archived' WHERE id BETWEEN 45001 AND 50000;
```
*(Wait for `postgres=#`, then check stats:)*
```sql
SELECT n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS hot_pct
FROM pg_stat_user_tables WHERE relname = 'orders_lab';
```

**Expected output:**
```text
 n_tup_upd | n_tup_hot_upd | hot_pct
-----------+---------------+---------
      5000 |          1251 |    25.0
```

**Check the physical page layout:**
```sql
SELECT (ctid::text::point)[0]::int AS page_no,
       min(id), max(id), count(*)
FROM orders_lab
WHERE id BETWEEN 5001 AND 15000
GROUP BY 1
ORDER BY 1
LIMIT 5;
```

**Expected output:**
```text
 page_no | min  | max  | count
---------+------+------+-------
     138 | 5001 | 5004 |     4
     139 | 5005 | 5040 |    36
     140 | 5041 | 5076 |    36
     141 | 5077 | 5112 |    36
     142 | 5113 | 5148 |    36
```

**Understand how `fillfactor` affects the performance:**

More details in [PostgreSQL Pay Layout docs](https://www.postgresql.org/docs/current/storage-page-layout.html)

* Each row in `orders_lab` columns size + 24-byte header + 4-byte line pointer is **~176 bytes**.
* With `fillfactor = 80`, Postgres packs **36 rows per 8 KB page** (`36 × 176 = 6,336 bytes`, ~78% of 8,192 bytes).
* That leaves **`1,832 bytes`** of free headroom per page (`8,192 - 24 page header - 6,336`).
* Inside a single `UPDATE` transaction, all 36 old tuple versions must stay alive simultaneously until commit—Postgres cannot prune them mid-statement.
* Only **9 new ~176-byte versions** fit into the `1,832-byte` available space (`floor(1,832 / 176) = 9`).
* `9 HOT rows / 36 rows per page = 25.0% HOT` (`1,251 / 5,000`). The remaining 27 rows per page had to spill onto new pages (75% non-HOT).

### Step C2: Update 1 Row Per Physical Page -> 100% HOT

Because the initial `INSERT` loaded fixed-width rows sequentially into an empty table, every 8 KB page holds a contiguous block of 36 IDs (`1..36` on page 0, `37..72` on page 1, `5005..5040` on page 139, etc.). Picking every 36th row (`id % 36 = 1`)—or filtering by the physical tuple slot on each page—selects **exactly 1 row per 8 KB page**.

First, verify in `psql` that `id % 36 = 1` touches 1,389 rows across 1,389 distinct pages (zero pages hit twice):

```sql
SELECT count(*) AS rows_selected,
       count(DISTINCT (ctid::text::point)[0]::int) AS distinct_pages
FROM orders_lab
WHERE id % 36 = 1;
```

**Output:**
```text
 rows_selected | distinct_pages
---------------+----------------
          1389 |           1389
```

Now run the `UPDATE` across those 1,389 distinct pages in a single transaction. Since each page only needs to fit **1** new tuple into its 20% `fillfactor` headroom (which holds up to 9), every single update stays HOT:

```sql
SELECT pg_stat_reset_single_table_counters('orders_lab'::regclass);
UPDATE orders_lab SET status = 'one_per_page' WHERE id % 36 = 1;
```
*(Wait for `postgres=#`, then check stats:)*
```sql
SELECT n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS hot_pct
FROM pg_stat_user_tables WHERE relname = 'orders_lab';
```

**Expected output:**
```text
 n_tup_upd | n_tup_hot_upd | hot_pct
-----------+---------------+---------
      1389 |          1389 |   100.0
```

### Step C3: Set `fillfactor = 100` + `VACUUM FULL` -> HOT Drops Back to ~0%

What is `fillfactor`? It is the percentage (from `10` to `100`, default **`100`** for tables) of each 8 KB page that Postgres fills during `INSERT`, `COPY`, and table rewrites (`VACUUM FULL` / `CLUSTER`).
* At the default **`fillfactor = 100`**, Postgres packs every 8 KB page completely tight with new inserts, leaving **0 bytes of reserved free space** for future updates.
* Because a HOT update **must** place the new tuple version on the **exact same 8 KB page** as the old version, a 100%-packed page leaves nowhere for the updated row to go—forcing it to spill onto a different page and update every index, even when `status` is completely unindexed.
* *(Note: `ALTER TABLE ... SET (fillfactor = ...)` only applies to **new** pages or a table rebuild; existing pages don't repack until `VACUUM FULL` or `pg_repack` runs.)*

Run this to pack every page to 100% and repeat the exact `id % 36 = 1` update from Step C2:

```sql
ALTER TABLE orders_lab SET (fillfactor = 100);
VACUUM FULL orders_lab; -- Rebuilds the table, packing 46 rows per 8 KB page (0 headroom)

SELECT pg_stat_reset_single_table_counters('orders_lab'::regclass);
UPDATE orders_lab SET status = 'packed_page' WHERE id % 36 = 1;
```
*(Wait for `postgres=#`, then check stats:)*
```sql
SELECT n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS hot_pct
FROM pg_stat_user_tables WHERE relname = 'orders_lab';
```

**Expected output:**
```text
 n_tup_upd | n_tup_hot_upd | hot_pct
-----------+---------------+---------
      1389 |             0 |     0.0
```
*(You may see `1` or `2` HOT updates if a row happens to be on the very last partially-filled page, giving `0.0%`–`0.1%`.)*

**What this proves:** HOT updates require **both** conditions at the same time:
1. **No indexed columns modified**, **AND**
2. **Enough free space on the same 8 KB page** (`fillfactor < 100` + timely `autovacuum`).

---

## Lab 1 Summary Cheat Sheet

| Scenario                                                         | Pages Dirtied (1 Row)    | Post-Checkpoint WAL   | Bulk HOT % | Why                                                                                     |
|:-----------------------------------------------------------------|:-------------------------|:----------------------|:-----------|:----------------------------------------------------------------------------------------|
| **Unindexed column, `fillfactor = 80`, 1 row/page (OLTP)**       | `1` (heap only)          | `6,628 B` (~6.6 KB)   | **100.0%** | Fits in 20% headroom; old versions pruned on the fly.                                   |
| **Unindexed column, `fillfactor = 80`, all rows on page (Bulk)** | `1` (heap only)          | —                     | **25.0%**  | All 36 old tuples stay alive during statement; only 9 fit in headroom (`9 / 36 = 25%`). |
| **Unindexed column, `fillfactor = 100` (Packed pages)**          | `6` (1 heap + 5 indexes) | —                     | **0.0%**   | Zero free space on the 8 KB page; new tuple spills to another page.                     |
| **Indexed column (`idx_lab_status`)**                            | `7` (1 heap + 6 indexes) | `47,683 B` (~47.7 KB) | **0.0%**   | Tuple `ctid` changes, forcing every index on the table to append a new entry.           |

---
---

# Lab 2: Zero-Downtime `int` (`int4`) → `bigint` (`int8`) Primary Key Migration

## Naive `ALTER COLUMN TYPE bigint` Causes an Outage

A signed 32-bit `integer` (`serial` / `int4`) maxes out at **`2,147,483,647`** (~2.14 billion). Once the sequence hits the limit, every `INSERT` fails with `ERROR: nextval: reached maximum value of sequence`.

If you run the naive fix on a 500 GB production table:
```sql
-- DO NOT RUN THIS IN PRODUCTION ON LARGE TABLES:
ALTER TABLE legacy_orders ALTER COLUMN id TYPE bigint;
```
Postgres grabs an **`ACCESS EXCLUSIVE` lock** (blocking **all reads and writes**) while it physically rewrites every 8 KB heap page and rebuilds every index from scratch—taking hours of downtime.

## Zero-Downtime Approach (Expand -> Dual-Write -> Backfill -> Swap)

Instead of rewriting the table in place, you add a nullable `bigint` column, dual write to the new column, backfill in small batches the new column, build indexes `CONCURRENTLY`, and swap columns inside a sub-millisecond transaction.

### Step 1: Set up a Legacy `int` (`serial`) Table
```sql
DROP TABLE IF EXISTS legacy_orders;
CREATE TABLE legacy_orders (
    id         serial PRIMARY KEY, -- int4! Max 2,147,483,647
    user_id    int NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now()
);

INSERT INTO legacy_orders (user_id)
SELECT g % 500 FROM generate_series(1, 20000) g;
```

### Step 2: Expand — Add `id_new bigint` & Dual-Write
Adding a nullable column without a default is a **metadata-only catalog change** (instantaneous). The trigger keeps `id_new` populated for all incoming `INSERT`s and `UPDATE`s.

```sql
-- 1. Metadata-only column addition (instant)
ALTER TABLE legacy_orders ADD COLUMN id_new bigint;

-- 2. Insert to new id column
BEGIN;
WITH next_id AS (
    SELECT nextval('legacy_orders_id_seq') AS val
)
INSERT INTO legacy_orders (id, id_new, user_id)
SELECT val, val, 999 FROM next_id;
COMMIT;
```

### Step 3: Backfill Historical Rows in Small Batches
Update existing rows in small chunks (e.g., 5,000–50,000 rows per transaction) so you never hold long row locks or flood WAL/replication lag.

```sql
-- Run in batches until 0 rows are updated
UPDATE legacy_orders
SET id_new = id
WHERE id IN (
    SELECT id FROM legacy_orders WHERE id_new IS NULL LIMIT 5000
);
-- (Repeat until UPDATE 0; in production, loop this from a script with a short sleep)
```

Verify zero `NULL`s remain:
```sql
SELECT count(*) FROM legacy_orders WHERE id_new IS NULL; -- Must be 0
```

### Step 4: Build New `UNIQUE` Index & `NOT NULL` Constraint Online
* `CREATE UNIQUE INDEX CONCURRENTLY` builds the new `bigint` index without blocking reads or writes.
* Adding a `CHECK (id_new IS NOT NULL) NOT VALID` constraint and validating it later avoids an `ACCESS EXCLUSIVE` full-table scan lock during the swap.

```sql
-- 1. Build unique index without blocking writes (cannot run inside a BEGIN block)
CREATE UNIQUE INDEX CONCURRENTLY idx_legacy_orders_id_new_pk
ON legacy_orders (id_new);

-- 2. Add NOT NULL check without scanning the whole table under a heavy lock
ALTER TABLE legacy_orders
ADD CONSTRAINT chk_legacy_orders_id_new_not_null
CHECK (id_new IS NOT NULL) NOT VALID;

-- 3. Validate the constraint using a lightweight SHARE UPDATE EXCLUSIVE lock
ALTER TABLE legacy_orders
VALIDATE CONSTRAINT chk_legacy_orders_id_new_not_null;
```

If you're using Postgres 19 you don't need to add constraint:

```sql
-- 1. Build unique index without blocking writes
CREATE UNIQUE INDEX CONCURRENTLY idx_legacy_orders_id_new_pk
ON legacy_orders (id_new);

-- 2. Add native NOT NULL constraint without scanning existing rows (brief metadata lock)
ALTER TABLE legacy_orders
ADD CONSTRAINT legacy_orders_id_new_not_null
NOT NULL id_new NOT VALID;

-- 3. Validate existing rows online under a lightweight SHARE UPDATE EXCLUSIVE lock
ALTER TABLE legacy_orders
VALIDATE CONSTRAINT legacy_orders_id_new_not_null;
```

### Step 5: Atomic Swap (Sub-Millisecond Lock)
Now that `id_new` is 100% populated, validated `NOT NULL`, and using the `UNIQUE` index, swap the sequence ownership, primary key, and column names in one fast transaction:

```sql
BEGIN;

-- Prevent a slow query from queuing behind our brief ACCESS EXCLUSIVE lock
SET LOCAL lock_timeout = '2s';

-- 1. Upgrade sequence to bigint so it can pass 2.14 billion
ALTER SEQUENCE legacy_orders_id_seq AS bigint;

-- 2. Move default & sequence ownership to id_new
ALTER TABLE legacy_orders ALTER COLUMN id DROP DEFAULT;
ALTER TABLE legacy_orders ALTER COLUMN id_new SET DEFAULT nextval('legacy_orders_id_seq');
ALTER SEQUENCE legacy_orders_id_seq OWNED BY legacy_orders.id_new;

-- 3. Drop old PK and promote pre-built unique index to PK (instant!)
ALTER TABLE legacy_orders DROP CONSTRAINT legacy_orders_pkey;
ALTER TABLE legacy_orders ADD CONSTRAINT legacy_orders_pkey PRIMARY KEY USING INDEX idx_legacy_orders_id_new_pk;

-- 4. Set formal NOT NULL (instant because Postgres sees chk_legacy_orders_id_new_not_null is already validated)
ALTER TABLE legacy_orders ALTER COLUMN id_new SET NOT NULL;
ALTER TABLE legacy_orders DROP CONSTRAINT chk_legacy_orders_id_new_not_null;

-- 5. Rename columns & remove trigger
DROP TRIGGER trg_sync_legacy_orders_id_new ON legacy_orders;
DROP FUNCTION sync_legacy_orders_id_new();
ALTER TABLE legacy_orders RENAME COLUMN id TO id_old;
ALTER TABLE legacy_orders RENAME COLUMN id_new TO id;

COMMIT;
```

### Step 6: Verify & Clean Up
Confirm `id` is now `bigint`, the sequence is `bigint` (max `9,223,372,036,854,775,807`), and new inserts work past the 32-bit limit:

```sql
\d legacy_orders

-- Test sequence past 2.14 billion
SELECT setval('legacy_orders_id_seq', 2147483648);
INSERT INTO legacy_orders (user_id) VALUES (999) RETURNING id, user_id;

-- Once verified in production, drop the old int4 column (metadata-only operation)
ALTER TABLE legacy_orders DROP COLUMN id_old;
```
