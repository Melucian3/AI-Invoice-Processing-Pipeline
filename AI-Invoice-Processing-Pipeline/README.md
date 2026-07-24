# AI Invoice Processing Pipeline

## Overview

AI Invoice Processing Pipeline is an intelligent automation workflow built with **n8n**, **Google Document AI**, **Google Gemini AI**, and **Google Sheets**.

The solution automates invoice processing by extracting document data, validating the information through AI agents, applying business rules, recording execution telemetry, and returning a structured response through a webhook.

---

# Business Problem

Manual invoice validation is slow, repetitive, and prone to human error.

This workflow automates the complete validation process while maintaining traceability, security, and observability.

Main benefits:

- Faster invoice processing
- Reduced manual effort
- AI-assisted decision making
- Execution traceability
- Production-ready architecture

---

# Architecture

```
Webhook
   │
   ▼
Input Validation
   │
   ▼
Execution Context
   │
   ▼
Google Document AI
   │
   ▼
OCR Parsing
   │
   ▼
Data Sanitization
   │
   ▼
Invoice Analyst Agent
   │
   ▼
Quality Supervisor Agent
   │
   ▼
Decision Router
   │
   ├── APPROVE
   ├── MANUAL REVIEW
   └── REJECT
         │
         ▼
Google Sheets Observability
         │
         ▼
Webhook Response
```

---

# AI Agents

## Invoice Analyst Agent

Responsibilities

- Analyze OCR output
- Validate extracted invoice fields
- Detect inconsistencies
- Calculate confidence level
- Produce structured analysis

Output

- document_valid
- confidence
- errors
- summary

---

## Quality Supervisor Agent

Responsibilities

- Review Analyst Agent output
- Apply business rules
- Decide final workflow action

Possible decisions

- APPROVE
- MANUAL_REVIEW
- REJECT

---

# Technologies

- n8n Cloud
- Google Document AI
- Google Gemini
- Google Sheets
- JavaScript
- Webhooks

---

# Security

The workflow follows secure development practices.

Implemented controls:

- Environment variables (.env)
- Credentials managed by n8n
- No API Keys stored inside workflow
- Data Sanitization before AI processing
- Sensitive information removed before logging

---

# Observability

Each execution generates structured telemetry stored in Google Sheets.

Captured information includes:

- timestamp
- transaction_id
- workflow_name
- agent_name
- status
- duration_ms
- input_tokens
- output_tokens
- estimated_cost_usd
- confidence
- decision
- error_message

This enables monitoring, auditing and troubleshooting.

---

# Workflow Decisions

The Quality Supervisor Agent may return:

| Decision | Description |
|----------|-------------|
| APPROVE | Invoice accepted |
| MANUAL_REVIEW | Human intervention required |
| REJECT | Invoice rejected |

---

# Setup

## Requirements

- n8n Cloud
- Google Account
- Google Gemini API Key
- Google Document AI
- Google Sheets

---

## Environment Variables

See:

.env.example

---

# Running

1. Import workflow into n8n
2. Configure credentials
3. Configure Google Document AI
4. Configure Gemini Model
5. Configure Google Sheets
6. Execute Webhook
7. Verify Google Sheets logs
8. Receive JSON response

---

# Incident Runbook

## Agent returns invalid JSON

Action

- Verify Output Parser
- Check Agent Prompt
- Retry execution

---

## OCR Failure

Action

- Verify Google Document AI credentials
- Validate PDF quality
- Retry processing

---

## Google Sheets Logging Failure

Action

- Verify Google Sheets credentials
- Check Spreadsheet permissions
- Validate mapped columns

---

## Gemini API Failure

Action

- Verify API Key
- Check quota usage
- Retry execution

---

# Evidence

The repository includes:

- Complete workflow
- Workflow screenshots
- Routing screenshots
- Observability screenshots
- Architecture documentation

---

# Repository Structure

```
AI-Invoice-Processing-Pipeline/
│
├── workflow/
│   └── AI-Invoice-Processing-Pipeline.json
│
├── docs/
│   ├── architecture.md
│   └── evidencias/
│
├── .env.example
│
└── README.md
```

---

# Future Improvements

- Real token usage collection
- Cost calculation by provider
- Slack alert integration
- Email notifications
- Database logging
- Dashboard with Looker Studio
- Automatic retry policies

---

# Author

Melany Pilla

AI Automation Project

2026
