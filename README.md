## August Severn

I build the data systems that operating businesses run on: one database the whole team can trust, the dashboards on top of it, and AI automations that do real work with a person approving anything that touches money or customers.

I run Capitol Data Analytics, a small data and AI firm based in Iowa. M.S. in Statistics from Texas A&M.

### What's here

Every repository runs on invented data that comes with it, so you can run the whole thing on your own machine and see exactly what it does.

| Repository | What it shows |
|---|---|
| [warehouse-load-checks](https://github.com/asevernCDA/warehouse-load-checks) | Two months of daily exports from four systems (CRM, accounting, ad platforms, call tracking) loaded into Postgres. Every load passes or fails on stated checks, rejected rows are kept for review instead of dropped, and dbt models, tests and docs sit on top. |
| [quickbooks-invoice-agent](https://github.com/asevernCDA/quickbooks-invoice-agent) | A Claude agent that drafts QuickBooks invoices from job tickets. Code checks every draft, a person approves, and each invoice is read back after posting. |

### How I build

**Checks before dashboards.** Every load is tested against its source before anyone uses the numbers, and a failed check stops the load instead of passing bad rows along.

**Handed over, not held hostage.** One command to set up, written documentation, and tests that run on every change, so your own team can run it without me.

**AI with a person in the loop.** Agent writes are checked in code, anything touching money or customers waits for approval, and every action is logged.

### Tools

SQL · Python · R · PostgreSQL · dbt · Supabase · BigQuery · Snowflake · Azure · AWS · Power BI · Tableau · Looker Studio · GA4 · Google Tag Manager · HubSpot and QuickBooks Online APIs · Claude API · Claude Code · OpenAI API
