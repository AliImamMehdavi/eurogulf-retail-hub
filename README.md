\# EuroGulf Retail Hub



Production-grade retail analytics and data engineering platform serving EU (UK)

and Saudi Arabia markets. Demonstrates the full modern data stack — raw source

file → DuckDB → dbt → Power BI + Grafana — engineered under 7 simulated

production incidents.



\## Architecture



Raw data → \*\*Bronze\*\* (loaded as-is) → \*\*Silver\*\* (cleaned, typed) →

\*\*Gold\*\* (star schema) → BI tools (Power BI, Grafana)



See `docs/architecture-diagram.png` and `docs/adr/` for full design decisions.



\## Stack



DuckDB · dbt · Power BI · Grafana · Prometheus · Docker · Python



\## Status



🚧 Day 1 of 7 — foundational star schema and pipeline in progress.



