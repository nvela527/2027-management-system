# Data conventions and calculation rules
Dates: ISO 8601 YYYY-MM-DD; periods: YYYY-MM, YYYY-Q1 through YYYY-Q4, or an ISO week YYYY-Www. Currency: ISO code, normally USD. Numeric amounts: plain decimal, no currency symbols or thousands separators. Blank = unknown/not yet recorded; 0 = a verified zero. IDs are unique within each tracker and stable across edits: OBJ-001, KPI-001, TASK-001, DEC-001, RISK-001, MS-001. Department IDs are executive, career, finance, wellness, development, creative, personal.

Objective status: draft, approved, on_track, at_risk, blocked, complete, paused, cancelled. Task status: backlog, planned, in_progress, blocked, complete, cancelled. KPI direction: higher, lower, range, milestone. KPI records use explicit period and source; never overwrite historical observations.

For a higher/lower target, status is met when actual >= target or actual <= target respectively; a range uses inclusive bounds. Missing actual/target = not_assessed. Progress between a known baseline and target is (actual - baseline)/(target - baseline) × 100; only display on metrics where linear progress is meaningful and baseline differs from target. Clamp the visual bar only, not the underlying measurement. Milestones use explicit completion status, not a guessed percentage. No blended department score unless a weighting policy is approved.

Financial and territory figures are local-only unless appropriately sanitized and authorized. Reconcile totals from line items; don't double count transfers, refunds, goals, or net and gross figures. See department READMEs for definitions.
