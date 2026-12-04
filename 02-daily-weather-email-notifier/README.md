# Project 02 : Daily Weather Email Notifier
<img width="3767" height="1710" alt="02" src="https://github.com/user-attachments/assets/aefceb55-8fa1-4859-8a47-5f2d10186ae6" />

## About This Project

This project is an automated n8n workflow that fetches daily weather forecasts for Tehran via the Open-Meteo API and automatically sends an email notification every morning at 07:00 AM using SMTP / Gmail credentials. It helps keep track of daily temperature and weather conditions before starting the day.

## Features

- **Automated Scheduling:** Runs automatically every morning at 7:00 AM.
- **Real-Time Data:** Retrieves current weather and daily forecasts from Open-Meteo API without requiring an API key.
- **Email Delivery:** Sends clean, automated notification emails via custom SMTP credentials.
- **Lightweight & Efficient:** Zero external dependencies, fully low-code automation.

## Workflow Architecture

The workflow consists of 3 key steps:
1. **Schedule Trigger:** Triggers the execution every day at 07:00 AM.
2. **HTTP Request:** Sends a `GET` request to Open-Meteo API to retrieve weather forecast parameters (temperature, weather codes, etc.).
3. **Send an Email (SMTP):** Formats the response data and delivers the weather update to the designated email address.

## Prerequisites

- An active **n8n** instance (Cloud or Self-Hosted).
- An email provider supporting SMTP (e.g., Gmail with an **App Password** configured).
- No API key required for Open-Meteo.

## Setup & Configuration

1. Import the `workflow.json` file into your n8n workspace.
2. Open the **HTTP Request** node and confirm the location coordinates (Latitude & Longitude) if you wish to monitor a different city.
3. Open the **Send an Email** node and set up your SMTP credentials:
   - **Host:** `smtp.gmail.com` (for Gmail)
   - **Port:** `465` (SSL) or `587` (TLS)
   - **User:** Your email address
   - **Password:** Your generated 16-character Google App Password (not your primary account password).
4. Set the recipient email in the `To` field.
5. Save and **Publish / Activate** the workflow.

