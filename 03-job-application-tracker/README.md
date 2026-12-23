# Project 03: Job Application Tracker

<img width="3800" height="1717" alt="03" src="https://github.com/user-attachments/assets/88b7cd99-fa65-4a99-b228-8e1816581cef" />

This project is an n8n workflow that collects daily wellness and lifestyle metrics through a responsive web form. It calculates compliance against configurable targets, determines overall status via conditional routing, and generates a structured Markdown audit report available for direct download.

## Features

- **Form-Based Submission:** Ingests daily wellness metrics directly through an n8n form interface.
- **Automated Score Calculation:** Computes multi-variable compliance scores and variance against predefined targets.
- **Conditional Routing:** Evaluates health metrics using a Switch node to classify audit statuses (`Optimal`, `Moderate`, `Needs Attention`).
- **Dynamic Report Generation:** Builds an audit report in Markdown format with status badges and performance breakdowns.
- **Direct File Export:** Converts the formatted report into a downloadable text file upon execution.

## Workflow Architecture

The workflow consists of the following steps:

1. **Wellness Log:** Collects daily metrics including sleep, water, protein, calories, activity, and fasting duration.
2. **main_JS:** Validates input data, evaluates targets, calculates compliance score, and assigns a status flag.
3. **Switch:** Routes the payload based on the calculated status rule (`Optimal`, `Moderate`, or `Needs Attention`).
4. **Generate Daily Report:** Generates the complete Markdown report content and action points.
5. **Convert to File:** Converts the Markdown string into a downloadable binary text file.

## Prerequisites

- An active n8n instance (Cloud or Self-Hosted).
- Configured input fields inside the **Wellness Log** node.
- Standard execution permissions to run JavaScript code and convert files.

## Setup & Configuration

1. Import the workflow JSON file from this project folder into your n8n workspace.
2. Open the **Wellness Log** form node and review the metric fields and labels.
3. Open the **main_JS** node to verify or adjust target thresholds (e.g., target water, sleep, or protein).
4. Review the **Switch** node conditions to ensure status paths match your scoring rules.
5. Review the **Generate Daily Report** node to customize the Markdown layout or output structure.
6. Save and publish or activate the workflow.
7. Submit a test entry via the form URL to verify the audit calculation and download output.

> **Note:** Target values, scoring criteria, and form field limits can be adjusted directly inside the `main_JS` and `Wellness Log` nodes to match individual wellness goals.
