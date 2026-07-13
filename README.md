# Retail KPI Dashboard

**Author:** Mourad Harzallah — Operational Coordinator, Carrefour City, Paris
**Type:** Business Intelligence dashboard
**Sector:** Retail

## Context

An interactive Power BI dashboard built to monitor store-level performance indicators, inspired by the day-to-day operational tracking needs of coordinating a 20-person retail team.

## Metrics Tracked

- Staffing coverage vs. scheduled footfall
- Throughput (transactions / hour) by time slot
- Incident tracking and resolution time
- KPI trends over time (week-over-week, month-over-month)

## Data Model

- Fact table: daily operational logs (staffing, transactions, incidents)
- Dimension tables: date, shift, store zone
- Star schema built for fast slicing by time period and zone

## Why This Dashboard

Reporting performance indicators upward is only half the job — the other half is making them visible to the team on the ground. This dashboard was designed so that both managers and floor staff could read the same numbers and act on them in real time, rather than waiting for a weekly report.

## Tools Used

Power BI, SQL, data modeling

## Status

Prototype built on anonymized/sample data for portfolio purposes.
