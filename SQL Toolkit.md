# SQL Toolkit

### 作用：

这是一个**SQL数据库工具包**，支持 SQLite、PostgreSQL 和 MySQL 三种数据库。

| 功能 | 说明 |
| --- | --- |
| **数据库连接** | 连接 SQLite/PostgreSQL/MySQL |
| **Schema设计** | 创建表、索引、外键、约束 |
| **查询操作** | 复杂查询、JOIN、聚合、窗口函数、CTE |
| **迁移脚本** | 创建数据库迁移脚本 |
| **性能优化** | 索引优化、EXPLAIN分析慢查询 |
| **备份恢复** | 导出/导入数据库 |

### skill.md：

```markdown
---
name: query-builder
description: Convert natural language questions into SQL queries. Activates when users ask data questions in plain English like "show me users who signed up last week" or "find orders over $100".
---

# Query Builder

Convert natural language questions into SQL queries using the database schema.

## When to Use

Activate when user asks questions like:
- "Show me all users who signed up last month"
- "Find orders greater than $100"
- "Which products have low inventory?"
- "Get the top 10 customers by total spend"

## Workflow

### 1. Understand the Schema
Before generating SQL, always check the table structure:

```
whodb_tables(connection="...") → Get available tables
whodb_columns(table="relevant_table") → Get column names and types
```

### 2. Identify Intent
Parse the natural language request:
- **Subject**: What entity? (users, orders, products)
- **Filter**: What conditions? (last month, > $100, active)
- **Aggregation**: Count, sum, average, max, min?
- **Grouping**: By what dimension?
- **Ordering**: Sort by what? Ascending/descending?
- **Limit**: How many results?

### 3. Map to Schema
- Match entities to table names
- Match attributes to column names
- Identify foreign key joins needed

### 4. Generate SQL
Build the query following SQL best practices:

```sql
SELECT columns
FROM table
[JOIN other_table ON condition]
WHERE filters
[GROUP BY columns]
[HAVING aggregate_condition]
ORDER BY column [ASC|DESC]
LIMIT n;
```

### 5. Execute and Present
```
whodb_query(query="generated SQL")
```

## Translation Patterns

| Natural Language | SQL Pattern |
|------------------|-------------|
| "last week/month/year" | `WHERE date_col >= DATE_SUB(NOW(), INTERVAL 1 WEEK)` |
| "more than X" / "greater than X" | `WHERE col > X` |
| "top N" | `ORDER BY col DESC LIMIT N` |
| "how many" | `SELECT COUNT(*)` |
| "total" / "sum of" | `SELECT SUM(col)` |
| "average" | `SELECT AVG(col)` |
| "for each" / "by" | `GROUP BY col` |
| "between X and Y" | `WHERE col BETWEEN X AND Y` |
| "contains" / "like" | `WHERE col LIKE '%term%'` |
| "starts with" | `WHERE col LIKE 'term%'` |
| "is empty" / "is null" | `WHERE col IS NULL` |
| "is not empty" | `WHERE col IS NOT NULL` |

## Date Handling by Database

### PostgreSQL
```sql
WHERE created_at >= NOW() - INTERVAL '7 days'
WHERE created_at >= DATE_TRUNC('month', CURRENT_DATE)
```

### MySQL
```sql
WHERE created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)
WHERE created_at >= DATE_FORMAT(NOW(), '%Y-%m-01')
```

### SQLite
```sql
WHERE created_at >= DATE('now', '-7 days')
WHERE created_at >= DATE('now', 'start of month')
```

## Examples

### "Show me users who signed up this month"
```sql
SELECT * FROM users
WHERE created_at >= DATE_TRUNC('month', CURRENT_DATE)
ORDER BY created_at DESC;
```

### "Find the top 5 products by sales"
```sql
SELECT p.name, SUM(oi.quantity) as total_sold
FROM products p
JOIN order_items oi ON p.id = oi.product_id
GROUP BY p.id, p.name
ORDER BY total_sold DESC
LIMIT 5;
```

### "How many orders per customer?"
```sql
SELECT customer_id, COUNT(*) as order_count
FROM orders
GROUP BY customer_id
ORDER BY order_count DESC;
```

## Safety Rules

- Always use LIMIT for exploratory queries (default: 100)
- Never generate DELETE, UPDATE, or DROP unless explicitly requested
- Warn if query might return large result sets
- Use table aliases for readability in JOINs

```

