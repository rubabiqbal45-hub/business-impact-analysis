# Business Impact Analysis — Brightloop (Fictional SaaS Company)

**Company:** Brightloop — 50-person B2B SaaS startup. Critical systems evaluated: AWS infrastructure, customer database, GitHub, Slack, Google Workspace.
**Date:** 2026-12-06
**Context:** This closes the final gap flagged "Not Implemented" in the ISO 27001 Gap Assessment (Project 10, control #11 — Business Continuity / Disaster Recovery). It is the fifth and final project in the GRC series.

## 1. Purpose

A Business Impact Analysis (BIA) answers one question for every critical system a company depends on: *if this goes down, how long can the business actually survive without it, and how much data can we afford to lose in the process?* Without a BIA, "we should have backups" stays a vague feeling. With one, it becomes specific, defensible numbers that drive real decisions — what gets backed up, how often, and in what order systems get restored during an incident.

## 2. Key concepts used throughout

- **Critical system** — any system whose failure meaningfully disrupts the business, not just an inconvenience
- **RTO (Recovery Time Objective)** — the maximum acceptable length of time a system can be down before the impact becomes unacceptable to the business
- **RPO (Recovery Point Objective)** — the maximum acceptable amount of data loss, measured in time (e.g. "up to 1 hour of data loss is tolerable" means backups must run at least hourly)
- **MTD (Maximum Tolerable Downtime)** — the absolute outer limit before the damage becomes severe or irreversible (e.g. customer loss, legal exposure) — RTO should always be set well inside the MTD, never equal to it
- **Impact categories** — the different ways an outage actually hurts the business: revenue, customer trust, legal/compliance, and employee productivity
- **Recovery priority** — the order systems should be restored in during a real incident, which is not always "most important system first" — it's often "fastest win first" if that unblocks everything else

## 3. Business impact analysis

| System | What It Does | Impact if Down | MTD | RTO (Target) | RPO (Target) | Recovery Priority |
|---|---|---|---|---|---|---|
| Customer database (AWS RDS) | Stores all customer business-contact and usage data; core of the product itself | Product unusable for every customer; direct revenue loss; customer trust damage from first hour | 4 hours | 1 hour | 15 minutes | **1 — Highest** |
| AWS infrastructure (app servers, networking) | Hosts and serves the product application itself | Same as above — the product is the business | 4 hours | 1 hour | 15 minutes | **1 — Highest (tied)** |
| GitHub | Source code hosting, CI/CD pipeline | Engineering can't ship fixes or new code; existing product keeps running for customers in the short term | 2 days | 8 hours | 24 hours (last commit) | **2 — High** |
| Google Workspace | Email, calendar, internal documents | Internal communication and coordination slows significantly; customer-facing support email may be affected | 1 day | 8 hours | 24 hours | **3 — Medium** |
| Slack | Internal team communication | Internal coordination slows, but email and phone remain as a fallback | 2 days | 24 hours | N/A (no critical data stored) | **4 — Lower** |

## 4. Why the customer database and AWS infrastructure outrank everything else

These two are tied for highest priority because, for a SaaS company, **the product itself is the business** — every hour the application is down is an hour every single customer cannot use what they're paying for, and that damage compounds (lost trust, support tickets, and in extreme cases contract/SLA penalties) far faster than any internal tool going down. A 1-hour RTO is deliberately set well inside the 4-hour MTD, so there's real margin before the damage becomes severe — a plan that targets its RTO right at the edge of the MTD has no room for anything going wrong during the actual recovery.

## 5. Why GitHub outranks Google Workspace and Slack, even though it's "just a dev tool"

GitHub is ranked above the daily communication tools because its RPO requirement is much stricter in substance — losing commit history, in-progress code, or CI/CD configuration has a longer tail of damage (rebuilding lost engineering work) than losing a day of chat messages or email, even though a day without Slack *feels* more disruptive moment-to-moment. A BIA has to resist the instinct to prioritize whatever is most visibly annoying over what actually causes lasting harm.

## 6. Recommendations

1. Confirm actual AWS RDS backup frequency meets the 15-minute RPO target (point-in-time recovery, not just daily snapshots) — a target means nothing if the current backup configuration can't actually hit it.
2. Formally test a full recovery of the customer database and application stack at least annually, timing it against the 1-hour RTO — an untested recovery plan is a hope, not a plan (this ties back to the Backup gap flagged in the ISO 27001 Gap Assessment).
3. Confirm GitHub's built-in redundancy is sufficient, or add a periodic external mirror/export of repositories as a defense against account-level incidents (e.g. accidental deletion, compromised admin account).
4. Document a simple fallback communication plan (e.g. a phone tree or backup email list) for the rare case Slack *and* Google Workspace are both unavailable at once.

## 7. What this demonstrates

- Setting specific, numeric recovery targets (RTO/RPO) instead of vague continuity statements — the difference between a real BIA and a general "we care about uptime" document
- Correctly distinguishing RTO from MTD, and deliberately building margin between them rather than planning to the absolute limit
- Prioritizing systems by actual business impact and depth of potential damage, not by which outage would simply "feel" most disruptive in the moment
- Closing the final gap identified across the GRC series (ISO 27001 Gap Assessment → this BIA), demonstrating how a full GRC program is built iteratively, each project closing a gap the last one found
