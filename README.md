## Projects Directory

| # | Project Name | Nodes Used | Description | Project |
|---|---|---|---|---|
| 01 | Telegram RSS News Reader | Schedule Trigger, RSS Read, Telegram | Checks an AI news RSS feed every 10 minutes and sends article titles and links to a Telegram chat. | [View Project](./01-telegram-rss-news-reader) |
| 02 | Daily Weather Email Notifier | Schedule Trigger, HTTP Request, Send an Email (SMTP) | Fetches current weather data for Tehran and sends a daily weather report by email at 7:00 AM. | [View Project](./02-daily-weather-email-notifier) |
| 03 | Job Application Tracker | On form submission, If, Edit Fields, Send an Email (SMTP) | Automated intake workflow that processes candidate submissions via form, routes them conditionally, formats applicant data, and dispatches automated email updates. | [View Project](./03-job-application-tracker) |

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

## Tools and Services

- **Automation Platform:** n8n
- **Data Sources:** The Verge AI RSS feed, Open-Meteo API
- **Messaging Service:** Telegram Bot
- **Email Service:** SMTP
- **Workflow Format:** JSON

## Repository Goals

- Document my progress while learning n8n.
- Practice building workflows by connecting existing services.
- Gradually create a clear and organized automation portfolio.

## Author

Melika
