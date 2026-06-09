# Recruitment Analysis — Power BI Dashboard

## Project Overview
A 3-page Power BI dashboard analyzing the full recruitment 
funnel from open positions through interviews to hires, 
with an original recruiter performance analysis page.

**Tool:** Power BI Desktop  
**Dataset:** Recruitment dataset (173 positions, 1,730 applications)  
**DAX Techniques:** Time intelligence · Disconnected tables · 
USERELATIONSHIP · Cumulative TD measures

---

## Dashboard Pages

### Page 1 — Positions
Tracks open positions, hiring status by business unit, 
and cumulative hiring progress week by week.

<img width="1219" height="685" alt="page1_positions" src="https://github.com/user-attachments/assets/1517c5e2-849e-4e63-92f9-cfc52ad292ac" />


### Page 2 — Interviews  
Analyzes the application-to-hire funnel by candidate 
source and tracks individual candidate pipeline status.

<img width="1207" height="673" alt="page2_interviews" src="https://github.com/user-attachments/assets/b28becab-49b5-4b90-a834-ce98b1c995a6" />


### Page 3 — Recruiter Performance *(original analysis)*
Built independently to answer: which recruiter delivers 
results, which candidate source converts best, and how 
workload was distributed over time.

<img width="1180" height="670" alt="page3_recruiter_performance" src="https://github.com/user-attachments/assets/f43677e7-c9b0-4aa2-b2ff-9aee5ce61ad1" />


### Data Model
<img width="524" height="324" alt="data_model" src="https://github.com/user-attachments/assets/50b8a626-3ce3-49f7-99c8-892379d4e1a1" />


---

## Key Findings

| Finding | Number |
|---|---|
| Total positions tracked | 173 |
| Overall hiring completion rate | 89% |
| Top performing recruiter | Fritz Summer — 93% completion |
| Best candidate source by conversion | Employee Referral — 36% |
| Worst converting source (highest volume) | LinkedIn — 4.48% |
| Hardest department to fill | Strategic & Reputation Risk — 300 avg days |

**Headline insight:** Employee referrals convert to hires 
at 36% — 8x better than LinkedIn (4.48%) despite LinkedIn 
generating nearly 3x more applications. Volume and quality 
are completely disconnected by source.

---

## DAX Techniques Used

| Technique | Purpose |
|---|---|
| `FILTER(ALL('Calendar'), Date <= [As On Date])` | Cumulative TD measures independent of slicer |
| `USERELATIONSHIP` | Activating inactive Joining Date → Calendar relationship for Hires TD |
| Disconnected Calendar table | "As of period" date selector without filtering the model |
| `DIVIDE` with zero-division handling | All rate calculations |
| `TOPN` | Dynamic Top Recruiter card |
| `AVERAGEX` | Average open days per department |

---

## Data Model
- **Position** (dimension) → connected to **Interview** (fact) via Req ID
- **Calendar** → connected to Interview via 1st Connect Date (active)
- **Calendar** → connected to Interview via Joining Date (inactive — activated in Hires TD via USERELATIONSHIP)
- **Disconnected Cal** → no relationships — used only via DAX measures for period selection
- **Status Sort Order** → controls interview status display order
- **Measures_** → all DAX measures stored separately

