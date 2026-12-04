# Project 03: Job Application Tracker

<img width="3800" height="1717" alt="03" src="https://github.com/user-attachments/assets/88b7cd99-fa65-4a99-b228-8e1816581cef" />

This project is an n8n workflow that processes job application submissions through a form. It evaluates each submission using an `If` condition, prepares the application data, and sends an email notification based on the result.

## Features

- **Form-Based Submission:** Starts the workflow when a job application form is submitted.
- **Conditional Routing:** Uses an `If` node to direct each submission through one of two paths.
- **Data Preparation:** Uses an `Edit Fields` node to prepare application data before sending an email.
- **Automated Email Notifications:** Sends an email for each branch of the workflow.

## Workflow Architecture

The workflow consists of the following steps:

1. **On form submission:** Starts the workflow when a candidate submits the application form.
2. **If:** Checks the submitted application against the condition configured in the node.
3. **Edit Fields:** Prepares or updates the application fields on the `true` branch.
4. **Send an Email:** Sends an email from the `true` branch.
5. **Send an Email1:** Sends an email from the `false` branch.

## Prerequisites

- An active n8n instance (Cloud or Self-Hosted).
- An email provider supporting SMTP.
- A configured application form in the **On form submission** node.
- Email credentials configured for both **Send an Email** nodes.

## Setup & Configuration

1. Import the workflow JSON file from this project folder into your n8n workspace.
2. Open the **On form submission** node and review the form fields used to collect application details.
3. Open the **If** node and configure its condition to match your application screening criteria.
4. Review the **Edit Fields** node and map the fields you want to include in the outgoing email.
5. Open both email nodes and configure your email credentials, recipient, subject, and message.
6. Save and publish or activate the workflow.
7. Submit a test application through the form and verify that both the `true` and `false` paths work as expected.

> **Note:** The condition, form fields, email recipients, and email content depend on your own workflow configuration. Review and update them before activating the workflow.

