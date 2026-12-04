# Project 01 : Telegram RSS News Reader
<img width="3775" height="1807" alt="01" src="https://github.com/user-attachments/assets/5bb9cf2a-a950-4333-a8cc-8d4e7b3cb40c" />

## About This Project

This project is an automated workflow in n8n that periodically retrieves information from RSS feeds and sends them as text messages through Telegram. This tool is ideal for users who want to stay updated with the latest news and content without repeatedly visiting websites.

## Features

- Automatic news retrieval from RSS sources with customizable time intervals
- Direct text message delivery to Telegram
- Support for multiple RSS feeds
- User-friendly and requires no advanced coding knowledge

## Prerequisites

To use this workflow, you will need:

- An active n8n account (Cloud or Self-hosted)
- Telegram API credentials or access token
- Access to Telegram Bot API

## Setup Instructions

### 1. Log in to n8n
First, access your n8n dashboard and create a new workflow.

### 2. Import the Workflow
Import the `workflow.json` file into n8n:
- Navigate to the Import/Export section
- Upload the workflow.json file
- Review and confirm the settings

### 3. Configure RSS Sources
Open the workflow and select the RSS Read node:
- Enter the RSS feed URLs you want to monitor
- You can add multiple sources

### 4. Set Up Telegram
Configure the Send a text message node:
- Enter your Telegram Bot API token
- Specify the chat ID or channel name

### 5. Configure Scheduling
Set up the Schedule Trigger node:
- Select your desired time interval (hourly, daily, weekly, etc.)
- Specify the exact time and day if needed

## Workflow Structure

```
Schedule Trigger
       ↓
   RSS Read
       ↓
Send a text message
```

**Schedule Trigger**: Activates the workflow at specified times

**RSS Read**: Retrieves content from RSS feed URLs

**Send a text message**: Sends messages to Telegram

## Usage Examples

You can use this workflow for:

- Monitoring the latest technology news
- Receiving blog and publication updates
- Tracking market and stock information
- Following local and international news
- Monitoring organizational news feeds

## Troubleshooting

**Workflow is not running:**
- Verify that n8n is active and running
- Check that all tokens have been entered correctly
- Review the workflow logs for error messages

**Messages are not being received:**
- Confirm the Telegram Bot API token is correct
- Verify the chat ID or channel name is accurate
- Ensure the Telegram bot has proper permissions

**News feeds are not being retrieved:**
- Double-check the RSS feed URLs
- Verify that the RSS sources are active and accessible
- Ensure no filters are blocking the content

## Customization

To further personalize your workflow, you can:

- Modify the message template and formatting
- Add additional RSS sources
- Implement filters to categorize or prioritize news
- Adjust the scheduling frequency
- Add conditional logic for content filtering

## License

This project is released for general public use.

**Version:** 1.0  
**Last Updated:** December 2026
