## Projects Directory

| # | Project Name | Nodes Used | Description | Project |
|---|---|---|---|---|
| 01 | Telegram RSS News Reader | Schedule Trigger, RSS Read, Telegram | Checks an AI news RSS feed every 10 minutes and sends article titles and links to a Telegram chat. | [View Project](./01-telegram-rss-news-reader) |
| 02 | Daily Weather Email Notifier | Schedule Trigger, HTTP Request, Send an Email (SMTP) | Fetches current weather data for Tehran and sends a daily weather report by email at 7:00 AM. | [View Project](./02-daily-weather-email-notifier) |
| 03 | Job Application Tracker | On form submission, If, Edit Fields, Send an Email (SMTP) | Automated intake workflow that processes candidate submissions via form, routes them conditionally, formats applicant data, and dispatches automated email updates. | [View Project](./03-job-application-tracker) |
| 04 | Telegram Task & Reminder Bot | Schedule Trigger, HTTP Request, Code (JavaScript), Data Table | Checks Telegram for task messages, stores task details in n8n's built-in Data Table, and sends a Persian-English confirmation. | [View Project](./04-telegram-task-reminder-bot) |
| 05 | Daily Wellness & Physiological Audit Pipeline | n8n Form Trigger, Code (JavaScript), Switch, Convert to File | Automated health intake workflow that captures daily biometric/lifestyle telemetry via dynamic web forms, executes conditional algorithmic scoring, calculates goal variances, and exports high-fidelity Markdown audit reports. | [View Project](./05-daily-wellness-audit-pipeline) |


## Project Details

### 01 — Telegram RSS News Reader

A beginner-friendly n8n workflow that checks an AI news RSS feed every 10 minutes and sends the latest article titles and links to a Telegram chat.

**Nodes used:**
- Schedule Trigger
- RSS Read
- Telegram

**Project files:** [View project folder](./01-telegram-rss-news-reader)

---

### 02 — Daily Weather Email Notifier

An n8n workflow that retrieves current weather data for Tehran from the Open-Meteo API and sends a daily weather report by email at 7:00 AM.

**Weather data included:**
- Temperature
- Relative humidity
- Wind speed

**Nodes used:**
- Schedule Trigger
- HTTP Request
- Send an Email (SMTP)

**Project files:** [View project folder](./02-daily-weather-email-notifier)

---

### 03 — Job Application Tracker

An automated candidate intake and notification system that captures job application submissions using n8n Form Trigger, routes candidate data through conditional logic (`If`), modifies necessary data payload fields, and sends distinct automated email notifications via SMTP.

#### Key features:
- Captures applicant data seamlessly without third-party form builders.
- Routes application flows based on dynamic criteria evaluation.
- Prepares and structures raw submission data before emailing.
- Automated email confirmations for both branch outcomes.

#### Nodes used:
- On form submission
- If
- Edit Fields
- Send an Email (SMTP)

**Project files:** [View project folder](./03-job-application-tracker)

---
### 04 — Telegram Task & Reminder Bot

An n8n workflow that checks Telegram for incoming task messages on a one-second schedule. It parses the message text, saves the task details in n8n's built-in Data Table, and sends a confirmation message in Persian and English.

**Task data includes:**
- Telegram update ID
- User or chat ID
- Task title
- Status
- Creation date and time

**Nodes used:**
- Schedule Trigger
- HTTP Request (Telegram `getUpdates`)
- Code in JavaScript
- Data Table
- HTTP Request (Telegram `sendMessage`)

**Current scope:** The workflow captures and stores tasks and sends a confirmation. Sending reminders at a specified future date or time is not implemented yet.

**Project files:** [View Project](./04-telegram-task-reminder-bot)

---
## 05 — Daily Wellness & Physiological Audit Pipeline

An enterprise-ready telemetry pipeline designed to ingest, score, and evaluate daily lifestyle and physiological metrics (sleep, hydration, macronutrients, fasting window, and physical activity). The workflow uses dynamic web forms for intake, evaluates compliance scores via a multi-branch algorithmic routing engine, and synthesizes structured, executive-grade Markdown audit logs for local archiving.

### Nodes used:
* **n8n Form Trigger (`Wellness Log`):** Interactive web form interface collecting validated daily health telemetry without requiring CLI or terminal access.
* **Code in JavaScript (`main_JS`):** Core scoring engine evaluating target floors, computing compliance ratios, and generating triage warning flags.
* **Switch (`mode: Rules`):** Multi-tier router directing data streams according to compliance status (`Optimal`, `Moderate`, `Needs Attention`).
* **Code in JavaScript (`Generate Daily Report`):** Enterprise reporting engine synthesizing delta variance tables, character-based visual progress bars (`[████░░░░░░]`), and automated actionable recommendations.
* **Convert to File:** Serializes UTF-8 Markdown audit payload into downloadable binary files (`.md` / `.txt`).

### Key Technical Highlights:
* **Interactive UI Intake:** Replaced headless webhooks with an n8n Form Trigger for frictionless, human-in-the-loop data entry.
* **Zero-Dependency Visual Analytics:** Generates self-contained progress bars and variance diagnostics natively in Markdown without external rendering libraries.
* **Edge-Compatible Processing:** Fully sandbox-safe pipeline architecture executing without OS file permissions friction or external cloud dependencies.

**Project files:** [View project folder](./05-daily-wellness-audit-pipeline)

