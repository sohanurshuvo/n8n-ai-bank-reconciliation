# 🤖 AI Bank Reconciliation Agent (n8n + Google Gemini)

An automated financial operations workflow built with **self-hosted n8n**, **Google Gemini API**, **Google Drive**, and **Google Sheets**. This agent eliminates manual bookkeeping effort by automatically matching bank statement CSV transactions against internal ledger records, flagging discrepancies, and updating reconciliation statuses in real time.

---

## 🚀 Key Features

- **Automated Ingestion:** Watches a designated Google Drive inbox folder for newly uploaded bank statement CSV files.
- **Intelligent Fuzzy Matching:** Uses **Google Gemini** to reconcile bank descriptions (e.g., `POS DEB 8821 AWS CLOUD SERVICES`) against internal vendor names (`Amazon Web Services`) within a 3-day date tolerance.
- **Exception & Discrepancy Detection:** Automatically categorizes transactions into `Matched`, `Discrepancy` (e.g., wire fee differences), or `Unmatched` (e.g., unauthorized ATM withdrawals) with plain-English `AI_Note` explanations.
- **Two-Way Sheet Sync:** Appends structured transaction logs to `Bank_Transactions` and automatically updates `Pending` statuses in `Internal_Ledger` with built-in error handling (`Continue on Fail`) for unmatched rows.
- **Zero SaaS Overhead:** Designed around free-tier and self-hosted architecture without recurring third-party subscription costs.

---

## 🛠️ Tech Stack

- **Orchestration:** n8n (Self-Hosted)
- **AI Reasoning Engine:** Google Gemini (`gemini-2.5-flash` / `gemini-3.5-flash-lite`)
- **Storage & Database:** Google Drive & Google Sheets
- **Data Transformation:** n8n Aggregate & JavaScript Code Nodes

---

## ⚙️ Workflow Architecture

1. **Google Drive Trigger:** Detects new `.csv` files in `Bank_Statements_Inbox`.
2. **Download & Extract CSV:** Downloads the binary file and parses rows into structured JSON items.
3. **Fetch Pending Ledger:** Queries `Internal_Ledger` in Google Sheets filtered by `Reconciled_Status = Pending`.
4. **Data Aggregation:** Bundles both `bank_rows` and `ledger_rows` into single payloads for full-context AI comparison.
5. **Google Gemini Analysis:** Compares amounts, dates, and merchant names to return a strict JSON reconciliation array.
6. **JavaScript Parser:** Cleans the AI JSON response and splits transactions into individual n8n items.
7. **Google Sheets Update:** Appends all analyzed rows to `Bank_Transactions` and updates matching `Tx_ID` records in `Internal_Ledger`.

---

## 📦 Setup & Installation

1. Download the workflow `.json` file from this repository.
2. Open your **n8n** instance and click **Import from File**.
3. Create a Google Sheet named `AI_Bank_Reconciliation` with two tabs:
   - `Internal_Ledger` (`Tx_ID`, `Date`, `Party_Name`, `Type`, `Amount`, `Reference_Note`, `Reconciled_Status`)
   - `Bank_Transactions` (`Bank_Tx_ID`, `Tx_Date`, `Raw_Description`, `Clean_Merchant`, `Debit_Amount`, `Credit_Amount`, `Match_Status`, `Matched_Ledger_ID`, `AI_Note`)
4. Connect your **Google Drive**, **Google Sheets**, and **Google Gemini API** credentials in the respective nodes.
5. Upload a sample bank statement `.csv` file to your watched Google Drive folder and activate the workflow.

---

## 📸 Screenshots

*(Upload your n8n canvas and Google Sheets output screenshots to this repository to display them here)*
