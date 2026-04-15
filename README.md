# LUMA — Context, Current State & Modularization Plan

---

## What is LUMA?

**Lean Usable Model Access (LUMA)** is a governed Snowflake access layer for Salomon's eCommerce NAM team. It unifies three data domains into one Excel-ready table:

| Record Type | Source | Grain |
|---|---|---|
| `Order` | `ANALYTIC_F_ORDER_LINES_NAM` | Order line |
| `Contract` | `ANALYTIC_F_ORDER_D2C_OPEN_CONTRACTS_NAM` | Contract line |
| `ATS` | `ANALYTIC_STOCK_MATAV_FORECAST_WEEK_NAM` | EAN + Country (weekly snapshot) |

The three grains are unified via `UNION ALL` into a single flat table consumed by non-SQL users through **Excel via Power BI semantic model** (and previously direct ODBC/Power Query).

**End users never write SQL.** Any column rename, removal, or reordering is a breaking change to their Excel pivot tables.

---

## Architecture

```
DATAMODELS_PROD.ANALYTIC_NAM_VIEWS          <- Enterprise analytic layer (source)
  ↓
SANDBOX.LUMA_CORE_ENGINEERED                <- Core domain models (views)
  LUMA_CORE_SALES                           (Orders: cleaned, size-mapped)
  LUMA_CORE_INVENTORY                       (Contracts: base)
  LUMA_CORE_INVENTORY_ATS                   (ATS: week 0-4 snapshot)
  LUMA_CORE_INVENTORY_ENRICHED              (Contracts + ATS + size map)
  LUMA_CATEGORY_HIERARCHY                   (Governed product hierarchy)
  LUMA_NIELSEN_ZIP_CITY                     (ZIP5 → Nielsen City)
  LUMA_CORE_COMBINED_UNION                  (UNION ALL of the three domains)
  ↓
SANDBOX.LUMA_PRESENTATION.LUMA              <- Excel-ready final view
  ↓
Power BI Dataset → Excel (end users)
```

Build order (1 → 9 = compile order from monolith):

```
1) LUMA_NIELSEN_ZIP_CITY_RAW   (table - static load)
2) LUMA_NIELSEN_ZIP_CITY       (view)
3) LUMA_CORE_INVENTORY_ATS     (view)
4) LUMA_CORE_INVENTORY         (view)
5) LUMA_CORE_INVENTORY_ENRICHED(view)
6) LUMA_CORE_SALES             (view)
7) LUMA_CATEGORY_HIERARCHY     (views + tables + DML)
8) LUMA_CORE_COMBINED_UNION    (view)
9) LUMA_PRESENTATION.LUMA      (view)
```

---

## Key Technical Rules (Do Not Break)

| Rule | Detail |
|---|---|
| Article Code normalization | `UPPER(SUBSTR(REGEXP_REPLACE(TO_VARCHAR(<col>), '[^A-Za-z0-9]', ''), 1, 9))` — used to join across sources with inconsistent material formats |
| EAN join | `RIGHT(EAN, 12)` — resilient matching across sources with different EAN lengths |
| ATS dedup | `ROW_NUMBER() OVER (PARTITION BY EAN_UPC, WAREHOUSE_REF ORDER BY FM_QUANTITY_CURRENT_WEEK DESC)` |
| ATS filter `!= 2393` | Sentinel value in the source forecast table (meaning TBD — needs business confirmation) |
| ATS material prefix | `SUBSTR(MATERIAL, 1, 1) = 'L'` — Salomon row stability filter |
| Warehouse → Country | `'8850'` → `US`, `'9100'` → `CA` |
| Contract filter | `SOLD_TO IN (40001, 40003)` — eCom US and CA only |
| Order filter | `SYSTEM_REGION = 'NAM'`, `ORDER_STATUS = 'COMPLETE'`, `ORDER_SALES_CHANNEL = 'ecommerce'`, `ORDER_CREATED_AT >= 2022-01-01` |
| Universal Date | Orders: refund-aware (refund date if refunded); Contracts: Material Availability Date; ATS: `CURRENT_DATE()` |
| Contract On-Hand | `CAST(Material Availability Date AS DATE) <= CURRENT_DATE()` |
| Contract On-Order | `CAST(Material Availability Date AS DATE) >= CURRENT_DATE() + 1` |

---

## What Has Already Been Done (dbt Migration Status)

The monolith SQL (`luma_mono_model.sql`, ~1,556 lines) has been partially migrated into a dbt project. Here is the current state:

### Macros (complete)

| Macro | Replaces |
|---|---|
| `normalize_article_code(col)` | The 14× repeated `UPPER(SUBSTR(REGEXP_REPLACE(...)))` |
| `normalize_ean12(col)` | `RIGHT(TO_VARCHAR(col), 12)` |
| `normalize_rule_text(col)` | `REGEXP_REPLACE(REGEXP_REPLACE(UPPER(TRIM(...))))` for hierarchy joins |

### Models (migrated — all in `models/analytic/`)

