# Data boundaries
GitHub history is durable, and connected AI services may process selected repository contents. Private access is not equivalent to a secure vault.

| Classification | Examples | Location |
|---|---|---|
| Template | Blank fields, framework, fictional example clearly labeled | Private GitHub OK |
| Sanitized | Non-identifying personal goals and approved aggregate trends | Private GitHub only after your review |
| Restricted | Pay statements, balances, individual transactions, account numbers, medical records, client identities, employer reports, employee schedules or performance | Approved secure local or employer systems only; not GitHub or Claude |
| Secret | Passwords, API tokens, recovery keys | Password manager or secret store; never repository |

In the repo, keep CSV headers only until you make a local copy. Put filled personal tracking files in `local-data/` or give them a `.local.csv` suffix. Git ignore is a preventive convenience, not a security boundary: check the staged diff before every commit and do not force-add ignored files. Never upload confidential D&G or retailer records unless explicitly authorized by your employer and the platform is approved. Do not paste raw sales exports into AI; use permitted anonymized figures, if allowed.

If a secret is accidentally committed, revoke/rotate it immediately, follow GitHub's sensitive data removal guidance, and notify the authorized owner where applicable; a simple deletion commit does not remove history. For local backups use an encrypted device or approved secure storage. Minimize integration permissions and revoke unused access.
