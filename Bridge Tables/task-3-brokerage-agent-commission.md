# Task 3: Brokerage Co-Listing Commission (Group-Keyed Bridge with Weights)

## Question

> A residential brokerage tracks every home sale and the commission it earns. Co-listings are routine here: one sale is frequently credited to several agents, and every agent works many sales across a season. Model this so the analytics team can report commission by agent while a company-wide commission total still ties out to what the brokerage actually earned.

## Schema

![schema](./schema-brokerage-agent-commission.png)

**Grain:** `sale_id`

## Solution

The core problem is a **many-valued dimension**: one sale can have 1..N agents, and one agent has many sales. The business needs two numbers to stay correct at the same time:

1. **Commission per agent** – how much each agent is credited with.
2. **Company-wide commission** – what the brokerage actually earned.

The design keeps the fact at **sale grain** (one row per sale, commission stored once) and moves the set of agents into a separate bridge table:

- Each sale points to one `group_sk` – a distinct *set* of agents (e.g. "Olha + Petro").
- `bridge_group_of_agents` lists the members of each group, one row per agent, with a `weight`.
- Many sales share the same group, so the bridge grows with the number of **distinct agent combinations**, not with the number of sales.

## Why a group-keyed bridge (not the naive alternatives)

- **One `agent_sk` on the fact** – the company total is correct, but co-listing agents get no credit.
- **One fact row per agent** – per-agent numbers are correct, but every plain `SUM(total_comission)` is inflated (a sale with 3 agents is counted 3 times) and `sale_id` stops being unique.
- **Fixed columns `agent_1`, `agent_2`, `agent_3`** – caps the number of agents and forces `UNION ALL` / long `OR` chains in every query.

The bridge solves all three: the fact keeps its grain, and the bridge holds exactly one membership per row.

## Two report modes

- **Allocated** – `total_comission × weight`: each agent's share of the money. Sums across agents tie out to the company total. Used by finance and payouts.
- **Credited** – the full sale counted for every agent on it: how many sales / how much volume an agent took part in. Correct per agent, but **never summed across agents**.
- **Company totals** are read from the fact directly and never pass through the bridge.

## Analytical questions

Assumptions for scale: `fact_trans_sale` is large and **partitioned by `dim_date_sk`** (clustered by `group_sk`); `bridge_group_of_agents`, `dim_agent`, `dim_property` and `dim_date` are small and get broadcast to the join. Every query filters on the fact's partition column directly, so the engine reads only the partitions it needs.

**1. What did the brokerage earn per month?** (company total – fact only, no bridge)

```sql
SELECT d.year, d.month_number,
       SUM(f.total_comission) AS commission
FROM fact_trans_sale f
LEFT JOIN dim_date d ON d.dim_date_sk = f.dim_date_sk
WHERE f.dim_date_sk BETWEEN 20260101 AND 20261231
GROUP BY d.year, d.month_number;
```

**2. How much commission belongs to each agent?** (allocated)

The fact is aggregated to one row per group *before* it meets the bridge, so the join runs over thousands of groups instead of millions of sales.

```sql
WITH sales_by_group AS (
  SELECT group_sk,
         SUM(total_comission) AS commission,
         COUNT(*)             AS sales
  FROM fact_trans_sale
  WHERE dim_date_sk BETWEEN 20260101 AND 20261231
  GROUP BY group_sk
)
SELECT b.dim_agent_sk,
       COALESCE(a.name, 'Unknown')               AS name,
       SUM(s.commission * COALESCE(b.weight, 1)) AS commission_allocated
FROM sales_by_group s
LEFT JOIN bridge_group_of_agents b ON b.group_sk = s.group_sk
LEFT JOIN dim_agent a              ON a.dim_agent_sk = b.dim_agent_sk
GROUP BY b.dim_agent_sk, COALESCE(a.name, 'Unknown');
```

