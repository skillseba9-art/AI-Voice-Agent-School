# 🚀 Modern Academy AI Voice Agent - Setup Guide

This guide explains how to set up the **Student Supervise** AI Voice Agent project from scratch. Follow these steps carefully to ensure all AI, Telephony, CRM, and Automations work smoothly.

---

## 📋 1. Prerequisites

Before starting, ensure you have the following installed and ready:
- **Python 3.10 or higher**: Installed on your system.
- **Google Service Account**: For updating Google Sheets.
- **GROQ API Key**: For fast AI Inference.
- **n8n Server**: Hosted or Local (with Admin API Key generated).
- **Exotel Account**: For Telephony integration (Outbound/Inbound calls).
- **WhatsApp API**: (e.g., Meta Cloud, Evolution API, Twilio) for sending post-call messages.

---

## 🛠️ 2. Environment Setup

**Step 1:** Open your terminal and navigate to the project directory:
```bash
cd Student_Supervise
```

**Step 2:** Create a Python Virtual Environment:
```bash
python -m venv venv
```

**Step 3:** Activate the Virtual Environment:
- **Windows:** `venv\Scripts\activate`
- **Mac/Linux:** `source venv/bin/activate`

**Step 4:** Install all required dependencies:
```bash
pip install -r requirements.txt
```

---

## ⚙️ 3. Configuration & Credentials

**Step 1:** Configure Environment Variables
Rename or copy `.env.example` to `.env`. Open the `.env` file and fill in all the required keys:
- `GROQ_API_KEY`: Your Groq API key.
- `GOOGLE_SHEET_ID`: ID of the Google Sheet acting as CRM.
- `N8N_SERVER` & `N8N_API_KEY`: Your n8n domain and API key for auto-deployments.
- `EXOTEL_SID`, `EXOTEL_API_KEY`, `EXOTEL_API_TOKEN`, `EXOTEL_FROM`: Your Exotel credentials.

**Step 2:** Add Google Service Account JSON
Create a `credentials` folder in the root directory (if not exists) and place your downloaded Google JSON file there:
```text
credentials/google_service_account.json
```
> **⚠️ IMPORTANT:** Remember to share your Google Sheet with the email address found inside the `google_service_account.json` file!

---

## 🤖 4. Deploy n8n Workflows

To automate Google Sheet fetching, Outbound Calls, and WhatsApp Follow-ups, run the deployment script:

```bash
python scripts/deploy_n8n_workflows.py
```

**Post-Deployment Action for WhatsApp:**
1. Log into your n8n dashboard.
2. Open the **"Follow-up Scheduler — Modern Academy"** workflow.
3. Locate the two **"HTTP Request"** nodes designated for WhatsApp (one for Caller, one for Admin).
4. Update the URL, Authentication Headers, and Payload with your actual WhatsApp API Provider's details.

---

## 🌐 5. Running the System

### A. Start the Webhook Server
The Webhook server acts as a bridge between n8n, Exotel, and your Python AI logic.
```bash
python src/webhook_server.py
```
*(Server runs locally on `http://localhost:8000`)*

### B. Make the Server Public (For Exotel)
Since Exotel requires a public URL to communicate with your AI, use **ngrok** (or host the app on a VPS):
```bash
ngrok http 8000
```
Copy the generated `https://...ngrok-free.app` URL and update the `EXOTEL_TWIML_URL` and `WEBHOOK_SERVER_URL` in your `.env` file.

### C. Test the Voice Agent (Text Mode)
To ensure the AI Brain and RAG (Knowledge Base) are functioning properly without placing a real phone call:
```bash
python src/voice_agent.py --text
```

---

## 🗂️ Project Structure Overview
- `src/` - Core Python logic (AI Brain, CRM Updater, Webhook Server, Voice Agent).
- `scripts/` - Automations like deploying workflows to n8n.
- `knowledge_base/` - Text documents (`school_info.txt`) used by the AI to answer questions.
- `credentials/` - Secure storage for JSON API keys.
