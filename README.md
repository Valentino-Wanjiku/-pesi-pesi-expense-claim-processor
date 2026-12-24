# Pesi Pesi Logistics – Automated Expense Claim Processor

## Project Overview

This project demonstrates an automated employee expense claim processing system built using n8n, Google Sheets, Webhooks and Gmail.

The solution automates the capture, recording and routing of employee expense claims based on a KES 10,000 approval threshold.

## Business Problem

Pesi Pesi Logistics previously relied on manual expense claim submissions and spreadsheet updates, resulting in processing delays, manual errors and difficulties tracking claims.

## Solution

The automated workflow:

1. Receives employee expense submissions through an HTTP POST Webhook.
2. Records submissions automatically in Google Sheets.
3. Evaluates claims against a KES 10,000 threshold.
4. Automatically sends approval emails for claims below KES 10,000.
5. Routes claims of KES 10,000 or more to management for review.
6. Includes a placeholder for future Approval Status API integration.

## Technologies Used

- n8n – Workflow automation
- Google Sheets – Expense claim database
- Gmail – Email notifications
- Webhooks – Receiving external requests
- ReqBin – Testing HTTP POST requests

## Workflow Logic

**Input:** Employee name, email, claim amount and description.

**Condition:** Is the expense claim below KES 10,000?

- True: Send automatic approval email.
- False: Send managerial review email.

## Testing

Two test submissions were used:

| Employee | Amount | Expected route |
|---|---:|---|
| John Joe Kariuki | KES 8,500 | Automatic approval |
| Jane Doe Kyalo | KES 15,000 | Managerial review |

Both submissions are recorded in Google Sheets.

## Project Deliverables

- Complete n8n workflow JSON.
- Project documentation PDF.
- Workflow screenshots.
- Google Sheets execution evidence.
- Email notification evidence.

## Future Improvements

- Integrate an Approval Status API.
- Automatically update claim status after managerial decisions.
- Introduce employee reimbursement tracking.
- Generate expense reporting dashboards.

**Project:** Week 2 – Building Automations and Managing Integrations  
**Organization:** Valentino Analytics and Automations 
**Case Study:** Pesi Pesi Logistics
