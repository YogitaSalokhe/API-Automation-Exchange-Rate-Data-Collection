# 📊API Automation: Exchange Rate Data Collection
🔹 Project Overview

This project automates the collection of real-time currency exchange rates and stores them in Google Sheets for easy access, reporting, and analysis.

Using ExchangeRate-API and Make (formerly Integromat), the workflow fetches exchange rates at scheduled intervals and automatically updates the Google Sheet, eliminating manual effort.

# 🚀 Tech Stack

ExchangeRate-API → Provides real-time currency exchange rates

Make (Integromat) → Workflow automation platform

Google Sheets API → Destination for storing and visualizing collected data

# ⚙️ Workflow Steps

API Call → Make sends a GET request to ExchangeRate-API.
Google Sheets Update → Rates are appended/updated in the target Google Sheet.

# 📂 Example Workflow Diagram
[HTTP GET: ExchangeRate-API] → [Google Sheets: Insert Row]
<img width="1887" height="953" alt="Screenshot 2025-09-18 143143" src="https://github.com/user-attachments/assets/9e8c0681-bc71-48e9-bd66-d262cce6fff6" />

# 📝 Sample API Request
GET https://v6.exchangerate-api.com/v6/YOUR_API_KEY/latest/USD

# 📊 Google Sheet Output Example:
<img width="948" height="511" alt="Screenshot 2025-09-18 143319" src="https://github.com/user-attachments/assets/4992bb3d-9f1c-4e20-bd05-331918205d3a" />

# ✅ Key Benefits

- Automated exchange rate tracking
- No manual intervention required
- Scalable & customizable for multiple currencies
- Data stored in Google Sheets for easy analysis & sharing
