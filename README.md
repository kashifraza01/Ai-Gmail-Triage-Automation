# 🤖 AI Gmail Triage, Auto-Reply & Draft Automation (n8n)

![Architecture Diagram](./architecture-diagram.png)

An end-to-end, production-ready AI email management system built in **n8n** using **OpenRouter (`deepseek/deepseek-v4-flash`)** and the **Gmail API**. Instead of simple rule-based filtering, this workflow understands email context, categorizes messages into **7 nested Gmail labels**, and triggers smart, category-specific downstream actions.

---

## ✨ Key Features

- **7-Class Nested Gmail Classification:** Automatically classifies incoming messages into `Ai/Finance`, `Ai/Personal`, `Ai/Promotions`, `Ai/Spam`, `Ai/Support`, `Ai/Urgent`, and `Ai/Work` using low-temperature (`0.1`) LLM inference.
- **Automated Customer Support Replies (`Ai/Support`):** Generates a personalized, polite acknowledgement reply and responds directly inside the customer's original email thread.
- **AI Reply Drafts for Work (`Ai/Work`):** Drafts a concise, professional response and saves it directly inside Gmail **Drafts** under the original thread for quick human review.
- **Real-Time Urgent Escalations (`Ai/Urgent`):** Summarizes critical incidents or same-day deadlines into 2 concise bullet points and sends an immediate priority alert email.
- **Zero-Reply Safe Triage (`Finance`, `Personal`, `Promotions`, `Spam`):** Cleanly labels non-actionable or sensitive emails without triggering unwanted replies.
- **Production Safeguards:**
  - **Infinite-Loop Prevention:** Uses `-from:your-email@gmail.com -in:drafts` in the Gmail Trigger search filter.
  - **HTML & Rich-Text Fallback Parsing:** Safely extracts `$json.text || $json.snippet` and `$json.subject || $json.headers.subject`.
  - **Fault Tolerance:** Built-in `3x` auto-retry (`2s` backoff) on all LLM nodes plus an `Other` fallback branch on the Text Classifier.

---

## 📂 Repository Structure

```text
├── workflow.json                         # Sanitized n8n workflow ready for import
├── architecture-diagram.png              # System architecture & routing diagram
├── data/
│   ├── test_sample_emails.xlsx           # 42 balanced sample emails (6 per label) for QA testing
│   └── n8n_text_classifier_labels.xlsx   # Category definitions, signals & boundary rules
├── LICENSE                               # MIT License
└── README.md                             # Project documentation
```

---

## 📊 Routing & Action Matrix

| Nested Label | Classification Scope | Automated Action |
| :--- | :--- | :--- |
| **`Ai/Support`** | Customer tickets, bug reports, password resets, how-to questions | Apply label + **Send AI acknowledgement auto-reply** in thread |
| **`Ai/Urgent`** | P1 outages, security alerts, flight cancellations, same-day deadlines | Apply label + **Send 2-bullet priority alert** to inbox |
| **`Ai/Work`** | Project roadmaps, KPI updates, client follow-ups, code reviews | Apply label + **Create AI reply draft** inside original thread |
| **`Ai/Finance`** | Invoices, payment receipts, statements, tax certificates | Apply label only |
| **`Ai/Personal`** | Friends, family, dinner plans, travel itineraries, personal notes | Apply label only |
| **`Ai/Promotions`** | Legitimate sales, discount codes, product/course launches | Apply label only |
| **`Ai/Spam`** | Phishing attempts, fake prize claims, unsolicited scams | Apply label only (never replies) |

---

## 🚀 Quick Setup Guide

1. **Create Nested Labels in Gmail:**
   - In Gmail, create a parent label named `Ai`.
   - Create 7 sub-labels under `Ai`: `Finance`, `Personal`, `Promotions`, `Spam`, `Support`, `Urgent`, and `Work`.
2. **Import the Workflow into n8n:**
   - Open n8n → **Workflows** → **Add Workflow** → **Menu (`...`) → Import from File** and select `workflow.json`.
3. **Connect Credentials:**
   - Link your **Gmail OAuth2** credential in the `Gmail Trigger` and Gmail action nodes.
   - Link your **OpenRouter API** credential in the `OpenRouter Chat Model` node.
4. **Update Placeholders:**
   - In **Gmail Trigger → Filters → Search**, replace `your-email@gmail.com` with your receiving Gmail address (`-from:you@gmail.com -in:drafts`).
   - In each of the 7 **Label** nodes, select the matching `Ai/...` label from the dropdown.
   - In **Send Urgent Alert**, update `To` with your alert email address.
5. **Activate & Test:**
   - Toggle the workflow to **Active** and send test cases from `data/test_sample_emails.xlsx`.

---

## 🛠️ Tech Stack

- **Workflow Engine:** n8n (`v1.x+`)
- **AI / LLM:** OpenRouter (`deepseek/deepseek-v4-flash`)
- **Email Service:** Google Gmail API (OAuth2)

---

## 📄 License

This project is open-sourced under the [MIT License](./LICENSE).
