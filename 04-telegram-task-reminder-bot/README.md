# 04 — Telegram Task & Reminder Bot
<img width="3770" height="1765" alt="4" src="https://github.com/user-attachments/assets/66c4ef62-16b6-41f9-a171-7eb363b9934c" />

## About This Project

This project is an automated task recording and confirmation workflow built using n8n and Telegram Bot API. It allows users to quickly log to-do items and reminders directly from Telegram by sending `/add [task]`. 

Instead of relying on external cloud spreadsheets (such as Google Sheets) which often require complex OAuth2 configurations and cloud credentials, this workflow leverages n8n's native internal **Data Tables** for reliable, lightweight, and friction-free task persistence. It periodically polls for incoming commands, extracts the clean task description, stores it with timestamp metadata, and sends an immediate bilingual confirmation response back to the user.

---

## Features

- **Direct Telegram Integration:** Add tasks instantly via Telegram chat using the `/add` command prefix.
- **Native Data Persistence:** Uses built-in n8n Data Tables for secure, zero-setup storage without third-party cloud credentials.
- **Smart Polling Architecture:** Polls Telegram Bot API via HTTP requests, eliminating the need for public webhooks, domain names, or reverse-proxy tunnels (e.g., ngrok).
- **Intelligent Deduplication:** Processes and commits only the latest pending message per execution to prevent duplicate task entries.
- **Automated Feedback:** Dispatches instant confirmation messages containing the logged task name and its designated status.
- **Clean Command Parsing:** JavaScript-based message processing that cleans commands, formats timestamps, and extracts dynamic sender chat IDs.

---

## Prerequisites

To use this workflow, you will need:

- An active n8n instance (n8n Cloud or Self-hosted).
- A Telegram Bot Token (obtained from [@BotFather](https://t.me/BotFather)).
- An active chat initiated with your bot (send `/start` to your bot once).
- An internal n8n Data Table named `Tasks_Database`.

---

## Setup Instructions

### 1. Create the Internal Data Table
1. In your n8n sidebar, navigate to **Data tables**.
2. Click **Add table** and name it `Tasks_Database`.
3. Create the following columns:
   - `task_name` (Type: **String**)
   - `created_at` (Type: **Date & Time** or **String**)
   - `status` (Type: **String**)

### 2. Import the Workflow
1. In n8n, click **Add Workflow** (or import from file/JSON).
2. Import the `workflow.json` file from this directory.

### 3. Configure Telegram Bot Credentials
1. Open the first HTTP Request node (`getUpdates`).
2. Replace `<YOUR_BOT_TOKEN>` in the URL with your actual Telegram bot token:
   `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`
3. Open the final HTTP Request node (`sendMessage`) and insert the same token into its URL:
   `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/sendMessage`

### 4. Configure Polling Schedule
1. Open the **Schedule Trigger** node.
2. Select your desired interval (e.g., Every 1 minute for near real-time polling).

---

## Workflow Structure

[Schedule Trigger]
       ↓
[HTTP Request (getUpdates)]
       ↓
[Code (JavaScript - Clean & Deduplicate)]
       ↓
[Insert row (Data Table: Tasks_Database)]
       ↓
[HTTP Request (sendMessage - Confirmation)]

- **Schedule Trigger:** Triggers the workflow at defined periodic intervals.
- **HTTP Request (getUpdates):** Fetches pending unread messages and command updates from the Telegram Bot API.
- **Code (JavaScript):** Filters out non-task text, extracts `/add` commands, gets the latest item, and prepares formatted payload data.
- **Insert row:** Persists the task name, status (`Pending`), and creation timestamp into n8n's internal Data Table.
- **HTTP Request (sendMessage):** Sends a confirmation message back to the exact Telegram `chat_id`.

---

## Usage Examples

You can use this workflow for:

- **Quick Daily Tasks:** Send `/add Buy groceries` to log reminders on the go.
- **Bug & Issue Logging:** Instantly capture development ideas and bugs from mobile.
- **Personal Productivity:** Centralize to-do lists without opening heavy project management software.
- **Offline/Restricted Environments:** Track data smoothly without relying on foreign cloud services.

---

## Troubleshooting

### Workflow is running but no messages are detected:
- Ensure you have sent at least one message starting with `/add` to the bot.
- Verify that your Telegram bot token is valid and active.
- Check the output of the `getUpdates` node to confirm Telegram returns `ok: true`.

### "Bad Request: chat not found" Error:
- Make sure you clicked `/start` inside your chat with the bot before testing.
- Verify that the `chat_id` field in the confirmation node maps to the dynamic ID extracted by the Code node.

### Duplicate tasks inserted into Data Table:
- Ensure the Code node contains the deduplication logic that isolates the latest index (`validTasks.length - 1`).

---

## Customization

To further personalize your workflow, you can:

- Add an automated daily reminder that reads pending tasks and sends a summary every morning.
- Add support for priority tags (e.g., `/add [Urgent] Fix database`).
- Implement status update commands such as `/done [id]` to mark tasks as completed.
- Connect notification webhooks to Discord or email alongside Telegram.

---

## License

This project is released for general public use.

**Version:** 1.0  
**Last Updated:** December 2026
