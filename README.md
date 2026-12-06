# Business Impact Analysis

A Business Impact Analysis (BIA) for a fictional 50-person B2B SaaS company ("Brightloop" — same company as the rest of the GRC series), setting Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO) for 5 critical systems and prioritizing recovery order during an incident.

This is the 12th project in my security portfolio, and the fifth and final project in the GRC series. It closes the last open gap flagged "Not Implemented" in the ISO 27001 Gap Assessment (Project 10) — no documented business continuity plan existed before this.

## Why this project matters

"We should have backups" is a feeling, not a plan. A BIA turns it into specific, defensible numbers: exactly how long the business can survive each system being down, and exactly how much data loss is acceptable — the numbers that actually drive what gets backed up, how often, and what gets restored first during a real incident.

## BIA summary (full detail and reasoning in [`REPORT.md`](REPORT.md))

| System | RTO (Target) | RPO (Target) | Recovery Priority |
|---|---|---|---|
| Customer database (AWS RDS) | 1 hour | 15 minutes | 🔴 1 — Highest |
| AWS infrastructure | 1 hour | 15 minutes | 🔴 1 — Highest (tied) |
| GitHub | 8 hours | 24 hours | 🟠 2 — High |
| Google Workspace | 8 hours | 24 hours | 🟡 3 — Medium |
| Slack | 24 hours | N/A | 🟢 4 — Lower |

**The key insight:** recovery priority isn't about what going down *feels* most disruptive in the moment — it's about actual business damage. GitHub outranks daily communication tools like Slack because losing in-progress code and CI/CD configuration has a longer tail of real damage than losing a day of chat messages, even though a Slack outage is more immediately noticeable.

## Skills demonstrated

- Setting specific, numeric recovery targets (RTO/RPO) instead of vague continuity statements
- Distinguishing RTO from Maximum Tolerable Downtime (MTD), and building deliberate margin between them
- Prioritizing systems by actual business impact and depth of damage, not surface-level disruption
- Closing the final gap identified across the whole GRC series, showing how a real GRC program builds iteratively

## Running it yourself

List an organization's critical systems, and for each one ask two questions: how long can the business tolerate this being down (RTO), and how much data loss is acceptable if it fails (RPO)? Set both numbers deliberately inside the absolute outer limit (MTD), then rank systems by real business damage — not by which one is most annoying to lose in the moment.
