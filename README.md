# ai-data-analyst-agent
An automated AI-powered daily sales analytics agent built using n8n, JavaScript, Google Sheets, Gemini AI and Telegram.  
# AI-Powered Daily Sales Intelligence Agent

An automated AI Data Analyst Agent built using **n8n, JavaScript, Google Sheets, Gemini AI and Telegram**.

## Project Overview

This project automates daily sales reporting by collecting sales data, calculating business KPIs, identifying unusual revenue changes and generating AI-powered business insights.

Instead of manually preparing daily reports, the agent processes sales data and delivers an analytical summary with a revenue comparison chart through Telegram.

## Business Problem

Businesses need to monitor daily sales performance, identify revenue fluctuations and understand which cities and product categories contribute most to revenue.

Manual reporting takes time and makes it difficult to identify unusual changes quickly.

## Solution

Developed an automated analytics workflow that:

1. Retrieves sales data from Google Sheets.
2. Processes CSV data using JavaScript.
3. Calculates revenue, order count and Average Order Value (AOV).
4. Compares daily revenue with the previous day.
5. Compares performance against the same weekday over the previous four weeks.
6. Identifies unusual revenue changes using configurable alert thresholds.
7. Generates city-wise revenue comparison charts.
8. Uses Gemini AI to generate business-friendly insights.
9. Delivers automated reports and visualizations through Telegram.

## Technology Stack

- n8n – Workflow automation
- JavaScript – Data processing and KPI calculations
- Google Sheets – Sales data source
- Gemini AI – Business insights generation
- QuickChart – Chart visualization
- Telegram Bot API – Automated report delivery

## Key Analytics

- Total Revenue
- Total Orders
- Average Order Value (AOV)
- Day-over-day Revenue Growth
- Revenue Change vs Historical Normal
- Top Performing City
- Top Revenue Category
- City-wise Revenue Analysis
- Automated Revenue Alerts

## Workflow Architecture

Google Sheets → HTTP Request → JavaScript Analytics → Gemini AI → Telegram

The JavaScript node performs all numerical calculations. Gemini AI interprets the calculated results and generates concise business insights.

## Screenshots

Add your workflow overview, sales chart, Telegram report and successful execution screenshots in the `screenshots/` folder.

## Project Learning Outcomes

- Building automated data analytics pipelines.
- Performing business KPI calculations using JavaScript.
- Applying historical comparisons and threshold-based anomaly alerts.
- Integrating generative AI into analytics workflows.
- Automating business reporting using Telegram.
- Designing end-to-end analytics automation.

## Future Improvements

- Weekly and monthly performance reporting.
- Product-level sales analysis.
- Advanced anomaly detection.
- Interactive business dashboards.
- Automated report scheduling.

## Author

**Shreyas Sarawade**

Aspiring Data Analyst | Data Analytics | AI & Workflow Automation

[LinkedIn](https://linkedin.com/in/shreyas-sarawade-74a609430) | [GitHub](https://github.com/shreyasdatalab-dotcom)
