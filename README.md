# AI Customer Message Analyzer

An AI-powered customer message analysis and email automation workflow built using **n8n, Google Gemini, Google Sheets, and Gmail**.

## Project Overview

The AI Customer Message Analyzer automatically analyzes customer messages using Google Gemini AI, identifies the inquiry category, summarizes the message, assigns a priority level, stores the results in Google Sheets, and sends an automated email reply through Gmail.

## Technologies Used

- **n8n** – Workflow automation
- **Google Gemini API** – AI-powered message analysis
- **Google Sheets** – Customer data storage
- **Gmail** – Automated email responses
- **JavaScript** – JSON parsing and data processing

## Workflow

1. Manual Trigger starts the workflow.
2. Edit Fields collects customer information.
3. Google Gemini analyzes the customer message.
4. JavaScript Code Node parses the AI-generated JSON response.
5. Google Sheets stores customer information and analysis results.
6. Gmail sends an automated email response.

## AI Analysis Features

The AI identifies three important attributes:

- **Category:** Type of customer inquiry.
- **Summary:** Short description of the customer's message.
- **Priority:** High, Medium, or Low.

## Example

**Customer Message:**

"I want to know your website development price."

**AI Analysis:**

```json
{
  "category": "Pricing Inquiry",
  "summary": "Customer is asking about website development pricing.",
  "priority": "Medium"
}
```

## Setup Requirements

- An n8n account
- Google Gemini API key
- Google account with Google Sheets access
- Gmail account connected to n8n

## How to Use

1. Import the workflow JSON file into n8n.
2. Configure Google Gemini credentials.
3. Connect Google Sheets and select your spreadsheet.
4. Connect your Gmail account.
5. Configure the customer input fields.
6. Execute the workflow.

## Project Status

**Core workflow successfully tested.**

- Gemini AI integration: Completed
- JSON parsing: Completed
- Google Sheets integration: Completed
- Gmail automation: Completed

## Future Improvements

- Automatic customer message triggers
- Category-based email responses
- Smart customer support automation
- Error handling and workflow optimization

---

**Created as a practical AI Automation learning project.**
