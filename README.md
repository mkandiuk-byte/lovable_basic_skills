# Buyers Dashboard — Role & Skill Pack (for building in Lovable)

A team skill pack for building a **table-dense media-buyer / affiliate dashboard** in
**Lovable** (React + Vite + TypeScript + Tailwind + shadcn/ui + Supabase, driven by prompting).

Each role file contains:
- **Mission** — what this role owns
- **Domain skills** — the expertise they bring
- **Lovable-execution skills** — how that translates to building in Lovable
- **Deliverables** — concrete outputs
- **Ready-to-paste prompt** — a persona/system prompt for Lovable or Claude

## Files
| # | Role | File |
|---|------|------|
| 01 | Product Manager | `01_product_manager.md` |
| 02 | Business Analyst | `02_business_analyst.md` |
| 03 | UX/UI Designer | `03_ux_ui_designer.md` |
| 04 | Front-End Specialist | `04_frontend_specialist.md` |
| 05 | Data / Backend Engineer | `05_data_backend_engineer.md` |
| 06 | QA / Data Validation | `06_qa_data_validation.md` |

---

## Cross-cutting: the "Data Grid" skill everyone shares
The table is the heart of the product. Every role references this checklist:

- Sort (single + multi-column)
- Multi-filter + global search
- Pagination / **virtualization** for thousands of rows
- Frozen header & frozen first column(s)
- Column show/hide, reorder, resize
- Row selection + bulk actions
- Inline edit
- Conditional formatting (green/red deltas, status badges, sparklines)
- Drill-down (row → detail panel)
- Saved views via URL state (shareable)
- Export (CSV / Excel)

---

## Suggested build sequence in Lovable
1. **PM + BA** lock the data dictionary & one hero screen's metrics
2. **Designer** sets design tokens + the canonical table layout
3. **Lovable prompt:** build that one table screen end-to-end with mock data
4. **Backend** connects Supabase + the real data source (Keitaro / Airtable / ad networks)
5. **Front-end** hardens the grid (filters, virtualization, export)
6. **QA** validates totals against source-of-truth → then replicate the pattern to other screens

> Assumption: this is a media-buying / affiliate dashboard (Keitaro-style metrics:
> ROI, ROAS, CPA, CR, EPC, spend, revenue, margin). Adjust the BA metric sheet if the
> domain differs.
