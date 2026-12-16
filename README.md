# Customer Inquiry Automation (n8n)

Here — (Rahim's Online Shop) is only for demo project.

A hybrid n8n automation workflow that validates incoming customer inquiries (in Bangla, Banglish, and English), classifies them using an AI Agent with structured JSON output, logs valid inquiries to Google Sheets and sends instant alerts via Telegram.

## How It Works

1. **Form Submission (`On form submission`):** Collects customer details (`Name`, `Contact`, and `Message`).
2. **Rule-Based Validation (`IF`):** Checks that `Name` is not empty and `Message` is at least 10 characters long. Invalid submissions are routed directly to Telegram (`Invalid inquiry`) without calling the AI.
3. **AI Classification (`AI Agent` + `Structured Output Parser`):** Uses `ai agent system prompt.txt` with prompt injection protection (`<customer_message>` tags) to classify `category`, set `priority`, write a 1-line Bangla `summary` and generate a polite Bangla `suggested_reply`.
4. **Delivery & Logging (`Telegram`):** Sends formatted inquiry alerts to Telegram (prefixing `URGENT` when `priority` is `high`)
## Tech Stack

- **Workflow Automation:** n8n
- **LLM & Parsing:** AI Agent, Chat Model, Structured Output Parser
- **Notifications & Storage:** Telegram Bot
## Files in This Repository

- `AI Business Inquiry Assistant.json` — Exported n8n workflow (credentials removed).
- `ai agent system prompt.txt` — Prompt instructions, output rules and prompt injection guardrails used by the AI Agent.

## Note

This project was built to practice hybrid AI workflow automation in n8n, combining deterministic rule-based validation with LLM reasoning and prompt injection defense. Credentials and API keys are not included in the exported workflow JSON.

![Workflow Preview](AI-Business-Inquiry-Assistant.png)

## Demo Video

[![Watch the Demo Video](https://img.youtube.com/vi/AegHIvXIJ-4/hqdefault.jpg)](https://youtu.be/AegHIvXIJ-4)
