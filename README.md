# Manufacturing Performance Analytics System (Excel)

An end-to-end Excel project that turns raw plant data into KPIs, a dashboard and recommendations.

> **Note:** all data is **simulated**. The findings demonstrate the method, not a real plant.

![Dashboard](screenshots/dashboard.gif)

## Problem
Management sees missed targets, machine downtime, defects and fluctuating costs, but does not know which machines, shifts or products are responsible.

## Dataset
1 January to 31 December 2025: 10 machines, 3 production lines, 3 shifts, 6 products.

| Source | Content | Raw rows | Clean rows |
|---|---|---|---|
| production_monthly (12 CSVs) | Units and planned minutes per shift | 11,059 | 10,863 |
| quality.csv | Units inspected and defective | 11,059 | 10,863 |
| downtime.csv | Stoppages and reasons | 11,115 | 10,917 |
| machine_details.xlsx | Type, line, ideal rate | 10 | 10 |
| product_details.xlsx | Name, target per shift | 6 | 6 |
| cost.csv | Material, labour, overhead | 6 | 6 |

## Process
1. **Power Query:** appended the monthly files, trimmed and standardised machine IDs and shift labels, fixed date formats, removed duplicates and rows with missing values.
2. **Merging:** summed downtime by date, shift and machine and merged it into Production. Merged costs into Products.
3. **Data model:** Production, Quality and Downtime linked to Calendar, Machines, Shifts and Products.
4. **DAX:** built OEE, achievement, defect rate and scrap cost measures.
5. **Analysis:** PivotTables, descriptive statistics, correlation, regression and what-if Data Table.
6. **Dashboard:** KPI cards, six charts, slicers and a timeline.

![Data model](screenshots/data_model.png)

## KPI definitions
| KPI | Definition |
|---|---|
| Achievement | Units produced / target units |
| Availability | (Planned minutes - downtime) / planned minutes |
| Performance | Units produced / ideal units in running time |
| Quality rate | 1 - defect rate |
| Defect rate | Defective units / units inspected |
| OEE | Availability x Performance x Quality |
| Scrap cost | Units produced x defect rate x unit cost, by product |

## Results
| KPI | Value |
|---|---|
| Total production | 8,828,436 units |
| Achievement | 94.9% |
| OEE | 80.8% (availability 94.0%, performance 88.7%, quality 96.8%) |
| Defect rate | 3.16% |
| Estimated scrap cost | ₹2.42 crore |

## Key findings
1. **M07** has the lowest OEE (70.0%) and 22.2% of all stoppage minutes.
2. **Shift C** has a 4.09% defect rate, against about 2.7% for A and B.
3. **Downtime and output** move in opposite directions (r = -0.769, R² = 0.59): about 1.9 fewer units per downtime minute.
4. **Shaft Coupling, Bush, Flange and Gear Blank** missed target in all 12 months.
5. **Breakdowns** are the largest stoppage reason (about 32% of minutes).
6. The monthly defect rate rose from 2.77% in January to 3.54% in December.

## Scenarios
- 10% less downtime: about 55,972 extra units a year.
- 10% fewer defects: about ₹24.23 lakh saved a year.

## Recommendations
- Run a root cause study and preventive maintenance plan for M07.
- Review inspection, training and handover on shift C.
- Investigate Shaft Coupling bottlenecks and check whether its target is realistic.
- Track breakdowns and the defect trend monthly.

## Limitations
- Data is simulated, with patterns built in.
- Correlation does not prove cause.
- The scenario assumes recovered minutes produce at the average running speed.
- Defect rate comes from inspected samples.
- Downtime linked to production is 291,442 minutes; all records total 293,238. The gap belongs to shifts removed for missing unit counts.

## How to use
Requires Excel for Windows with Power Pivot. Open `Manufacturing_Analytics.xlsx` and use the slicers on the Dashboard. To refresh, first change the file paths in Power Query to your own `data` folder.
