# Outbound SDR Cadence & Attribution Dashboard (Power BI)

## Overview
An end-to-end Power BI reporting solution built from exported Salesforce cadence, engagement, and opportunity records. Designed to track outbound prospecting volume, email/call engagement efficiency, pipeline attribution, and deal conversion velocity across an SDR team.

*Note: All third-party company names, coworker names, and corporate branding have been anonymized/blurred in the public screenshots to protect confidential CRM data.*

## Data Model Architecture
* **Central Table (`Cadence_Tracker`):** Core table holding lead IDs, assignees, cadence names, and completion statuses.
* **Activity Fact Table (`Lead_Engagements`):** Tracks call outcomes (left voicemail, not interested, meaningful connects) and email engagement (sent, opened, clicked, replied, bounced, OOO).
* **Opportunity Bridge (`Bridge_Cadence_Opportunities`):** Links converted opportunities, revenue amounts, creation/conversion dates, and conversion speed buckets (`0–7 Days`, `8–14 Days`, `15–30 Days`, `31+ Days`).
* **Relationships:** Connected via `1:*` relationships (`Lead ID`) to support cross-filtering across activity, engagement, and revenue without flattening the dataset.

## Key DAX Measures
* **Volume & Conversion:** `Total Leads`, `Total Enrolled Leads`, `Cadence Converted Opps`, `Cadence Opp Conversion %`
* **Channel Attribution:** `Opps Sourced from Email` and `Opps Sourced from Calls` (using `CALCULATETABLE`, `REMOVEFILTERS`, and `TREATAS` to isolate multi-touch engagement)
* **Velocity & Revenue:** `Total Opportunity Amount` (`SUMX` over distinct accounts), `Avg Days to Convert` (`AVERAGEX`)
* **Engagement Efficiency:** `Total Emails Sent`, `Total Emails Replied`, `Email Reply Rate %`, `Cadence Connected Leads`

## Dashboard Highlights
* **Executive KPI Overview (`PowerBI_Dashboard.jpg`):** Tracks `8K` total leads, `11` converted opportunities (`0.14%` conversion rate), `$480K` in attributed opportunity pipeline, `3K` calls, and `6K` emails alongside rep-level call and email breakdowns.
* **Conversion Velocity & Attribution (`PowerBI_Dashboard2.jpg`):** Includes a dynamic rep slicer, converted opportunity table, conversion speed bucket bar chart (`OB Days to Convert`), and monthly `Avg Days to Convert` combo trend.

## Portfolio Screenshots
* `PowerBI_Dashboard.jpg` — Executive KPI summary and rep activity tables (anonymized).
* `PowerBI_Dashboard2.jpg` — Converted opportunities, speed-to-convert buckets, and monthly trend (anonymized).
* `PowerBI_Relationship.png` — Data model relationship diagram.
* `PowerBI_DAX.png` — Full catalog of saved DAX measures extracted via `INFO.MEASURES()`.
* `PowerBI_EvaluateDAX.png` — DAX Query View script used to document model expressions.
<img width="2920" height="1648" alt="PowerBI_Dashboead2" src="https://github.com/user-attachments/assets/9eb87ee4-43e2-4784-8b33-e8dcdbf1436d" />
  
<img width="2932" height="1639" alt="PowerBI_Dashboad" src="https://github.com/user-attachments/assets/bb57d76f-92d7-4062-ada4-cd39c2d4bf00" />
<img width="680" height="300" alt="PowerBI_Relationship" src="https://github.com/user-attachments/assets/329f1c5b-6526-4854-a63a-3e3519e277c5" />
<img width="1672" height="392" alt="PowerBI_DAX" src="https://github.com/user-attachments/assets/967569f4-6229-4d89-8c3e-49225e48c2f9" />
<img width="330" height="151" alt="PowerBI_EvaluateDAX" src="https://github.com/user-attachments/assets/ff87877e-63b0-4a3d-a41e-126901c13990" />