| dbt Model | Replaces |
|---|---|
| `analytic_article_size_map` | `LUMA_CORE_ARTICLE_SIZE_MAP` (static table) |
| `analytic_nielsen_zip_city` | `LUMA_NIELSEN_ZIP_CITY` |
| `analytic_hier_article_base` | `LUMA_HIER_ARTICLE_BASE` |
| `analytic_hierarchy_rules` | `LUMA_HIER_RULES` + DML merge logic |
| `analytic_category_hierarchy` | `LUMA_CATEGORY_HIERARCHY` |
| `analytic_core_sales` | `LUMA_CORE_SALES` |
| `analytic_core_inventory` | `LUMA_CORE_INVENTORY` |
| `analytic_core_inventory_ats` | `LUMA_CORE_INVENTORY_ATS` |
| `analytic_core_inventory_enriched` | `LUMA_CORE_INVENTORY_ENRICHED` |
| `analytic_combined` | `LUMA_CORE_COMBINED_UNION` |
| `analytic_luma` | `LUMA_PRESENTATION.LUMA` |

---

## Open Issues (Ranked by Impact)

### 1. Obsolete Product Attribute Table (BLOCKING)
- **Problem:** All models join to `ANALYTIC_PRODUCT_ATTRIBUTES_CONSOLIDATED_NAM`, which is flagged as obsolete.
- **Impact:** Poor product attribute coverage; incorrect hierarchy mappings; ad-hoc workarounds embedded in code.
- **Action needed:** Identify the replacement table (PLM or PIM source). The Data Platform team owns this — needs a confirmed table name before models can be updated.

### 2. ATS Join Logic Potentially Broken
- **Problem:** The join between ATS and contracts (`LUMA_CORE_INVENTORY_ENRICHED` ← `LUMA_CORE_INVENTORY_ATS`) uses `RIGHT(EAN, 12) + COUNTRY`. The extra context review noted this join may not be functional and needs a business-logic review.
- **Impact:** ATS quantities on contract rows may be wrong or missing.
- **Action needed:** Business stakeholder to confirm the intended join logic between ATS and contract records.

### 3. Magic Number `2393` Filter
- **Problem:** `ANALYTIC_STOCK_MATAV_FORECAST_WEEK_NAM` rows are excluded when any week quantity `= 2393`. No business documentation exists for this value.
- **Impact:** Silent data exclusion with no audit trail.
- **Action needed:** Business/source team to document what `2393` means and whether this filter is still valid.

### 4. Column Naming: Quoted "Title Case" vs. `snake_case`
- **Problem:** All models expose columns as `"Order ID"`, `"Article Code"`, etc. The modeling style guide requires `snake_case` lowercase. However, Excel/Power BI users have built reports using these exact column names — renaming is a breaking change for end users.
- **Options:**
  - A) Keep quoted names in the final `analytic_luma` only; use `snake_case` internally in all other models (recommended).
  - B) Keep quoted names throughout for backward compatibility.
  - C) Rename everything to `snake_case` and update all downstream Power BI reports at once.
- **Decision needed:** Which approach? This affects all 11 models.

### 5. No YAML Schema Definitions
- **Problem:** None of the 11 models have a `schema.yml` file. There are no:
  - Model descriptions
  - Column-level descriptions (the business glossary for non-SQL users)
  - dbt tests (`not_null`, `unique`, `accepted_values`)
  - Source freshness checks
- **Impact:** No data quality guardrails; no documentation discoverable in dbt docs.

### 6. Date Dimension Columns in Snowflake
- **Problem:** `analytic_luma` computes 8 date-derived columns (Day of Week, Week Number, Month, Quarter, Year, etc.) inside Snowflake. The extra context review recommends letting Excel/Power BI handle these.
- **Consideration:** Power BI date tables can generate these automatically. But if users are filtering by "Month" or "Quarter" in their pivot tables, removing these columns is a breaking change.
- **Decision needed:** Will the Power BI semantic model provide a date table? If yes, these columns can be removed from Snowflake.

### 7. Hierarchy Governance Risk (Matthew Leaving)
- **Problem:** The complex hierarchy mapping logic (`LUMA_HIER_RULES`, multiple mapping tables, multi-phase MERGE DML) was built and understood only by Matthew. With his departure, there is no designated owner.
- **Impact:** Hierarchy mapping will drift as new products are added; no one can maintain the rules.
- **Action needed:** Assign a business owner for hierarchy rules. Ideally, convert the DML to dbt seeds with clear CSV files that a business analyst can update in Git.

### 8. Seeds Not Fully Managed
- **Problem:** Static mapping tables exist as SQL DDL + DML in the monolith, not as proper dbt seeds. These include:
  - `LUMA_NIELSEN_ZIP_CITY_RAW` (ZIP → Nielsen City)
  - `LUMA_CORE_ARTICLE_SIZE_MAP` (UK/US size conversion)
  - `LUMA_PH6_MAPPINGS`, `LUMA_SUBDEPT_MAPPINGS`, etc. (hierarchy rules)
- **Action needed:** Convert to CSV files in `seeds/` so they are version-controlled and auditable.

