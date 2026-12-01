# Event-Driven Email Ingestion & AI Extraction Pipeline

### Outlook Event Trigger · HTML-to-Text Parsing · OneDrive File Staging · Gemini Multi-Case Boundary Detection · Structured Excel ETL

An automated extract-transform-load system for emailed enterprise account-adjustment reports (low-8-figure monthly volume, 9-figure annual). A Power Automate cloud flow fires when a report arrives, strips the HTML, writes the body to a `.txt` staging file in OneDrive, and routes the source email to a "Done" archive. A Gemini model trained on six months of historical cases then detects the boundaries between individual cases inside multi-case emails and maps each one to a row in a standardized Excel schema that feeds executive charts for Managing Directors and VPs. It cut per-case processing time by **93%+** (from about 15 minutes) and handles volume spikes with zero added manual effort.

`Microsoft Power Automate` `Outlook` `OneDrive` `Google Gemini` `Excel` `ETL Automation`

---

## At a Glance

| | |
|---|---|
| **My Role** | Lead Builder & Workflow Automation Architect |
| **Volume** | 7–12 complex enterprise adjustment cases per month · low-8-figure monthly (9-figure annual) volume |
| **Audience** | Output feeds executive charts reviewed by Managing Directors and VPs |
| **Key Result** | Processing time cut from ~15 minutes per case to about 1 minute (93%+ reduction) |

---

## The Problem

Emailed reports of enterprise account adjustments arrived as dense narrative paragraphs. Each case took **about 15 minutes** to read, interpret, and type into Excel.

That manual extract-transform-load (ETL) work was tedious, couldn't keep up during volume spikes, and risked transcription errors in data used for executive visuals.

## The Solution

### 1. Event-Driven Power Automate Flow
When a report email arrives, the flow automatically:
1. Strips the HTML formatting
2. Saves the raw body text as a `.txt` staging file in OneDrive
3. Moves the source email to a "Done" archive folder

### 2. AI-Assisted Text Extraction (Google Gemini)
A Gemini model trained on **6 months of historical cases** identifies where each individual case begins and ends, even when one email contains several.

### 3. Unstructured-to-Structured Excel Transformation
Staged text files become distinct case rows mapped to a standard Excel schema, ready to append to the master reporting dataset.

## How It Works

```mermaid
flowchart LR
    A[New report email<br/>arrives in Outlook] --> B[Power Automate:<br/>HTML to text]
    B --> C[Create .txt file<br/>in OneDrive]
    B --> D[Move email to<br/>Done folder]
    C --> E[Gemini model splits<br/>& extracts cases]
    E --> F[(Structured Excel rows)]
    F --> G[MD / VP<br/>executive visuals]
```

## Results

- **93%+ reduction in per-case processing time**
- **Protected data integrity** for low-8-figure monthly (9-figure annual) executive reporting
- **Built a repeatable workflow** that absorbs sudden spikes in multi-case reports with no extra manual effort

## Tools Used

- **Microsoft Power Automate:** inbox triggers, HTML-to-text parsing, file creation, folder routing
- **Microsoft Outlook & OneDrive:** email ingestion and cloud staging for raw text files
- **Google Gemini:** extraction model trained on 6 months of historical cases
- **Microsoft Excel:** structured target schema and master dataset for executive visuals


**Related project:** [Commercial Exception Text-Parsing Agent](https://github.com/YOUR-USERNAME/gemini-exception-parsing-agent)

← [Back to my profile](https://github.com/Cmarsh14/Chad_Marshall_Portfolio/blob/main/README.md)
