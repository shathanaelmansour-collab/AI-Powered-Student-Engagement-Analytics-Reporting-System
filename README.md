# AI-Powered Student Engagement Analytics & Reporting System

An end-to-end automated business intelligence workflow that transforms student engagement data into KPIs, visualizations, AI-generated insights, and a self-contained HTML report delivered by email.

## Project Overview

## 🌐 Live Dashboard

[View the Interactive Analytics Report](https://shathanaelmansour-collab.github.io/AI-Powered-Student-Engagement-Analytics-Reporting-System/Student_Engagement_Report.html)

This project combines traditional data analytics, generative AI, and workflow automation using n8n. The sample dataset contains 1,000 student records. The system monitors learning engagement, academic performance, recorded payments, subscription renewal, and data quality.

## Workflow Architecture

```mermaid
flowchart TD
    A[Google Sheets Trigger] --> B[Python: Data Cleaning]
    B --> C[Python: KPI Analysis]
    C --> D[Python: Chart Configuration]
    D --> E[QuickChart: Generate PNG Images]
    C --> F[Basic LLM Chain: Gemini AI]
    E --> G[Merge: Append]
    F --> G
    G --> H[JavaScript: Generate HTML Report]
    H --> I[Gmail: Send Report]
```

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| Google Sheets | Data collection |
| Python | Data cleaning, validation, KPI calculations and chart preparation |
| QuickChart API | Automated chart generation |
| Google Gemini AI | Analytical insights and business recommendations |
| JavaScript | Report assembly and binary image integration |
| HTML & CSS | Responsive dashboard design |
| Gmail | Automated email delivery |
| JSON | Data exchange between workflow nodes |

## Key Features

- Automated collection and cleaning of student records.
- Standardization of text, numeric values and dates; duplicate ID handling and validation flags.
- Dynamic engagement, academic, financial and retention KPIs.
- Generation of 13 chart configurations and PNG visualizations.
- AI-generated executive summaries, insights and recommendations.
- Self-contained HTML dashboard with embedded charts and browser-based PDF export.
- Automated report delivery as an email attachment.

## Sample KPI Results

| KPI | Result |
|---|---:|
| Total students | 1,000 |
| Total recorded payments | 595,400 |
| Average quiz score | 74.73% |
| Renewal rate | 53.6% |
| Non-renewal rate | 46.4% |
| Paying students | 600 |
| Average session time | 67.27 |
| Average videos watched | 52.49 |
| Average assignments submitted | 10.23 |

These figures describe the sample workflow output, not verified business performance. Currency and session-time units are unspecified.

## Data Visualizations

| Visualization | Chart type |
|---|---|
| Subscription distribution | Doughnut |
| Students by location | Horizontal bar |
| Gender distribution | Pie |
| Student renewal status | Doughnut |
| Paying vs. non-paying students | Pie |
| Academic performance overview | Bar |
| Student age distribution | Bar |
| Quiz score distribution | Bar |
| Monthly student enrollments | Line |
| Monthly recorded payments | Line |
| Session time vs. quiz score | Scatter |
| Videos watched vs. quiz score | Scatter |
| Data quality overview | Doughnut |

## AI-Powered Business Analysis

The Gemini-powered Basic LLM Chain is designed to interpret calculated KPIs and generate an executive summary, engagement and academic insights, financial and retention analysis, demographic and trend analysis, data quality warnings, and actionable recommendations. Its prompt instructs the model to use supplied data only and distinguish findings from hypotheses.

## Automated Reporting

The final JavaScript node combines the KPI summary, chart images and AI-generated analysis into `Student_Engagement_Report.html`. The report can be opened in a browser and printed or saved as a PDF. The Gmail node sends the HTML document as an attachment.

## Suggested Repository Structure

```text
ai-student-engagement-analytics/
├── README.md
├── workflow.json
├── dataset/       # Anonymized sample data
├── reports/       # Sample HTML report
├── screenshots/   # Workflow and dashboard screenshots
└── scripts/       # Optional standalone code extracts
```

## How to Run

1. Export the completed n8n workflow as `workflow.json` and import it into your n8n instance.
2. Connect Google Sheets and configure the source spreadsheet.
3. Configure Google Gemini and Gmail credentials in n8n.
4. Set the recipient email address and confirm the Gmail attachment field is `data`.
5. Verify that the LLM branch receives the single KPI report, the visualization branch generates chart images, and the Merge node uses Append mode.
6. Execute the workflow and verify the generated HTML report and email delivery.

## Data Quality and Limitations

- All 1,000 sample records were flagged for review by the current validation rules. Investigate the underlying issues before relying on financial or retention conclusions.
- KPI calculations describe the incoming batch. For complete periodic reports, retrieve the full dataset on each execution rather than relying on changed rows alone.
- Chart images are static PNGs, and AI-generated recommendations require human review.
- QuickChart and Gemini are external services; use only data authorized for external processing.
- Remove credentials, personal email addresses, private spreadsheet identifiers, pinned data and sensitive student information before publishing workflow exports or sample reports.

## Skills Demonstrated

Data analytics · Data cleaning and validation · Exploratory data analysis · Business intelligence · KPI development · Data visualization · REST API integration · Generative AI integration · Workflow automation · Automated reporting

## Future Improvements

- Scheduled daily or weekly full-dataset reporting.
- Interactive business intelligence dashboards.
- Automated data quality alerts and validation summaries.
- Student churn prediction and advanced statistical analysis.

