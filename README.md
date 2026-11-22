# AI Customer Management & Automation System

An end-to-end AI-powered customer management and sales automation system built with n8n and a locally hosted LLM.

## Overview

This project automates customer request processing, lead qualification, customer communication, sales analysis, and follow-up management.

It helps businesses reduce repetitive manual work, respond to customers faster, and organize sales opportunities.

## Key Features

- AI-powered customer request analysis
- Automatic request categorization
- Priority detection (Low, Medium, High)
- Lead scoring (0–100)
- Lead classification (Hot, Warm, Cold)
- Personalized AI-generated email responses
- Automated sales analysis and recommendations
- Scheduled Hot and Warm lead follow-ups
- Customer interaction history
- Google Sheets customer dashboard
- Daily management reports
- Automated error notifications

## Technology Stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow automation |
| Ollama | Local AI model hosting |
| Llama 3.2 | Customer analysis and response generation |
| Google Sheets | Customer database and reporting |
| Gmail | Automated email communication |
| Webhooks | Incoming customer requests |
| JavaScript | Data processing and workflow logic |

## Workflow Architecture

1. Receive customer information through a Webhook.
2. Analyze the customer request using Llama 3.2.
3. Categorize the request and determine its priority.
4. Calculate the lead score and lead quality.
5. Store or update customer records in Google Sheets.
6. Generate and send a personalized email response.
7. Analyze sales potential and recommend next actions.
8. Schedule follow-ups for Hot and Warm leads.
9. Record customer interactions.
10. Generate daily management reports.
11. Detect workflow errors and send email alerts.

## Business Value

- Reduces repetitive customer management tasks.
- Improves lead qualification.
- Automates customer communication.
- Helps sales teams prioritize opportunities.
- Provides structured customer interaction records.
- Improves visibility through automated reporting.

## Project Status

Core workflows implemented and tested.

## Security Notes

- Credentials and API keys are excluded from public files.
- Customer information used in demonstrations should be fictional.
- The AI model runs locally through Ollama.

## Author

AI Automation Portfolio Project
