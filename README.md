# Event Operations Analytics Dashboard

Weekly operations analytics dashboard built with **MySQL 8.4**, **Power BI Desktop**, and **DAX** to track actual vs. planned spend, cost variance, incident counts, and budget anomalies.

## Preview
![Dashboard Preview](dashboard_preview.png.png)

## Key Features
- Connected Power BI to a MySQL `weekly_ops` view.
- DAX measures: `Cost Variance`, `Variance %`, and `Anomaly Flag`.
- Conditional red font formatting on positive variance rows in the alert table (e.g., Stage Setup and Catering).
- Interactive `operation_name` and `week_id` slicers with unsummarized `week_id` rows in the alert view.

## Files
- `event_ops_dashboard.pbix` — Power BI report file
- `dashboard_preview.png` — Exported dashboard screenshot
- `weekly_ops_view.sql` — MySQL view definition
