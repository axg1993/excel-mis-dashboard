# Call Center MIS Dashboard in Excel

A macro-enabled Excel management information system (MIS) dashboard for reviewing call center workload and customer activity. It consolidates break, efficiency, and call performance data into a summary sheet and two PivotCharts.

![Preview of working hours and customer activity using the workbook's synthetic data](assets/dashboard-preview.png)

[Download the macro-enabled Excel workbook](Excel_MIS_Project1.xlsm?raw=true)

## Explore the workbook

1. Download the workbook and open it in the desktop version of Microsoft Excel. Review the file and follow Excel's prompts if you choose to enable its VBA macros.
2. Open **Sheet1**, the dashboard tab. Use the show/hide controls to toggle the charts and the spinner controls to adjust the PivotTable reports.
3. Open **Summary** to see the consolidated data and formulas. The **Break**, **Efficiency**, and **Overall Performance** sheets contain the underlying sample records.

| Dashboard view | Measure |
| --- | --- |
| Working hours | Total working time per agent across the underlying records |
| Customer activity | Sum of the source field `Active With Cust.` per agent, as displayed by the original PivotTable |

The workbook retains the original VBA project, PivotTables, PivotCharts, and controls. The public workbook uses synthetic agent identifiers and performance values.

**Portfolio project by Arunaday Gupta**
