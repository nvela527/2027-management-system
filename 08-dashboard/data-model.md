# Data model / import contract
Use the CSV header schemas in the relevant department as import/export contracts, not actual data. Parse CSV using a real CSV parser; preserve UTF-8, quoted commas and line endings. Validate exact required headers and types, reject duplicates or invalid IDs, show row-level errors before import, and do not partially overwrite data silently.

Entities:
- Objective (objective_id PK) → milestones, tasks, KPI definitions (objective_id FK)
- KPI definition (metric_id PK) → many observations (metric_id FK); unique metric_id + period
- Milestone (milestone_id PK) → tasks (optional milestone_id FK)
- Decision / risk: independent IDs with department scope
- Budget line, debt snapshot, savings snapshot, cash-flow record: local-only. Debt ID + as_of_date and goal ID + as_of_date distinguish snapshots.
- Habit entry: habit_id + date; independent creative project ID links pipeline and economics.

Use schemaVersion in JSON backup. On import, detect invalid versions, preview record counts and conflicts, require explicit merge or replace confirmation, and retain the existing store on failure. Define empty state distinct from verified zero. Refer to ../docs/data-conventions.md for calculations. Do not interpret spreadsheet formula-like inputs as executable content; offer safe CSV export quoting/escaping for spreadsheet use.