### 使用：

#### 下载：

```markdown
clawhub install sql-toolkit
```

#### 使用

##### 连接数据库：

用户发送请求：“连接本地postgresql数据库，账户名是postgres，密码是root”

![1d46d075-9ab7-4d86-ad0c-e0b569b64c6c.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jJQ3APbOXo/img/c51fd325-032b-4006-a2ea-4e2a261ed1af.png)

成功连接数据库

##### 创建数据库：

用户发送请求：

_“我想创建一个项目，需要你创建数据库表，该项目需要查询每天的电话接通率，其中有经销商名称、接通次数、拨打次数、接通率这些字段，同时我还需要区分是pc端还是移动端的数据，以及区分日期，以便我查询任意一天的数据”_

![d3293e2b-4c0b-4879-9d4d-1583ed4808ed.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jJQ3APbOXo/img/9e14ce1e-9f7f-4d5b-9303-22901f76c48d.png)

##### 修改表结构：

用户发送请求：

_“但是我的数据很多，我希望进行分库分表存储”_

![15f4fa1b-8cfd-4b2a-bc95-077ba3f7c457.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jJQ3APbOXo/img/66166612-0c28-48f3-82cf-f12a40ce7b7f.png)

##### 创建sql语句：

_“我需要你创建sql语句，为其中三个表分别添加五条数据，但先不要执行”_

![ce57f861-b2fd-416b-a887-f520b1dbd340.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jJQ3APbOXo/img/3bf453e7-0246-4be7-bb17-452f73a7b1b2.png)

##### 执行sql：

![ba6da170-e1cb-488b-a608-7477393913df.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jJQ3APbOXo/img/b60fc972-edcb-49ab-92f1-9b0230e471ac.png)

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/QvjnA3jJQ3APbOXo/img/19fc55fb-f687-4e1f-aec4-1875ecc6c226.png)

### 文件分析：

```plaintext
~/.openclaw/workspace/skills/sql-toolkit/
├── SKILL.md              # 主技能文档 (12KB)
└── _meta.json           # 元信息
```

**skill.md:**

```markdown
---
name: sql-toolkit
description: Query, design, migrate, and optimize SQL databases. Use when working with SQLite, PostgreSQL, or MySQL — schema design, writing queries, creating migrations, indexing, backup/restore, and debugging slow queries. No ORMs required.
metadata: {"clawdbot":{"emoji":"🗄️","requires":{"anyBins":["sqlite3","psql","mysql"]},"os":["linux","darwin","win32"]}}
---

# SQL Toolkit

Work with relational databases directly from the command line. Covers SQLite, PostgreSQL, and MySQL with patterns for schema design, querying, migrations, indexing, and operations.

## When to Use

- Creating or modifying database schemas
- Writing complex queries (joins, aggregations, window functions, CTEs)
- Building migration scripts
- Optimizing slow queries with indexes and EXPLAIN
- Backing up and restoring databases
- Quick data exploration with SQLite (zero setup)

## SQLite (Zero Setup)

SQLite is included with Python and available on every system. Use it for local data, prototyping, and single-file databases.

### Quick Start

```bash
# Create/open a database
sqlite3 mydb.sqlite

# Import CSV directly
sqlite3 mydb.sqlite ".mode csv" ".import data.csv mytable" "SELECT COUNT(*) FROM mytable;"

# One-liner queries
sqlite3 mydb.sqlite "SELECT * FROM users WHERE created_at > '2026-01-01' LIMIT 10;"

# Export to CSV
sqlite3 -header -csv mydb.sqlite "SELECT * FROM orders;" > orders.csv

# Interactive mode with headers and columns
sqlite3 -header -column mydb.sqlite
```

### Schema Operations

```sql
-- Create table
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    created_at TEXT DEFAULT (datetime('now')),
    updated_at TEXT DEFAULT (datetime('now'))
);

