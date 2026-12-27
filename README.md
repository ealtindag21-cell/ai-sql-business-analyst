# AI SQL Business Analyst (Natural Language to SQL + Automated Reporting)

An **Applied AI & Business Intelligence** CLI engine that translates plain-English executive questions into **safe, read-only SQL queries**, validates them against SQL-injection & destructive-command guardrails, executes them on SQLite, and automatically builds **executive Markdown reports & SVG charts**.

---

## Key Capabilities

* **Natural Language → SQL Semantic Planner:** Converts business questions (e.g., *"What is the lost ARR and churn rate by country?"*, *"Show the top 10 highest value at-risk active accounts in Ireland"*) into clean SQLite queries with automatic country/segment filtering.
* **Read-Only Security Guardrail:** Explicitly blocks `DROP`, `DELETE`, `UPDATE`, `INSERT`, `ALTER`, `PRAGMA`, and multi-statement queries before execution (verified automatically during every test run).
* **Automated Visual BI Output:** Generates clean executive SVG bar charts and a complete [`outputs/executive_report.md`](outputs/executive_report.md) without manual spreadsheet work.
* **Zero-Dependency Local Execution:** Runs on standard Python 3.10+ (`sqlite3`, `csv`, `json`, `re`) — zero external API keys required for local testing.

---

## Sample Auto-Generated Outputs

### Question: *"What is the lost ARR and churn rate by country?"*
![Lost ARR by Market](outputs/01_market_lost_arr.svg)

### Question: *"Which contract types and plan tiers have the highest churn?"*
![Contract Churn](outputs/02_contract_churn.svg)

---

## Run Locally

```bash
# Run full 4-question executive demo + guardrail check
python3 src/ai_analyst.py

# Or ask your own business question directly via CLI
python3 src/ai_analyst.py "Show top 10 at-risk active accounts in Ireland"
```

**Author:** Efe Altindag — BSc (Hons) Computer Science, University of the West of England (UWE Bristol)
