# Automated Sales Intelligence (n8n)

An end-to-end AI automation workflow built in **n8n** that turns raw Excel sales data into actionable executive reports—complete with deterministic JavaScript calculations, Google Gemini insights, and human-in-the-loop Gmail approval.

## How It Works
1. **Schedule Trigger:** Runs the automation automatically on a recurring schedule.
2. **Google Drive (Download File):** Fetches the latest Excel sales spreadsheet (`sales_data.xlsx`).
3. **Extract from File:** Parses the `.xlsx` rows into structured JSON data.
4. **Code (JavaScript):** Computes exact metrics with zero AI math hallucinations:
   - Total Orders, Total Revenue, and Total Profit
   - Top-Selling Product (by units sold and total revenue)
   - Highest and Lowest Performing Sales Regions
5. **AI Agent (Google Gemini):** Generates a clean executive summary and tailored growth recommendations based on the verified numbers.
6. **Gmail (Human-in-the-Loop Approval):** Emails the draft report to the reviewer with **Approve** and **Decline** buttons.
7. **Gmail (Final Delivery):** Automatically sends the finalized, plain-text report to stakeholders once approved.

## Setup Instructions
1. Download `Automated_Sales_Intelligence.json` from this repository.
2. In n8n, open a new workflow, click the **`...`** menu, and select **Import** → **From File**.
3. Connect your **Google Drive**, **Google Gemini**, and **Gmail** credentials.
4. Update the reviewer and recipient email addresses in the Gmail nodes, then click **Publish**.
