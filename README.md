# Autonomous SEO  Agent 
**AI-Powered Search Analysis & Competitor Auditing Pipeline**

This project is an automated SEO monitoring system designed to track domain performance (specifically for Zomato) across high-intent keywords. It leverages a modern agentic workflow to transform raw search data into actionable strategic insights.

---

##  System Architecture

The pipeline follows a robust "Scrape-Transform-Analyze" workflow:

1. **Keyword Ingestion**: Fetches target search queries from a centralized Google Sheets dashboard.
2. **SERP Scraping**: Utilizes the **Serper.dev API** to retrieve live organic search engine results.
3. **Data Processing**: A custom **JavaScript** engine parses the JSON payload to identify Zomato's exact rank and pinpoint the top-ranking competitor for each query.
4. **Data Synchronization**: A **Merge Node** aligns the technical search data with the AI processing flow to ensure data integrity.
5. **AI Strategy Generation**: **LLaMA 3 (via Groq)** analyzes the relationship between Zomato and the market leaders, providing executive-level summaries for each keyword.
6. **Persistence**: Updates the Google Sheet with the live rank, top competitor URL, and AI-generated analysis.



---

##  Tech Stack

| Component | Technology |
| :--- | :--- |
| **Orchestration** | n8n |
| **LLM Engine** | Groq (LLaMA 3 8B) |
| **Search API** | Serper.dev |
| **Database** | Google Sheets API |
| **Logic** | Node.js (JavaScript) |

---

##  Setup & Installation

### 1. Prerequisites
* **n8n Instance**: (Self-hosted or Cloud)
* **API Keys**: 
    * [Serper.dev](https://serper.dev/) for real-time search data.
    * [Groq Cloud](https://console.groq.com/) for LLaMA 3 inference.
* **Google Cloud Console**: A Service Account with access to the Google Sheets API.

### 2. Google Sheets Setup
Create a spreadsheet named `SEO_Audit_Tracker` with the following columns:
`Keyword | Live_Rank | Top_Competitor | Analysis | Date_Checked`

### 3. Workflow Implementation
1. **Import**: Import the workflow JSON into n8n.
2. **Authentication**: Connect your credentials for Google, Serper, and Groq.
3. **Upsert Logic**: The Google Sheets node is configured to **Update** rows based on the `Keyword` column to maintain a clean, single-row-per-keyword dashboard.

---

##  Technical Features
* **Smart Rank Detection**: Logic handles "Not in Top 100" scenarios to identify visibility gaps.
* **Competitor Benchmarking**: Automatically extracts the #1 ranking URL to provide the LLM with context on who is currently winning the search intent.
* **Contextual Analysis**: Uses a custom-engineered prompt to ensure LLaMA 3 focuses on Zomato-specific market positioning.

---

##  Academic Context
**Project:** Final Year CSE Specialization (Data Science & AI)  
**Institution:** IIIT Ranchi  
**Focus:** Automating Digital Intelligence and Agentic AI Workflows.

---

