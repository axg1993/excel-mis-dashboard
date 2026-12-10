# Call Center MIS Dashboard in Excel

An Excel management information system (MIS) dashboard for reviewing agent workload and customer activity. It brings shift-level working time, call volume, and break time into one reporting workbook.

![Dashboard preview showing working hours and customer-active share for eight sample agents](assets/dashboard-preview.png)

[Download the Excel demo](Excel_MIS_Dashboard_Demo.xlsx)

## What the dashboard shows

| Metric | How it is calculated |
| --- | --- |
| Working hours by agent | Sum of working hours across the agent’s shifts |
| Customer-active share | Total customer-active hours divided by total working hours for each agent |
| Attended calls | Total calls attended across the shifts in the demo |
| Break hours | Shift-level break duration available in the Summary sheet |

## Explore the workbook

1. Download the workbook and open it in Microsoft Excel. The **Dashboard** sheet opens first.
2. Compare the two charts to see which agents worked similar hours and how much of that time they spent active with customers.
3. Open **Summary** to filter the underlying shift records or edit the sample values. The dashboard formulas and charts update when the existing rows change.

The original project organized break, efficiency, and call-performance data into separate sheets, consolidated them into a summary, and used PivotTables and charts for working hours and customer activity. This portfolio demo recreates those two chart views with Excel formulas and 40 synthetic shift records. It uses a macro-free workbook.

**Portfolio project by Arunaday Gupta**
