\# System Architecture



\## Components



\- Webhook Trigger

\- Input Validation

\- Execution Context

\- Google Document AI

\- OCR Parsing

\- Data Sanitization

\- Invoice Analyst Agent

\- Quality Supervisor Agent

\- Decision Router

\- Google Sheets Observability

\- Webhook Response



\## AI Orchestration Pattern



Supervisor Pattern



The Invoice Analyst Agent performs the document analysis.



The Quality Supervisor Agent reviews the analysis and produces the final business decision.



\## Observability



Each workflow execution generates structured telemetry stored in Google Sheets.



The following information is logged:



\- timestamp

\- transaction\_id

\- workflow\_name

\- agent\_name

\- status

\- duration\_ms

\- input\_tokens

\- output\_tokens

\- estimated\_cost\_usd

\- confidence

\- decision

\- error\_message



\## Security



Sensitive information is sanitized before AI processing.



Credentials are managed through n8n Credentials.



No API Keys are stored inside the workflow.



\## Decision Flow



APPROVE



↓



Manual Review (if required)



↓



REJECT

