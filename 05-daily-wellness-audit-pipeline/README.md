# 05 — Daily Wellness Audit Pipeline

<img width="3772" height="1792" alt="1" src="https://github.com/user-attachments/assets/3304ed1b-7230-4e11-a9b2-2f702c962caf" />



An n8n workflow for collecting daily wellness data, evaluating it against configurable targets, and generating a structured Markdown report.

Users submit their data through a web form. The workflow processes the submitted values, calculates a compliance score, identifies metrics that fall below their targets, and creates a report that can be viewed or downloaded.

---

## Workflow Architecture

n8n Form Trigger  
↓  
Data Processing and Scoring  
↓  
Conditional Routing  
↓  
Report Generation  
↓  
Convert to File

---

## Data Collected

- Audit date
- Sleep duration
- Water intake
- Protein intake
- Calorie intake
- Physical activity duration
- Fasting duration

---

## Processing

The workflow normalizes the submitted values and compares supported metrics with configurable targets. It then calculates the compliance score, determines the overall status, and records any warnings for metrics that need attention.

---

## Report Output

The final report is generated in Markdown format and includes:

- A summary of the audit status and compliance score
- A comparison of recorded values against their targets
- Variance values for supported metrics
- Warnings based on the workflow’s configured rules

The `Convert to File` node converts the generated report into a file that can be viewed or downloaded from the n8n execution output.

---

## Nodes Used

- **n8n Form Trigger** — Collects daily wellness data through a web form.
- **Code (JavaScript)** — Processes the submitted values and calculates the audit results.
- **Switch** — Routes the workflow according to the resulting status.
- **Code (JavaScript)** — Generates the Markdown report.
- **Convert to File** — Converts the report content into a downloadable file.

---

## Project Files

- `workflow.json` — Exported n8n workflow.
- `README.md` — Project documentation.
- `examples/` — Sample report output, if included.