**3. How many sales did each agent take part in, and how much volume?** (credited – do not sum across agents)

```sql
WITH sales_by_group AS (
  SELECT group_sk,
         SUM(total_comission) AS commission,
         COUNT(*)             AS sales
  FROM fact_trans_sale
  WHERE dim_date_sk BETWEEN 20260101 AND 20261231
  GROUP BY group_sk
)
SELECT b.dim_agent_sk,
       COALESCE(a.name, 'Unknown') AS name,
       SUM(s.sales)                AS sales_credited,
       SUM(s.commission)           AS commission_credited
FROM sales_by_group s
LEFT JOIN bridge_group_of_agents b ON b.group_sk = s.group_sk
LEFT JOIN dim_agent a              ON a.dim_agent_sk = b.dim_agent_sk
GROUP BY b.dim_agent_sk, COALESCE(a.name, 'Unknown');
```

**4. Top 10 agents by allocated commission in one district**

The district filter is a semi-join on the small `dim_property`, pushed into the fact scan.

```sql
WITH sales_by_group AS (
  SELECT f.group_sk,
         SUM(f.total_comission) AS commission
  FROM fact_trans_sale f
  WHERE f.dim_date_sk BETWEEN 20260101 AND 20261231
    AND f.property_sk IN (
      SELECT property_sk FROM dim_property WHERE district = 'Downtown'
    )
  GROUP BY f.group_sk
)
SELECT COALESCE(a.name, 'Unknown')               AS name,
       SUM(s.commission * COALESCE(b.weight, 1)) AS commission_allocated
FROM sales_by_group s
LEFT JOIN bridge_group_of_agents b ON b.group_sk = s.group_sk
LEFT JOIN dim_agent a              ON a.dim_agent_sk = b.dim_agent_sk
GROUP BY COALESCE(a.name, 'Unknown')
ORDER BY commission_allocated DESC
LIMIT 10;
```

**5. What did sales involving a given agent earn in total?** (each sale counted once)

A semi-join keeps one row per sale; a plain join to the bridge would duplicate co-listed sales.

```sql
SELECT SUM(f.total_comission) AS commission
FROM fact_trans_sale f
WHERE f.dim_date_sk BETWEEN 20260101 AND 20261231
  AND f.group_sk IN (
    SELECT group_sk
    FROM bridge_group_of_agents
    WHERE dim_agent_sk = 12
  );
```

**6. What share of sales and commission comes from co-listings vs. solo listings, per month?**

Group size is computed on the small bridge, not on the fact.

```sql
WITH group_size AS (
  SELECT group_sk, COUNT(*) AS agents
  FROM bridge_group_of_agents
  GROUP BY group_sk
)
SELECT d.year, d.month_number,
       CASE WHEN g.agents > 1 THEN 'co-listing'
            WHEN g.agents = 1 THEN 'solo'
            ELSE 'Unknown' END AS listing_type,
       COUNT(*)               AS sales,
       SUM(f.total_comission) AS commission
FROM fact_trans_sale f
LEFT JOIN group_size g ON g.group_sk = f.group_sk
LEFT JOIN dim_date d   ON d.dim_date_sk = f.dim_date_sk
WHERE f.dim_date_sk BETWEEN 20260101 AND 20261231
GROUP BY d.year, d.month_number,
         CASE WHEN g.agents > 1 THEN 'co-listing'
              WHEN g.agents = 1 THEN 'solo'
              ELSE 'Unknown' END;
```

**7. Commission by district and property type** (fact + property, no bridge)

```sql
SELECT COALESCE(p.district, 'Unknown') AS district,
       COALESCE(p.type, 'Unknown')     AS type,
       COUNT(*)                        AS sales,
       SUM(f.total_comission)          AS commission
FROM fact_trans_sale f
LEFT JOIN dim_property p ON p.property_sk = f.property_sk
WHERE f.dim_date_sk BETWEEN 20260101 AND 20261231
GROUP BY COALESCE(p.district, 'Unknown'), COALESCE(p.type, 'Unknown');
```

