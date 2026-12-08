# Dashboard-Project-using-Excel
# Interactive Sales Performance Dashboard (Excel)

An interactive Excel dashboard that tracks sales executives across 8 regions against their sales targets. It is designed so that even a non-technical person, such as a customer, can read it easily.
## Dashboard Preview
![Dashboard](dashboard%20image.png)

## Dashboard Features
- Region slicer to filter the whole dashboard by city (Chennai, Delhi, Mumbai, Nagpur, Patna, Pune, Ranchi, Surat)
- Checkboxes to switch between four dashboard views
- Top 5 and bottom 5 sales executives by Total Sales
- Target Hit % by sales executive
- Away From Target % by sales executive
- Interactive PivotCharts: bar chart, pie chart and line chart
- Macros to automate the dashboard
  
## Tools Used
- Microsoft Excel
- PivotTables and PivotCharts
- Slicers
- Form-control checkboxes
- VBA Macros
- Excel formulas

## Files Included
| File | Description |
|------|-------------|
| `Project using Excel.xlsm` | Completed Excel dashboard (macro-enabled) |
| `dashboard image.png` | Final dashboard preview |
| `raw_data-0001.jpg` | Source data preview |
| `README.md` | Project information |

## Dataset
Sales data for each sales executive across 5 days (Day1 to Day5), with columns for Emp Code, Sales Executive, Region, Total Sales, Target, Target Hit % and Away From Target %.
![Raw Data](raw_data-0001.jpg)
## My Approach
1. **Understood the data:** studied the columns, regions and what each metric means.
2. **Built the logic:** planned the calculations and views based on the end result needed.
3. **Applied formulas:** calculated Total Sales, Target Hit % and Away From Target %.
4. **Created reports:** built PivotTables, charts, slicers and checkboxes into one clean, easy-to-read dashboard.
## How to Use
1. Download `Project using Excel.xlsm`.
2. Open it in Excel and click **Enable Content** so the macros work.
3. Go to the **DASHBOARD** worksheet.
4. Click a region button to filter, and tick the checkboxes to show each view.
[Download the Excel Dashboard](Project%20using%20Excel.xlsm)

## Key Insights (Delhi region)
- **Top performer:** Anikuttan with 382 sales (76.4% of the 500 target), followed closely by Ritu Bhatnagar (371).
- **Lowest performer:** Praveen Kumar with 166 sales, which is 66.8% away from target.
- **Performance gap:** The top performer sold more than 2x the lowest performer, so there is a clear split between high and low performers.
- **No one hit the target:** Even the best executive was about 24% short, which suggests the target may be too high or the team needs more support.
