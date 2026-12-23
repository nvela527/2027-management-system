# 2027 | Personal & Professional Management System
**A private operating system for strategic execution, leadership, financial independence, creative direction and sustainable personal growth.**

This starter kit is designed for a beauty-industry professional with a background in computer information systems and data analytics, an aspiration toward account executive leadership, and creative interests in makeup artistry, photography and entrepreneurship. No personal figures, confidential business records or assumed career outcomes are included.

## Start here
1. Create a **private** GitHub repository named `2027-management-system`. Extract this ZIP and upload the contents of the inner folder to the repository root (including hidden configuration files, if using Git).
2. Read [data boundaries](docs/data-boundaries.md). Keep the GitHub repository template-only or sanitized; store actual sensitive tracking data separately on a secure local device.
3. In Claude Projects, paste [CLAUDE.md](CLAUDE.md) into project instructions. Connect the GitHub repository using the project's knowledge integration if available on your plan; select the relevant Markdown files. Otherwise upload the Markdown files directly.
4. Start a chat using [the initialization prompt](00-executive/initialization-prompt.md). Complete discovery before approving goals.
5. Establish the baseline in [personal profile](00-executive/personal-profile.md) and [strategy](00-executive/master-strategy.md), then set objectives in the [objective tracker](00-executive/annual-objectives.csv). Add approved KPI definitions to [KPI registry](00-executive/kpi-registry.csv).
6. Schedule reviews using [management cadence](07-reviews/README.md). Use a local copy for real financial or health data. Update and re-sync approved, sanitized documents manually when needed.
7. When ready, build the dashboard using [requirements](08-dashboard/README.md).

## Repository map
| Department | Contents |
|---|---|
| [00-executive](00-executive/README.md) | Discovery, strategy, objectives, KPI registry, risk and decision logs, task tracker |
| [01-career](01-career/README.md) | Leadership roadmap, first 90 days, territory planning, training, activation and professional development |
| [02-finance](02-finance/README.md) | Budget, debt, cash flow, savings, financial review |
| [03-health-wellness](03-health-wellness/README.md) | Sustainable routines and habit tracking |
| [04-personal-development](04-personal-development/README.md) | Learning and leadership skill development |
| [05-creative-business](05-creative-business/README.md) | Creative pipeline, Pa’lante Beauty strategy and project economics |
| [06-personal-life](06-personal-life/README.md) | Relationships, lifestyle and personal priorities |
| [07-reviews](07-reviews/README.md) | Weekly, monthly, quarterly and annual templates |
| [08-dashboard](08-dashboard/README.md) | Product requirements, data model and implementation plan |

## Operating model
Annual objective → quarterly milestone → monthly deliverable → weekly priority → task → review → corrective action.
- Start with up to five annual strategic objectives across all departments, not five per department.
- All numeric targets must be approved; blanks mean unknown, never zero.
- Use stable IDs to connect objectives, tasks and metrics. See [data conventions](docs/data-conventions.md).
- Review/approve changes before committing. Claude project knowledge sync is not assumed to write back to GitHub.
- Do not commit real personal financial, health, client, or employer records. A private repository is not a secure vault.

## Optional local Git workflow
After extracting, open a terminal inside the inner repository directory. Create the remote as an empty private repository first if using this method.
```bash
git init -b main
git add .
git diff --cached --stat
git commit -m "Initialize 2027 management system"
git remote add origin https://github.com/YOUR-USERNAME/2027-management-system.git
git push -u origin main
```
Use GitHub's supported authentication flow; never store credentials in these files. If you created a remote README first, clone the remote and copy in these files instead of pushing unrelated histories.

This kit provides templates and product specifications, not a deployed app, live financial integration or automatic syncing.