### 9. Layer Structure Does Not Follow Style Guide
- **Problem:** All 11 models sit in `models/analytic/`. The modeling style guide defines `raw → source → core → analytic` layers. Current models skip staging/source layers.
- **Recommendation:** Move sources into a `staging/` folder and reserve `analytic/` for the final presentation layer (`analytic_luma` only).

### 10. Models Don't Follow `final` CTE Pattern
- **Problem:** Several models don't follow the required `final` CTE + `select ... from final` ending pattern from the style guide.
- **Action needed:** Refactor to comply during next touch of each model.

---

## Recommended Next Steps (Phased)

### Phase A — Governance & Decisions (no code, do first)
1. Confirm replacement for `ANALYTIC_PRODUCT_ATTRIBUTES_CONSOLIDATED_NAM` with Data Platform team.
2. Confirm ATS join logic with business stakeholder.
3. Decide on column naming strategy (quoted vs. snake_case — Option A recommended).
4. Assign hierarchy owner to replace Matthew.
5. Clarify what `2393` means and if the filter stays.
6. Confirm whether Power BI provides a date table (so Snowflake date columns can be removed).

### Phase B — Foundations (quick wins)
1. Add `sources.yml` for `DATAMODELS_PROD.ANALYTIC_NAM_VIEWS` with freshness checks.
2. Convert static mapping tables to dbt seeds (CSVs).
3. Add `schema.yml` for `analytic_luma` with column descriptions (this is the user-facing model — highest priority for documentation).
4. Fix `final` CTE pattern in models that are missing it.

### Phase C — Column Naming Refactor (requires Phase A decision)
1. Apply `snake_case` internally to all intermediate models.
2. Keep human-readable quoted names only in `analytic_luma` (Option A), or align all names with whatever Power BI will expose.

### Phase D — Product Table Migration (requires Phase A confirmation)
1. Replace all refs to `ANALYTIC_PRODUCT_ATTRIBUTES_CONSOLIDATED_NAM` with the new article table.
2. Simplify or remove ad-hoc hierarchy mapping that was compensating for poor data quality in the old table.

### Phase E — ATS Logic Fix (requires Phase A confirmation)
1. Rewrite ATS join logic based on confirmed business rules.
2. Document and replace the `2393` sentinel filter.
3. Add dbt tests to validate ATS grain uniqueness.

### Phase F — Production Readiness
1. Move schemas from `SANDBOX` to production database with proper role grants.
2. Set up dbt Cloud or Airflow job for scheduled refresh.
3. Add Slack/email alerting on job failure.
4. Write full YAML documentation and run `dbt docs generate`.

---

## Questions for the Business / Data Platform Team

These are the open questions that block progress. Each decision has downstream code consequences:

| # | Question | Blocking |
|---|---|---|
| 1 | Which new article table replaces `ANALYTIC_PRODUCT_ATTRIBUTES_CONSOLIDATED_NAM`? What is its schema? | Phase D |
| 2 | What does the value `2393` in the ATS forecast table represent? Is the filter still valid? | Phase E |
| 3 | What is the correct join logic between ATS and contract records? | Phase E |
| 4 | Should date dimension columns (Day, Month, Quarter, etc.) stay in Snowflake or be offloaded to Power BI? | Phase C |
| 5 | Who owns the hierarchy rules (`LUMA_HIER_RULES`) going forward? | Phase B |
| 6 | Are Excel/Power BI users relying on the exact current column names? What is the change window for renaming? | Phase C |
| 7 | What is the target production database and schema? (SANDBOX → PROD timeline) | Phase F |
| 8 | Is there an existing dbt Cloud project or Airflow DAG to connect to? | Phase F |

---

## Current dbt Project Structure

```
luma/
├── dbt_project.yml
├── macros/
│   ├── normalize_article_code.sql   -- 9-char article key
│   ├── normalize_ean12.sql          -- RIGHT(EAN, 12)
│   └── normalize_rule_text.sql      -- hierarchy join normalization
├── models/
│   └── analytic/
│       ├── analytic_article_size_map.sql
│       ├── analytic_nielsen_zip_city.sql
│       ├── analytic_hier_article_base.sql
│       ├── analytic_hierarchy_rules.sql
│       ├── analytic_category_hierarchy.sql
│       ├── analytic_core_sales.sql
│       ├── analytic_core_inventory.sql
│       ├── analytic_core_inventory_ats.sql
│       ├── analytic_core_inventory_enriched.sql
│       ├── analytic_combined.sql
│       └── analytic_luma.sql          -- ← Excel-facing final output
└── seeds/                             -- (empty, needs static CSV files)
```

---

## Key Files

| File | Purpose |
|---|---|
| [luma_mono_model.sql](luma_mono_model.sql) | Original monolith SQL — source of truth for all logic |
| [luma_context.md](luma_context.md) | Technical README written by Matthew |
| [extra_context.md](extra_context.md) | Code review notes and organizational context |
| [MODELING_STYLE.md](MODELING_STYLE.md) | dbt coding conventions for this project |
| [dbt_project.yml](dbt_project.yml) | dbt project config |

---

*Last updated: April 2026*
