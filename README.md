# Esports Tournament Operations Dashboard (Excel)

A dynamic, multi-table Excel operations dashboard built to monitor live tournament schedule adherence, pre-match check-in risks, and technical broadcast delays in real time.

## Project Overview
- **Scope:** Live broadcast snapshot (`2026-11-29 18:00`) covering **40 matches** across **4 esports titles** (CS2, Valorant, Rocket League, PUBG Mobile), **20 teams**, and **15 technical incidents**
- **Stages Covered:** Group Stage, Quarterfinals, Semifinals, and Grand Final
- **Tool:** Microsoft Excel (Structured Tables, Dynamic Arrays, Conditional Formatting)

## Key Operational Insights
1. **Schedule Adherence (70% On-Time Start Rate):**
   Out of 30 completed/live matches, **21 started within the allowed buffer** while **9 exceeded the buffer**.
2. **Immediate Action Queue (6 Priority Matches):**
   - **2 Active Off-Air Delays:** `M-131` (PUBG Mobile — PC Hardware) and `M-132` (Rocket League — Broadcast Feed).
   - **4 Pre-Match Check-In Risks:** Upcoming matches across CS2, Valorant, Rocket League, and PUBG Mobile flagged before 19:30.
3. **Technical Downtime Analysis:**
   **15 logged incidents** generated **231 minutes of total downtime** (average **15.4 minutes/incident**), led by **Server Lag (4)**, **Audio & Comms (3)**, **PC Hardware (3)**, **Broadcast Feed (3)**, and **Anti-Cheat Client (2)**.
4. **Peak Match Delay:**
   `M-125` (CS2 Quarterfinal: Team Falcons vs. Natus Vincere) recorded the longest delay at **42 minutes** due to Server Lag.

## Workbook Architecture & Excel Features
- **`tbl_Teams`:** Team readiness, regions, and check-in status (updates propagate automatically).
- **`tbl_Matches`:** Schedule log with automated delay calculation, buffer classification, root-cause mapping, and priority scoring.
- **`tbl_Issues`:** Technical incident log linked to matches via `Match_ID`.
- **`Calc`:** Dedicated KPI and chart aggregation layer separating logic from presentation.
- **`Overview`:** Dark-mode executive dashboard featuring KPI status cards, a Playoffs Delay vs. Buffer chart, and a dynamic **Immediate Action Queue** powered by `SORT`, `FILTER`, `CHOOSE`, `XLOOKUP`, and `COUNTIFS`.

## Dashboard Preview
![Esports Tournament Operations Dashboard](dashboard.png)
