# Clients Operations Dashboard — Real Estate CRM Analytics

> **Power BI dashboard built for a real estate client on Upwork, translating raw CRM data into an end-to-end view of the sales funnel, client lifecycle, and sales rep performance.**
> *Preview version uses anonymized dummy data.*

---

## Dashboard Preview

| Operations Overview | Trends & Responsiveness |
|---|---|
| ![Overview Page](./screenshots/overview.png) | ![Trends Page](./screenshots/trends.png) |

| Sales Rep Performance | Drop-off Analysis |
|---|---|
| ![Rep Performance Page](./screenshots/rep_performance.png) | ![Dropoff Page](./screenshots/dropoff.png) |

---

## Project Overview

The client managed a real estate sales team and needed visibility into how leads were moving through their pipeline — and where they were falling off. The CRM data existed, but lacked structure for decision-making.

I collaborated with the client to define the right business questions, designed the data model from scratch, and built a multi-page dashboard that gives both managers and reps a clear operational picture.

---

## Dashboard Pages

### 1. Operations Overview
The executive-level view. Tracks the big-picture KPIs and shows where clients stand at any point in the funnel.

- Total interactions, answered rate, active funnel size
- Client segmentation: High Potential, Low Potential, Fresh, Cold, Dead-end
- Full funnel visualization from First Contact → Reservation → Meeting → Done Deal
- Sales pipeline current status breakdown

### 2. Trends & Responsiveness
Focuses on how the funnel is evolving and when clients are most reachable.

- Time-series trends for critical funnel stages (answered rate, cancellations, reservations)
- Client responsiveness by weekday — useful for outreach timing decisions
- Trend comparison across selected time periods

### 3. Sales Rep Performance
Individual rep scorecards within a shared pipeline view.

- Per-rep breakdown: clients in funnel, stage distribution, progress rate
- Client status per rep (High Potential, Low Potential, Fresh, Cold, Dead-end)
- Top 3 cancellation reasons per rep
- Answered vs. not-answered breakdown per rep

### 4. Drop-off Reason Analysis
Cancellations broken down by *where* in the journey they happened.

- Drop-offs at First Interaction vs. Mid-Journey vs. Late Stage
- Top cancellation reasons ranked and quantified at each funnel stage
- Average days to mid-journey cancellation (a proxy for client engagement depth)
- Ghosting and no-response tracking

---

## Data Model

The model follows a **star schema** design with 1 fact table and 6 dimension tables, plus calculated helper tables to power complex DAX logic.

**Source data:** a single Excel workbook (`sales_v2_report_clients_main_*.xlsx`) with a `fact_stages_timeline` sheet as the primary input. Power Query handles ingestion, type casting, stage normalization, and surrogate key joins before the data reaches the model.

```
sales_v2_report_clients_main.xlsx  ← Raw CRM export (Excel input)
    │   sheet: fact_stages_timeline
    ▼
Fact_interactions          ← Core transactional data (one row per interaction)
    │
    ├── Dim_clients        ← Client attributes
    ├── Dim_sales_rep      ← Rep details
    ├── Dim_stages         ← Funnel stage definitions
    ├── Dim_projects       ← Property/project info
    ├── Dim_channel        ← Lead source / contact channel
    ├── Dim_cancel_reason  ← Cancellation reason lookup
    └── Calendar           ← Date table (DAX calculated)
```

**Calculated helper tables** (prefixed `__`) were created to isolate complex filter contexts for accurate aggregation:

- `__clients_answered_not_cancelled` — active clients in funnel
- `__clients_answered_and_cancelled` — churned clients (answered then cancelled)
- `__interactions_answered_not_cancelled` — active-funnel interaction counts
- `__interactions_answered_all` — all responded interactions
- `_#no_answers` — ghosted / no-response interactions
- `_#cancellations` — all cancellation records
- `__measure_interactions_active` / `__measure_clients_active` — measure bridge tables
- `WeekdayOrder` — sorted weekday table for responsiveness analysis

---

## DAX Measures

Key measure groups:

**Funnel Volume**
`ALL Interactions` · `Answered Interactions` · `Answered Not Cancelled Interactions` · `ALL Clients`

**Client Status Segmentation**
`High potential` · `Low potential` · `Fresh Clients` · `Cold Clients` · `Dead-end Clients` · `In Funnel` · `No Response`

**Funnel Stage Tracking**
`Reservation` · `Meeting` · `Following` · `Done deal` · `Core Stages percentages`

**Cancellation Analysis**
`First Call Cancellation` · `Mid-Journey Cancellation` · `Justified Cancellation` · `Total Ghosting`
`Cancellation Reason 1/2/3` · `Top 3 Cancellation Reasons %` · `AVG Mid-Journey Cancellations days`

**Answered & Cancelled Breakdown**
`Cancellations Answered Interactions` · `Cancellations Answered` · `Answered Clients` · `Answered Not Cancelled Clients`

---

## Technical Stack

| Tool | Usage |
|---|---|
| **Power BI Desktop** | Report development, data modeling |
| **Power Query (M)** | Data ingestion and transformation |
| **DAX** | All business logic and KPI calculations |
| **Star Schema** | Data model architecture |

---

## Design Decisions

- **Client-centric model:** The data model is organized around the client entity, not the interaction. This keeps the KPIs meaningful at the business level (e.g., "clients in funnel" vs. "rows in pipeline").
- **Calculated tables for filter isolation:** Rather than relying on complex CALCULATE/FILTER patterns on every measure, dedicated calculated tables were used to pre-isolate key populations. This improves both measure readability and query performance.
- **Narrative-led visuals:** Visual layout and color hierarchy were intentionally designed to guide the reader's eye through the most important information first, minimizing cognitive load.
- **Minimal design language:** Kept visual noise low to improve information absorption, while using selective color emphasis to signal importance.

---

## Repository Contents

```
├── README.md
├── ClientsOperationsDashboard.pbix        ← Power BI file (dummy data)
├── sales_v2_report_clients_main.xlsx      ← Excel source data (dummy data)
├── stages.xlsx                            ← Excel source data (dummy data)
└── screenshots/
    ├── overview.png
    ├── trends.png
    ├── rep_performance.png
    └── dropoff.png
```