-- Create with foreign key
CREATE TABLE orders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    total REAL NOT NULL CHECK(total >= 0),
    status TEXT NOT NULL DEFAULT 'pending' CHECK(status IN ('pending','paid','shipped','cancelled')),
    created_at TEXT DEFAULT (datetime('now'))
);

-- Add column
ALTER TABLE users ADD COLUMN phone TEXT;

-- Create index
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE UNIQUE INDEX idx_users_email ON users(email);

-- View schema
.schema users
.tables
```

## PostgreSQL

### Connection

```bash
# Connect
psql -h localhost -U myuser -d mydb

# Connection string
psql "postgresql://user:pass@localhost:5432/mydb?sslmode=require"

# Run single query
psql -h localhost -U myuser -d mydb -c "SELECT NOW();"

# Run SQL file
psql -h localhost -U myuser -d mydb -f migration.sql

# List databases
psql -l
```

### Schema Design Patterns

```sql
-- Use UUIDs for distributed-friendly primary keys
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email TEXT NOT NULL,
    name TEXT NOT NULL,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'user' CHECK(role IN ('user','admin','moderator')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT users_email_unique UNIQUE(email)
);

-- Auto-update updated_at
CREATE OR REPLACE FUNCTION update_modified_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_users_modtime
    BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_modified_column();

-- Enum type (PostgreSQL-specific)
CREATE TYPE order_status AS ENUM ('pending', 'paid', 'shipped', 'delivered', 'cancelled');

CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status order_status NOT NULL DEFAULT 'pending',
    total NUMERIC(10,2) NOT NULL CHECK(total >= 0),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partial index (only index active orders — smaller, faster)
CREATE INDEX idx_orders_active ON orders(user_id, created_at)
    WHERE status NOT IN ('delivered', 'cancelled');

-- GIN index for JSONB queries
CREATE INDEX idx_orders_metadata ON orders USING GIN(metadata);
```

### JSONB Queries (PostgreSQL)

```sql
-- Store JSON
INSERT INTO orders (user_id, total, metadata)
VALUES ('...', 99.99, '{"source": "web", "coupon": "SAVE10", "items": [{"sku": "A1", "qty": 2}]}');

-- Query JSON fields
SELECT * FROM orders WHERE metadata->>'source' = 'web';
SELECT * FROM orders WHERE metadata->'items' @> '[{"sku": "A1"}]';
SELECT metadata->>'coupon' AS coupon, COUNT(*) FROM orders GROUP BY 1;