**8. Does allocated commission tie out to the company total?** (reconciliation check)

```sql
WITH sales_by_group AS (
  SELECT group_sk, SUM(total_comission) AS commission
  FROM fact_trans_sale
  WHERE dim_date_sk BETWEEN 20260101 AND 20261231
  GROUP BY group_sk
)
SELECT SUM(s.commission)                         AS fact_total,
       SUM(s.commission * COALESCE(w.weight, 0)) AS allocated_total
FROM sales_by_group s
LEFT JOIN (
  SELECT group_sk, SUM(weight) AS weight
  FROM bridge_group_of_agents
  GROUP BY group_sk
) w ON w.group_sk = s.group_sk;
-- the two columns must be equal; a gap means a group with bad weights
-- or a group_sk on the fact that is missing from the bridge
```

### Why these queries stay cheap at scale

- **Partition pruning** – the date filter is always on `f.dim_date_sk`, the partition column, never only on `dim_date`, so the engine skips whole partitions.
- **Aggregate before the bridge** – collapsing the fact to one row per `group_sk` first means the fan-out join touches thousands of rows, not millions. This works because `SUM(commission) × weight` gives the same result whether weights are applied per sale or per group.
- **Broadcast the small side** – the bridge and all dimensions are small, so they are broadcast and the large fact is never shuffled.
- **Semi-join instead of join for filters** – `IN (SELECT …)` stops co-listed sales from being counted twice and avoids widening the fact.
- **`LEFT JOIN` from the fact outward** – the fact is the preserved side, so no sale disappears because a dimension row is late or missing.
- **Company totals skip the bridge** – questions 1 and 7 never touch it, so they cost one scan of the fact.
- **Only needed columns** – no `SELECT *`; columnar storage reads only the referenced columns.

## Design decisions

- **`weight` is DECIMAL, not FLOAT** – floating-point weights fail an exact "sum = 1" check. For an uneven split (e.g. 3 agents), round each weight down and give the remainder to a deterministic agent (e.g. the listing agent) so the group sums to exactly 1.
- **Weight gate at load time:**
  ```sql
  SELECT group_sk FROM bridge_group_of_agents
  GROUP BY group_sk HAVING SUM(weight) <> 1;
  ```
- **`group_sk` is a hash (VARCHAR), all other surrogate keys are BIGINT** – a group has no natural key of its own; it is defined entirely by its agents and their split. So `group_sk` is a hash of the sorted `agent:weight` pairs, e.g. `MD5('12:0.500000|31:0.500000')`. The same agents with the same split always resolve to the same group without a lookup, a new combination creates a new group automatically, and keys are reproducible across environments. Trade-off: a larger key and slightly slower joins than BIGINT.
- **Composite PK `(group_sk, dim_agent_sk)`** – `group_sk` repeats once per agent, so it is not unique on its own. The fact → bridge link is a logical join, not an enforceable FK; if strict referential integrity is required, add a small `dim_agent_group (group_sk PK)` that both tables reference.
- **No `INNER JOIN` from the fact** – every query joins outward from the fact with `LEFT JOIN`, so a sale whose agent group, property or date is missing from a dimension is never silently dropped. Such rows surface as `'Unknown'` (and, in allocated reports, keep their full commission via `COALESCE(weight, 1)`), so totals always tie out to the fact. Filters use semi-joins (`IN (SELECT …)`) instead of joins.
- **Bridge rows are append-only** – if a split is corrected, a new group is created for future sales; existing groups are never edited, so past commission reports stay reproducible.

## Failure modes this pattern avoids

- Summing per-agent **credited** figures into a company total (double counting co-listings).
- Leaving the bridge joined into a dashboard tile that only needs the company total.
- Comparing FLOAT weights with `=`.
- Editing a group that existing sales already reference, which silently rewrites history.
