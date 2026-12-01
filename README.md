# HR Employee Attrition Analytics

**SkillCraft Technology | Data Analytics Internship | Task 03**

An interactive Tableau dashboard exploring employee attrition and workforce retention patterns using the IBM HR Analytics Employee Attrition & Performance sample dataset.

[**Explore the live Tableau dashboard**](https://public.tableau.com:9443/views/Book1_17961208052030/HREmployeeAttritionAnalytics?:language=en-US&:display_count=n&:origin=viz_share_link)

## Dashboard preview

![HR Employee Attrition Analytics dashboard](screenshots/dashboard.png)

## Project objective

Identify employee groups with elevated attrition rates and explore how department, age, overtime, job satisfaction, income and job role relate to employee departures.

## Key performance indicators

| Metric | Value |
|---|---:|
| Total employees | 1,470 |
| Employees who left | 237 |
| Attrition rate | 16.12% |
| Active employees | 1,233 |

## Dashboard features

- Four KPI cards and six analytical visualizations.
- Department and age-group comparisons.
- Overtime analysis, job satisfaction heatmap, income bands and job-role analysis.
- Six click-to-filter actions for interactive exploration. Select a chart mark to filter related views; clear the selection to reset.
- Dedicated dropdown filters and geographic analysis are not included.

## Key findings

| Segment | Employees leaving / total | Attrition rate |
|---|---:|---:|
| Sales department | 92 / 446 | 20.63% |
| Human Resources department | 12 / 63 | 19.05% |
| Research & Development | 133 / 961 | 13.84% |
| Age 18–25 | 44 / 123 | 35.77% |
| Overtime: Yes | 127 / 416 | 30.53% |
| Overtime: No | 110 / 1,054 | 10.44% |
| Monthly income below 3K | 113 / 395 | 28.61% |
| Monthly income 15K+ | 5 / 133 | 3.76% |
| Sales Representative | 33 / 83 | 39.76% |
| HR satisfaction level 1 | 5 / 11 | 45.45% |

Rates calculated from the included CSV. Younger employees, overtime workers and lower-income groups show elevated attrition. These are descriptive associations, not causal findings; small subgroups should be interpreted cautiously.

## Methodology

1. Import the HR dataset into Tableau.
2. Create calculated fields for employee counts, attrition rate, age groups and income bands.
3. Build six analytical worksheets and four KPI worksheets.
4. Assemble the dashboard and enable chart-based filter actions.
5. Publish the interactive dashboard to Tableau Public.

See [calculated fields](docs/calculated-fields.md) for formulas.

## Repository structure

```text
SCT_DA_3/
├── dashboard/
│   └── HR_Employee_Attrition_Analytics.twb
├── dataset/
│   └── HR-Employee-Attrition1.csv
├── screenshots/
│   └── dashboard.png
├── docs/
│   └── calculated-fields.md
└── README.md
```

## How to explore

Use the live Tableau link above for the easiest experience. For local editing, download the workbook and CSV and open the workbook in a compatible Tableau version. The uploaded TWB is not a packaged TWBX: it contains references to local CSV, extract and clipboard files from the authoring computer. Reconnecting the CSV and recreating extracts or the auxiliary clipboard source may be necessary. A packaged workbook exported from Tableau would improve offline portability.

## Dataset and tools

- IBM HR Analytics Employee Attrition & Performance sample dataset (1,470 records, 35 fields); the original download source was not recorded here.
- Tableau Public, CSV, GitHub.

**Author:** [Rishi Raj](https://github.com/Rishi-Raj25)