-- Update JSON field
UPDATE orders SET metadata = jsonb_set(metadata, '{source}', '"mobile"') WHERE id = '...';
```

## MySQL

### Connection

```bash
mysql -h localhost -u root -p mydb
mysql -h localhost -u root -p -e "SELECT NOW();" mydb
```

### Key Differences from PostgreSQL

```sql
-- Auto-increment (not SERIAL)
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- JSON type (MySQL 5.7+)
CREATE TABLE orders (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    metadata JSON,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Query JSON
SELECT * FROM orders WHERE JSON_EXTRACT(metadata, '$.source') = 'web';
-- Or shorthand:
SELECT * FROM orders WHERE metadata->>'$.source' = 'web';
```

## Query Patterns

### Joins

```sql
-- Inner join (only matching rows)
SELECT u.name, o.total, o.status
FROM users u
INNER JOIN orders o ON o.user_id = u.id
WHERE o.created_at > '2026-01-01';

-- Left join (all users, even without orders)
SELECT u.name, COUNT(o.id) AS order_count, COALESCE(SUM(o.total), 0) AS total_spent
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id, u.name;

-- Self-join (find users with same email domain)
SELECT a.name, b.name, SPLIT_PART(a.email, '@', 2) AS domain
FROM users a
JOIN users b ON SPLIT_PART(a.email, '@', 2) = SPLIT_PART(b.email, '@', 2)
WHERE a.id < b.id;
```

### Aggregations

```sql
-- Group by with having
SELECT status, COUNT(*) AS cnt, SUM(total) AS revenue
FROM orders
GROUP BY status
HAVING COUNT(*) > 10
ORDER BY revenue DESC;

-- Running total (window function)
SELECT date, revenue,
    SUM(revenue) OVER (ORDER BY date) AS cumulative_revenue
FROM daily_sales;

-- Rank within groups
SELECT user_id, total,
    RANK() OVER (PARTITION BY user_id ORDER BY total DESC) AS rank
FROM orders;

-- Moving average (last 7 entries)
SELECT date, revenue,
    AVG(revenue) OVER (ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS ma_7
FROM daily_sales;
```

### Common Table Expressions (CTEs)

```sql
-- Readable multi-step queries
WITH monthly_revenue AS (
    SELECT DATE_TRUNC('month', created_at) AS month,
           SUM(total) AS revenue
    FROM orders
    WHERE status = 'paid'
    GROUP BY 1
),
growth AS (
    SELECT month, revenue,
           LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
           ROUND((revenue - LAG(revenue) OVER (ORDER BY month)) /
                 NULLIF(LAG(revenue) OVER (ORDER BY month), 0) * 100, 1) AS growth_pct
    FROM monthly_revenue
)
SELECT * FROM growth ORDER BY month;

-- Recursive CTE (org chart / tree traversal)
WITH RECURSIVE org_tree AS (
    SELECT id, name, manager_id, 0 AS depth
    FROM employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.id, e.name, e.manager_id, t.depth + 1
    FROM employees e
    JOIN org_tree t ON e.manager_id = t.id
)
SELECT REPEAT('  ', depth) || name AS org_chart FROM org_tree ORDER BY depth, name;
```

## Migrations

### Manual Migration Script Pattern

```bash
#!/bin/bash
# migrate.sh - Run numbered SQL migration files
DB_URL="${1:?Usage: migrate.sh <db-url>}"
MIGRATIONS_DIR="./migrations"

# Create tracking table
psql "$DB_URL" -c "CREATE TABLE IF NOT EXISTS schema_migrations (
    version TEXT PRIMARY KEY,
    applied_at TIMESTAMPTZ DEFAULT NOW()
);"

# Run pending migrations in order
for file in $(ls "$MIGRATIONS_DIR"/*.sql | sort); do
    version=$(basename "$file" .sql)
    already=$(psql "$DB_URL" -tAc "SELECT 1 FROM schema_migrations WHERE version='$version';")
    if [ "$already" = "1" ]; then
        echo "SKIP: $version (already applied)"
        continue
    fi
    echo "APPLY: $version"
    psql "$DB_URL" -f "$file" && \
    psql "$DB_URL" -c "INSERT INTO schema_migrations (version) VALUES ('$version');" || {
        echo "FAILED: $version"
        exit 1
    }
done
echo "All migrations applied."
```

### Migration File Convention

```
migrations/
  001_create_users.sql
  002_create_orders.sql
  003_add_users_phone.sql
  004_add_orders_metadata_index.sql
```

Each file:
```sql
-- 003_add_users_phone.sql
-- Up
ALTER TABLE users ADD COLUMN phone TEXT;

-- To reverse: ALTER TABLE users DROP COLUMN phone;
```

## Query Optimization

### EXPLAIN (PostgreSQL)

```sql
-- Show query plan
EXPLAIN SELECT * FROM orders WHERE user_id = '...' AND status = 'paid';

-- Show actual execution times
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders WHERE user_id = '...' AND status = 'paid';
```

**What to look for:**
- `Seq Scan` on large tables → needs an index
- `Nested Loop` with large row counts → consider `Hash Join` (may need more `work_mem`)
- `Rows Removed by Filter` being high → index doesn't cover the filter
- Actual rows far from estimated → run `ANALYZE tablename;` to update statistics

### Index Strategy

```sql
-- Single column (most common)
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- Composite (for queries filtering on both columns)
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
-- Column ORDER matters: put equality filters first, range filters last

-- Covering index (includes data columns to avoid table lookup)
CREATE INDEX idx_orders_covering ON orders(user_id, status) INCLUDE (total, created_at);

-- Partial index (smaller, faster — only index what you query)
CREATE INDEX idx_orders_pending ON orders(user_id) WHERE status = 'pending';

-- Check unused indexes
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0 AND indexname NOT LIKE '%pkey%'
ORDER BY pg_relation_size(indexrelid) DESC;
```

### SQLite EXPLAIN

```sql
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE user_id = 5;
-- Look for: SCAN (bad) vs SEARCH USING INDEX (good)
```

## Backup & Restore

### PostgreSQL

```bash
# Full dump (custom format, compressed)
pg_dump -Fc -h localhost -U myuser mydb > backup.dump

# Restore
pg_restore -h localhost -U myuser -d mydb --clean --if-exists backup.dump

# SQL dump (portable, readable)
pg_dump -h localhost -U myuser mydb > backup.sql

# Dump specific tables
pg_dump -h localhost -U myuser -t users -t orders mydb > partial.sql

# Copy table to CSV
psql -c "\copy (SELECT * FROM users) TO 'users.csv' CSV HEADER"
```

### SQLite

```bash
# Backup (just copy the file, but use .backup for consistency)
sqlite3 mydb.sqlite ".backup backup.sqlite"

# Dump to SQL
sqlite3 mydb.sqlite .dump > backup.sql

# Restore from SQL
sqlite3 newdb.sqlite < backup.sql
```

### MySQL

```bash
# Dump
mysqldump -h localhost -u root -p mydb > backup.sql

# Restore
mysql -h localhost -u root -p mydb < backup.sql
```

## Tips

- Always use parameterized queries in application code — never concatenate user input into SQL
- Use `TIMESTAMPTZ` (not `TIMESTAMP`) in PostgreSQL for timezone-aware dates
- Set `PRAGMA journal_mode=WAL;` in SQLite for concurrent read performance
- Use `EXPLAIN` before deploying any query that runs on large tables
- PostgreSQL: `\d+ tablename` shows columns, indexes, and size. `\di+` lists all indexes with sizes
- For quick data exploration, import any CSV into SQLite: `sqlite3 :memory: ".mode csv" ".import file.csv t" "SELECT ..."`

```

#### 简介与适用场景 (Lines 7-19)

*   功能 ：说明技能用途和何时使用。
    
*   实现 ：列出了模式设计、复杂查询、迁移、优化、备份等核心应用场景。
    

#### SQLite 零配置操作 (Lines 20-74)

这一部分提供了 SQLite 的快速操作命令。

*   快速入门 (Lines 24-41) ：
    
    *   L28 : 创建或打开数据库文件。
        
    *   L31 : 直接将 CSV 文件导入为数据库表。
        
    *   L34 : 在命令行直接执行单行 SQL 查询。
        
    *   L37 : 将查询结果导出为 CSV 文件。
        
    *   L40 : 开启带表头和列对齐的交互模式。
        
*   模式操作 (Lines 43-74) ：
    
    *   L47-53 : 创建基础用户表，包含自增主键和默认时间戳。
        
    *   L56-62 : 创建带外键约束和 CHECK 约束（数据校验）的订单表。
        
    *   L65 : 修改表结构添加列。
        
    *   L68-69 : 创建普通索引和唯一索引。
        
    *   L72-73 : 查看表结构和列出所有表的元命令。
        

#### PostgreSQL 高级应用 (Lines 76-161)

这一部分重点介绍了 PostgreSQL 的连接和高级特性。

*   连接管理 (Lines 78-95) ：
    
    *   L82 : 标准命令行连接。
        
    *   L85 : 使用 URI 格式连接字符串（含 SSL 设置）。
        
    *   L88 : 执行单条命令。
        
    *   L91 : 运行外部 SQL 文件。
        
*   模式设计模式 (Lines 97-145) ：
    
    *   L101 : 启用 UUID 扩展。
        
    *   L103-112 : 使用 UUID 作为主键的表设计，包含 ENUM 约束。
        
    *   L115-125 : 核心功能 - 创建触发器函数，实现 updated\_at 字段在数据更新时自动刷新时间。
        
    *   L128-137 : 定义自定义 ENUM 类型和 JSONB 字段。
        
    *   L140-141 : 部分索引 - 仅索引活跃订单，减少索引体积。
        
    *   L144 : GIN 索引 - 专门用于加速 JSONB 查询。
        
*   JSONB 查询 (Lines 147-161) ：
    
    *   L155-157 : 演示如何查询 JSON 内部字段、包含操作符 @> 和聚合。
        
    *   L160 : 更新 JSON 对象中的特定键值。
        

#### MySQL 差异化操作 (Lines 163-196)

*   连接 (Lines 165-170) ：MySQL 的标准连接命令。
    
*   关键差异 (Lines 172-196) ：
    
    *   L176-182 : 展示 MySQL 特有的语法，如 AUTO\_INCREMENT 、 ON UPDATE CURRENT\_TIMESTAMP 和字符集设置。
        
    *   L185-190 : MySQL 的 JSON 字段定义。
        
    *   L193-195 : MySQL 特有的 JSON 提取语法 JSON\_EXTRACT 和 ->> 。
        

#### 通用查询模式 (Lines 198-279)

这部分提供了跨数据库通用的复杂 SQL 模板。

*   联接 (Lines 200-220) ：
    
    *   L204-207 : Inner Join（内连接）示例。
        
    *   L210-213 : Left Join（左连接）配合 COALESCE 处理空值。
        
    *   L216-219 : Self Join（自连接）用于查找同一表内的关联数据。
        
*   聚合与窗口函数 (Lines 222-246) ：
    
    *   L226-230 : GROUP BY 和 HAVING 过滤聚合结果。
        
    *   L233-235 : 使用 SUM() OVER 计算累计总和（Running Total）。
        
    *   L238-240 : 使用 RANK() 进行分组排名。
        
    *   L243-245 : 使用 ROWS BETWEEN 计算移动平均值。
        
*   CTE (公用表表达式) (Lines 248-279) ：
    
    *   L252-266 : 多步数据分析 - 计算月度营收增长率（使用 LAG 函数对比上月数据）。
        
    *   L269-278 : 递归 CTE - 实现树形结构遍历（如生成缩进的组织架构图）。
        

#### 数据库迁移系统 (Lines 281-332)

这是一个微型的数据库版本控制系统实现。

*   迁移脚本 (Lines 283-313) ：
    
    *   这是一个完整的 Bash 脚本。
        
    *   L292-295 : 创建 schema\_migrations 表用于记录已执行的版本。
        
    *   L298-311 : 遍历目录下的 SQL 文件，检查是否已执行，未执行则运行并记录状态。
        
*   文件规范 (Lines 315-332) ：定义了迁移文件的命名规则（序号\_描述.sql）和内容格式（Up/Down 逻辑）。
    

#### 性能优化 (Lines 334-381)

*   PostgreSQL EXPLAIN (Lines 336-352) ：
    
    *   L340 : 查看查询计划。
        
    *   L343-344 : 查看实际执行时间与缓冲区使用情况。
        
    *   L348-351 : 教用户如何解读输出（如全表扫描、行数估算偏差）。
        
*   索引策略 (Lines 353-374) ：
    
    *   L357-367 : 展示四种索引策略：单列、复合（注意列顺序）、覆盖索引（Include）、部分索引（Where）。
        
    *   L370-373 : 提供 SQL 脚本用于 查找并清理未使用的索引 。
        
*   SQLite EXPLAIN (Lines 376-381) ：SQLite 的查询计划查看方法。
    

#### 备份与恢复 (Lines 383-426)

*   PostgreSQL (Lines 385-402) ：
    
    *   L389 : 使用自定义格式 ( -Fc ) 进行压缩备份。
        
    *   L392 : 恢复备份。
        
    *   L398 : 仅备份特定表。
        
    *   L401 : 使用 \copy 导出表数据到 CSV。
        
*   SQLite (Lines 404-415) ：
    
    *   L408 : 在线备份命令 .backup 。
        
    *   L411 : 导出为 SQL 语句。
        
*   MySQL (Lines 417-425) ：标准的 mysqldump 备份与恢复命令。
    

#### 最佳实践提示 (Lines 427-434)

*   L429-434 : 提供了关键的安全（参数化查询）、类型选择（TIMESTAMPTZ）、性能（WAL 模式）和调试建议。
    

### 文件：

附件：《sql-toolkit.zip》（见原钉钉文档，未包含在本仓库）