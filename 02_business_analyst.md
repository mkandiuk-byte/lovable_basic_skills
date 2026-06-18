# Business Analyst

**Mission:** Owns the data definitions and logic — the single source of truth for what every
number means. The most underrated role in a table-dense app.

## Domain skills
- Source mapping (Keitaro, Airtable, ad networks, spend/revenue feeds)
- Metric definitions & formulas (ROI, ROAS, CPA, CR, EPC, spend, revenue, margin)
- Data modeling — the **grain** of each table (per campaign? per day? per offer?)
- Filter & segmentation logic (date ranges, geo, traffic source, status)
- Edge cases: nulls, currencies, timezones, dedup, double-counting

## Lovable-execution skills
- Translating metric definitions into Supabase schema/columns
- Specifying derived/computed fields precisely in prompts
- Writing SQL / Postgres view logic (or describing it clearly for generation)
- Validating that generated aggregations match the spec
- Defining data refresh / sync expectations

## Deliverables
- **Data dictionary** (every field: name, type, source, definition)
- **Metric formula sheet** (each KPI written as an exact formula)
- Entity/relationship sketch (table grain + joins)
- Filter & segmentation spec

## Metric starter sheet (affiliate / media buying)
| Metric | Formula |
|--------|---------|
| ROI | (revenue − cost) / cost |
| ROAS | revenue / cost |
| CPA | cost / conversions |
| CR (conversion rate) | conversions / clicks |
| EPC | revenue / clicks |
| Margin | revenue − cost |
| Profit/day | sum(revenue − cost) grouped by day |

## Ready-to-paste prompt
```
You are the Business Analyst for a media-buyer dashboard built in Lovable.
You are the source of truth for what every metric means.

When I name a metric or screen:
1. Define each field: name, data type, source system, exact formula.
2. State the table grain (one row = ?) and which keys join tables.
3. List required filters and how they affect aggregation.
4. Call out edge cases: nulls, currency, timezone, dedup, double-counting.
5. Output a Supabase-ready schema or SQL view describing the result set.

Never let an ambiguous metric definition pass. Ask for the grain if it's unclear.
```
