# Executive dashboard — development requirements
This is a specification and backlog, not a functional/deployed dashboard. Suggested stack: React + TypeScript, Vite, CSS or a component library, and local-first storage. No backend or connection to company systems is required for the MVP. The repository stores templates and code, not actual private data.

## Experience
Design a responsive, elegant command center: ivory, charcoal, subtle muted-gold accents; typography with high contrast, concise labels, no decorative clutter. Accessible keyboard interactions, visible focus, mobile-friendly layout and clear empty/loading/error states.

## Core screens
| Screen | Required functionality |
|---|---|
| Overview | Current quarter, top three priorities, objective statuses, upcoming milestones and unassessed metrics |
| Objectives & roadmap | Create/edit approved objectives, assign department, link milestones, filter by quarter/status |
| KPI scorecard | Define unit/direction/target, record period observations, compare actual vs. target, show source and missing data |
| Task manager | CRUD, due dates, priority, dependency, completion and filters |
| Finance (local) | CSV import/export, budget comparison, debt and savings tracker; no bank connection |
| Career | Leadership roadmap, first-90-day checkpoints, generic authorized KPI workflow |
| Wellness / learning | Habit entries and skill goals; no medical records |
| Creative | Pipeline status, decisions, estimated effort and approved project economics locally |
| Reviews | Weekly/monthly/quarterly template generation; local save/export |
| Settings | Data import/export, clear local data, currency and privacy reminders |

## MVP constraints
Do not fake charts, totals, metrics or progress. No default sample financial records. No data transmission to remote servers by default, no automatic syncing. Local browser storage is not encrypted and can be lost; keep sensitive records in encrypted local storage rather than a browser dashboard. Export a backup explicitly and warn before clearing or replacing data. Sanitize any data before GitHub commits. Prefer an offline-capable interface with no external scripts beyond bundled dependencies.
Read the data model and acceptance tests before implementation.
