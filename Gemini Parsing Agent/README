# Enterprise Exception Text-Parsing Agent & Analytical Data Pipeline

### 25-Column Few-Shot Gemini Extraction Schema · Data-Type & Normalization Rule Engine · Power Automate Text Staging · Human-in-the-Loop Validation · Master Excel Data Source

A complete unstructured-to-analytical data pipeline for mid-6-figure+ operational exceptions averaging low-8-figures in monthly adjustments. Power Automate stages incoming exception emails as text files; a Google Gemini agent, trained on historical writeups and governed by strict system instructions for data types, date and currency normalization, unique ID patterns, and service-line taxonomy, extracts **25 structured fields per case**; a human-in-the-loop checkpoint verifies the output before it is compiled into a centralized master Excel repository. That repository is the authoritative source for monthly reporting reviewed by Managing Directors, VPs, and senior executives, and it achieved **near-100% extraction accuracy**.

`Google Gemini` `Few-Shot Prompting` `Schema Extraction` `Power Automate` `Human-in-the-Loop` `Excel`

---

## At a Glance

| | |
|---|---|
| **My Role** | Lead AI Agent Developer & Data Pipeline Architect |
| **Financial Scale** | Mid-6-figure+ per case · low-8-figure monthly volume · 9-figure annual run rate |
| **Data** | 25-column structured schema compiled into a master data source |
| **Audience** | Monthly reporting reviewed by Managing Directors, VPs, and senior executives |
| **Key Result** | Near-100% extraction accuracy across all 25 fields |

---

## The Problem

When upstream exceptions caused **mid-6-figure+ account adjustments**, stakeholders sent freeform email writeups explaining what happened. Analysts had to manually pull **25 separate fields** out of each narrative (amounts, effective dates, unique IDs, impacted service lines) and type them into Excel.

That bottleneck delayed monthly reporting and slowed down root-cause mitigation planning.

## The Solution

### 1. Automated Text Staging
Microsoft Power Automate captures incoming exception emails and saves them as standardized `.txt` files for batch AI processing. *(See the companion project: [Power Automate Email Ingestion Flow](https://github.com/YOUR-USERNAME/power-automate-email-ingestion).)*

### 2. 25-Column Schema Engineering & Few-Shot Training
I built a Gemini text-parsing agent trained on historical writeups and governed by strict rules defining:
- Data types for every column
- Date and currency normalization
- Unique ID patterns
- Service-line taxonomy

### 3. Human-in-the-Loop QA & Data Source Compilation
A lightweight human verification step checks the output before it's compiled into a centralized, analytics-ready master Excel repository: the single source of truth for monthly reporting and trend analysis.

## How It Works

```mermaid
flowchart LR
    A[Exception email<br/>writeups] --> B[Power Automate<br/>.txt staging]
    B --> C[Gemini parsing agent<br/>25-column schema +<br/>few-shot examples]
    C --> D[Human-in-the-loop<br/>QA check]
    D --> E[(Master Excel<br/>data source)]
    E --> F[Monthly MD / VP<br/>reporting & trends]
```

## Results

- **Near-100% extraction accuracy across 25 columns:** few-shot training, deterministic formatting rules, and HITL review produced virtually error-free parsing.
- **Authoritative 8-figure monthly (9-figure annual) data source:** fragmented email narratives became a clean, governed dataset delivering reliable monthly insight to senior leadership.
- **Faster mitigation projects:** analyst time shifted from data entry to trend analysis, helping leadership scope new projects to prevent recurring exceptions.

## Tools Used

- **Google Gemini:** custom 25-column extraction agent, few-shot prompt engineering, normalization rules
- **Microsoft Power Automate:** automated email-to-text pipeline
- **Microsoft Excel:** structured 25-column master analytical data source
- **Human-in-the-Loop Validation:** QA governance layer

## Visuals

<!-- Save each screenshot into the images/ folder with the file name shown, then delete this comment. -->

### Agent Prompt & 25-Column Schema Rules
<!-- Snippet of the system instructions showing how amounts, dates, IDs and service lines are defined. -->
![Gemini agent schema rules](images/c1-schema-rules.png)

### 25-Column Structured Excel Output
<!-- Wide view showing one unstructured paragraph mapped across 25 columns. -->
![Structured Excel output](images/c2-excel-output.png)

### Pipeline Architecture
<!-- Diagram or sanitized view of .txt files → AI parser → HITL → master dataset. -->
![Pipeline architecture](images/c3-pipeline-architecture.png)

---

> 🔒 Confidential details have been removed. Data shown is sanitized or illustrative.

← [Back to my profile](https://github.com/YOUR-USERNAME)
