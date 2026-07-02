# 🤖 AI-Powered Email Classification Workflow

## 📌 Overview

This project automates the reception, classification and routing of customer emails using Artificial Intelligence.

The solution was developed with n8n, OpenAI, Gmail and Google Sheets to reduce manual work, improve response times and provide end-to-end traceability throughout the process.

---

## 💼 Business Problem

Customer service teams often receive a large number of emails that must be manually reviewed and assigned to the appropriate department.

This process is repetitive, time-consuming and prone to delays and human errors.

The objective of this workflow is to automate email classification and routing, improving operational efficiency and customer experience.

---

## 💡 Solution

The workflow automatically:

- Detects new incoming emails.
- Uses OpenAI to classify each email.
- Routes the request according to its category.
- Stores all processed information in Google Sheets.
- Sends an automatic confirmation email to the customer.

---

## 🔄 Workflow Architecture

```text
Gmail Trigger
      │
      ▼
OpenAI Classification
      │
      ▼
Switch by Category
      │
      ▼
Google Sheets Log
      │
      ▼
Automatic Gmail Response
```

---

## ⚙️ Technologies

- n8n
- OpenAI API
- Gmail API
- Google Sheets
- JSON

---

## 📋 Workflow Steps

| Step | Node | Purpose |
|------|------|---------|
| 1 | Gmail Trigger | Detect incoming emails |
| 2 | OpenAI | Analyze and classify email content |
| 3 | Switch | Route emails based on the detected category |
| 4 | Google Sheets | Store sender, subject, category and status |
| 5 | Gmail Send | Send an automatic confirmation email |

---

## ✨ Features

- AI-powered email classification
- Automated workflow execution
- Google Sheets integration
- Automatic email responses
- Process traceability
- Error handling
- Scalable architecture

---

## 📈 Business Benefits

- Reduced manual work
- Faster response times
- Better customer experience
- End-to-end traceability
- Centralized audit log
- Improved operational efficiency

---

## 🛡️ Governance and Best Practices

- Workflow documentation
- Standardized node naming
- Secure credential management
- Version control
- Error handling
- Human fallback for ambiguous requests
- Audit and traceability

---

## 🚀 Future Improvements

- WhatsApp integration
- Slack notifications
- Monitoring dashboard
- RAG knowledge base
- Human approval workflow

---

## 👩‍💻 Author

**Ana Carolina Tezano**

Senior BI & Data Analyst

Business Intelligence | SQL | Power BI | Tableau | AI Automation | n8n
