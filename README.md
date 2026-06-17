# 🧠 Smart Customer Feedback Classifier

An intelligent n8n automation workflow that receives customer feedback via form submissions, uses Google Gemini AI to classify sentiment and category, then automatically routes results to Airtable, Slack, and Email — all without any manual intervention.

---

## 🚨 The Problem

Businesses receive customer feedback daily but struggle to:
- Read and categorize every submission manually
- Respond quickly to negative feedback
- Keep a structured record of all feedback
- Notify the right team members in real time

---

## ✅ The Solution

This workflow automates the entire feedback pipeline — from form submission to team notification — using AI classification and multi-channel routing.

---

## ⚙️ How It Works

```
Customer Submits Feedback Form
    │
    ▼
🔔 Webhook Trigger (captures form submission instantly)
    │
    ▼
🤖 Google Gemini AI (classifies sentiment + category)
    │
    ▼
🔀 Conditional Router (routes based on classification)
    │
    ├──► 📋 Airtable (logs all feedback with structured fields)
    │
    ├──► 💬 Slack (instant alert for negative feedback)
    │
    └──► 📧 Email (automated response to the customer)
```

### Step-by-step:
1. **Webhook Trigger** — captures form submission the moment a customer submits
2. **Gemini AI Node** — analyzes the feedback text and returns sentiment (Positive / Neutral / Negative) + category (e.g. Support, Billing, Product, General)
3. **Conditional Router** — branches the workflow based on AI output
4. **Airtable** — every submission is logged with customer name, feedback text, sentiment, category, and timestamp
5. **Slack** — negative feedback triggers an instant team alert so issues are caught fast
6. **Email** — automated acknowledgment is sent back to the customer

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [n8n](https://n8n.io) | Workflow automation platform |
| Google Gemini API | AI sentiment & category classification |
| Airtable API | Structured feedback database |
| Slack API | Real-time team notifications |
| Gmail / SMTP | Automated customer email responses |

---

## 📋 Prerequisites

- n8n Cloud account (or self-hosted n8n)
- Google Gemini API key
- Airtable account with a base and table set up
- Slack workspace with a bot token and target channel
- Gmail OAuth2 or SMTP credentials for sending emails

---

## 🚀 Setup

1. **Import** the `workflow.json` into your n8n instance
2. **Configure credentials:**
   - Add Gemini API key credential in n8n
   - Add Airtable API credential in n8n (with correct Base ID and Table name)
   - Add Slack Bot Token credential in n8n
   - Add Gmail OAuth2 or SMTP credential in n8n
3. **Copy the Webhook URL** from the Webhook Trigger node
4. **Connect your form** (Google Forms, Typeform, or any tool) to POST to that webhook URL
5. **Update Airtable node** with your Base ID and Table name
6. **Update Slack node** with your target channel name
7. **Customize the Gemini prompt** if you need additional classification categories
8. **Publish** the workflow in n8n Cloud to activate it

---

## 📊 Airtable Schema (Recommended)

| Field Name | Type |
|------------|------|
| Customer Name | Single line text |
| Email | Email |
| Feedback | Long text |
| Sentiment | Single select (Positive / Neutral / Negative) |
| Category | Single select (Support / Billing / Product / General) |
| Timestamp | Date |

---

## 📁 Project Structure

```
smart-customer-feedback-classifier/
├── workflow.json          # n8n workflow export
├── README.md              # This file
└── sample-output.png      # Example Airtable output (optional)
```

---

## 💡 Use Cases

- SaaS product feedback management
- E-commerce customer support routing
- Service business review handling
- Any business that receives customer feedback at scale

---

## 👤 Author

**Daud** — AI Automation Engineer  
[LinkedIn](https://linkedin.com/in/your-profile) • [GitHub](https://github.com/your-username)

---

## 📄 License

MIT License — feel free to use and adapt this workflow for your own projects.
