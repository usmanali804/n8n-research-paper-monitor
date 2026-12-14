# Automated Research Paper Monitor (n8n Pipeline)

[![n8n](https://img.shields.io/badge/Platform-n8n%20Self--Hosted-EA4B71?style=flat-square&logo=n8n)](https://n8n.io/)
[![CrossRef API](https://img.shields.io/badge/Data%20Source-CrossRef%20REST%20API-0369A1?style=flat-square)](https://api.crossref.org/)
[![Google Sheets](https://img.shields.io/badge/Storage-Google%20Sheets-34A853?style=flat-square&logo=googlesheets)](https://docs.google.com/spreadsheets)
[![Gmail](https://img.shields.io/badge/Alerts-Gmail%20OAuth2-EA4335?style=flat-square&logo=gmail)](https://mail.google.com)

An end-to-end automated ETL (Extract, Transform, Load) and real-time alerting pipeline built with **n8n** (`PBL_Project`). The workflow automatically queries the CrossRef REST API on a daily schedule for Machine Learning research papers, normalizes bibliographic metadata, filters for recent publications (`Year >= 2020`), archives qualifying records in **Google Sheets**, and dispatches email notifications via **Gmail**.

---

## Project Metadata

* **Author:** Muhammad Usman (`132253082`)
* **Program:** BS-ISTM — National College of Business Administration & Economics (NCBA&E), Lahore
* **Use Case:** Option A — Automated Research Paper Monitor
* **Workflow Engine:** n8n (Self-Hosted Docker Environment)

---

## System Architecture & Data Flow

The system consists of two decoupled workflows: a primary scheduled data pipeline (`PBL_Project`) and an automated fault-monitoring workflow (`Error_Alert_Handler`).

```text
┌──────────────────┐     ┌─────────────────────────────┐     ┌─────────────────────────┐
│ Schedule Trigger │────▶│ HTTP Request: CrossRef API  │────▶│ Split Out: message.items│
│  (Daily 1-Day)   │     │ (query=machine+learning)    │     │  (1 Payload → 5 Items)  │
└──────────────────┘     └─────────────────────────────┘     └────────────┬────────────┘
                                                                          │
                                                                          ▼
┌──────────────────┐     ┌─────────────────────────────┐     ┌─────────────────────────┐
│   Gmail Alert    │◀────│ Google Sheets: Append Row   │◀────│   Filter: Year >= 2020  │
│ (OAuth2 Message) │     │ (ML_Research_Papers/Sheet1) │     │  (5 Items → 2 Kept)     │
└──────────────────┘     └─────────────────────────────┘     └────────────┬────────────┘
                                                                          ▲
                                                                          │
                                                             ┌─────────────────────────┐
                                                             │       Edit Fields       │
                                                             │ (Title,Year,Author,Link)│
                                                             └─────────────────────────┘

                         ┌─────────────────────────────┐     ┌─────────────────────────┐
                         │ Error Trigger (On Failure)  │────▶│ Gmail Diagnostic Alert  │
                         │  (Linked Error Workflow)    │     │  (Error_Alert_Handler)  │
                         └─────────────────────────────┘     └─────────────────────────┘
```

### Node-by-Node Pipeline Breakdown

| Stage | Node Name | Configuration & Logic | Data Transformation |
| :--- | :--- | :--- | :--- |
| **1. Trigger** | **Schedule Trigger** | Configured to execute automatically on a daily interval (1-day cycle). | Emits execution timestamp to initiate the pipeline with zero manual steps. |
| **2. Ingestion** | **HTTP Request** | `GET https://api.crossref.org/works?query=machine+learning&rows=5` | Retrieves 1 JSON payload containing `message.items` (5 raw scholarly records). |
| **3. Splitting** | **Split Out** | Splits the nested `message.items` array into discrete workflow items. | Expands 1 batch payload into 5 individual paper objects. |
| **4. Mapping** | **Edit Fields** | Maps nested API paths into a flat schema: `Title`, `Year`, `Author` (fallback `'Unknown'`), and `Link` (DOI URL). | Standardizes 5 raw objects into uniform 4-field records. |
| **5. Filtering** | **Filter** | Evaluates numeric condition `Number($json.Year) >= 2020` (`Kept` branch). | Discards older publications, passing 2 qualifying recent papers downstream. |
| **6. Storage** | **Google Sheets** | Appends mapped columns (`Title`, `Year`, `Author`, `Link`) into `ML_Research_Papers` (`Sheet1`) via OAuth2. | Persists 2 structured rows in the cloud spreadsheet. |
| **7. Alerting** | **Gmail** | Sends formatted text email (`New ML Research Paper: {{ $json.Title }}`) containing author, year, and DOI URL. | Delivers 2 real-time email notifications to the researcher's inbox. |

---

## Execution Proof & Verification

Production execution (`ID#21`, completed in `9.454s`) verified deterministic item flow across all seven nodes (`1 item → 5 items → 5 items → 2 items → 2 rows appended → 2 emails sent`):

![n8n Workflow Execution](results/n8n_Executions.png)

### Sample Verified Output (`ML_Research_Papers`)

| Title | Year | Author | Link |
| :--- | :--- | :--- | :--- |
| Optimization and Machine Learning | 2022 | Unknown | `https://doi.org/10.1002/9781119902881` |
| Why Use Automated Machine Learning? | 2021 | Larsen | `https://doi.org/10.1093/oso/9780190941659.003.0001` |

---

## Security & Fault Tolerance

* **OAuth 2.0 Credential Scoping:** Both Google Sheets and Gmail integrations authenticate via a dedicated Google Cloud Console OAuth 2.0 client (`n8n-pbl`) with scoped permissions (`spreadsheets`, `drive.file`, and `gmail.send`), eliminating hardcoded credentials.
* **Automated Error Alerting (`Error_Alert_Handler`):** A secondary published workflow using an **Error Trigger** node is linked in `PBL_Project` settings. If any node encounters an API timeout, rate limit, or schema error, `Error_Alert_Handler` captures `$json.workflow.name`, `$json.execution.lastNodeExecuted`, and `$json.execution.error.message` and emails an immediate diagnostic report.

---

## Repository Structure

```text
n8n-research-paper-monitor/
├── README.md
├── workflows/
│   └── PBL_Project.json
├── docs/
│   └── Automated_Research_Paper_Monitor_Design_Document.pdf
└── results/
    ├── n8n_Executions.png
    ├── ML_Research_Papers_Sheet1.csv
    └── Gmail_Notification_Proof.pdf
```

* **[`workflows/PBL_Project.json`](workflows/PBL_Project.json):** Exported n8n workflow JSON (ready to import directly into any n8n instance).
* **[`docs/Automated_Research_Paper_Monitor_Design_Document.pdf`](docs/Automated_Research_Paper_Monitor_Design_Document.pdf):** Full system design document and architectural report.
* **[`results/ML_Research_Papers_Sheet1.csv`](results/ML_Research_Papers_Sheet1.csv):** Exported dataset of filtered publications logged by the pipeline.
* **[`results/Gmail_Notification_Proof.pdf`](results/Gmail_Notification_Proof.pdf):** Proof of automated email alert delivery.

---

## How to Run Locally

1. **Launch n8n via Docker:**
   ```bash
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. **Import the Workflow:**
   * Open `http://localhost:5678` in your browser.
   * Create a new workflow, click the top-left menu (`...`) → **Import from File**, and select `workflows/PBL_Project.json`.
3. **Configure OAuth2 Credentials & Activate:**
   * Attach your **Google Sheets OAuth2** and **Gmail OAuth2** credentials to their respective nodes.
   * Click **Publish** at the top right to enable daily automated runs.