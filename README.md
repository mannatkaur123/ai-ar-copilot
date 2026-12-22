# AI Accounts Receivable Copilot

**An n8n automation that turns an invoice spreadsheet into a weekly finance report, payment-reminder drafts, and a chat assistant you can ask "who hasn't paid?"**

[▶ Watch the 90-second demo](https://youtu.be/iD6P85XRZ9E) · [Portfolio](https://mannatkaur123.github.io)

![Weekly report email](screenshots/email-chart.png)

## Why I built it

As a data analyst at a cable company, I found a recurring late-payment pattern in the billing data. The process change it led to cut late payments by 50%, but finding it took manual analysis. This project automates that whole loop: the analysis, the report and the follow-up.

## What it does

**Weekly report (every Monday at 8am, or on demand)**
1. Reads every invoice from Google Sheets
2. Calculates outstanding balance, overdue count, collection rate, aging buckets and top debtors **in JavaScript**
3. Has an LLM turn those numbers into a short executive summary with recommended actions
4. Emails an HTML report with KPI cards, an aging chart and a CSV of every unpaid invoice
5. Drafts a personalized reminder for each invoice 30+ days overdue (firmer the older it is) and saves it to **Gmail Drafts** for review

**Chat assistant**
Ask questions in plain English: *"Who hasn't paid yet?"*, *"Which are more than 30 days overdue?"*, *"Email me that list."* An AI agent reads the sheet, answers in chat and can email results, but only to the owner.

| Report email | Reminder draft | Chat assistant |
|---|---|---|
| ![](screenshots/email-chart.png) | ![](screenshots/reminder-draft.png) | ![](screenshots/chat.png) |

![n8n workflow](screenshots/workflow-n8n.png)

## Design decisions

- **Code does the math, AI does the words.** Totals and aging are calculated deterministically. The LLM only sees the final numbers and is told not to compute new ones, so it can't invent a figure.
- **Human in the loop.** Customer-facing emails are always drafts, never sent automatically.
- **Guardrails on the agent.** The chat agent's email tool has a fixed recipient, so it can't email customers or anyone else.
- **No infrastructure.** It uses Google Sheets, Gmail and QuickChart, with no server or database to maintain.

## Architecture

```
Schedule / Manual ─► Google Sheets ─► Code: analyze ─┬─► LLM summary ─► Code: HTML + CSV ─► Gmail (report)
                                                     └─► Split 30+ overdue ─► LLM reminder ─► Gmail (draft)

Chat ─► AI Agent (memory) ─┬─► Tool: Google Sheets (read)
                           └─► Tool: Gmail (owner only)
```

## Results on the sample data (30 invoices)

| Metric | Value |
|---|---|
| Outstanding | $14,915 |
| Unpaid invoices | 19 (15 overdue) |
| Collection rate | 35.6% |
| Reminder drafts created | 9 |
| Emails sent without review | 0 |

## Tech stack

n8n · OpenAI API (gpt-4o-mini) · JavaScript · Google Sheets API · Gmail API · QuickChart

## Run it yourself

1. Import `data/customers_sample.csv` into a Google Sheet
2. In n8n, import both files in `workflows/`
3. Connect Google Sheets, Gmail and OpenAI credentials
4. Put your email address in **Send Report** and **Email Me Results**
5. Click **Execute workflow**, then open the chat to try the assistant

## What I'd build next

- Pull live data from Stripe or QuickBooks instead of a sheet
- Text-to-SQL over Postgres for datasets with thousands of invoices
- "Mark as paid" write-back from the chat, with a confirmation step
