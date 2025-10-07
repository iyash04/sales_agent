# 🧠 Sales Automation Agent

### Complete AI-Powered Sales Assistant (Smart Bot + CRM + Calendar)

This project automates lead handling, CRM updates, and meeting scheduling across **Facebook**, **Instagram**, and **web chat** channels using **n8n**, **OpenAI**, **Airtable**, and **Google Calendar**.

---

## 🚀 Overview

The **Sales Automation Agent** is built from three connected n8n workflows:

| Workflow | Purpose |
|-----------|----------|
| 🤖 **Smart Bot** | Handles user messages, detects intent, and routes tasks. |
| 📇 **CRM Workflow** | Logs and updates contacts and opportunities in Airtable. |
| 📅 **Calendar Workflow** | Books meetings in Google Calendar and sends invites. |

It enables end-to-end automation — from chat to CRM entry to calendar scheduling — with minimal manual effort.

---

## 🧩 Key Features

- Multi-channel support (Facebook, Instagram, Website Chat)
- AI-driven lead qualification (via OpenAI GPT-4)
- Auto-logging of contacts & opportunities in Airtable
- Real-time Google Calendar appointment booking
- Supabase vector store integration (optional)
- PostgreSQL chat memory (optional)
- Fully customizable and extendable in n8n

---

## ⚙️ Requirements

Before you start, ensure you have the following:

- [n8n](https://n8n.io) (Cloud or self-hosted)
- [OpenAI API Key](https://platform.openai.com/)
- [Airtable Account](https://airtable.com) with:
  - Base ID
  - Contacts Table ID
  - Opportunities Table ID
- [Google Cloud Project](https://console.cloud.google.com/) with Calendar API enabled
- [Facebook for Developers](https://developers.facebook.com) App for Messenger Webhooks
- [Instagram Graph API](https://developers.facebook.com/docs/instagram-api)
- [Supabase](https://supabase.com/) account (optional for embeddings)
- PostgreSQL Database (optional for chat memory)
- HTTPS domain or [ngrok](https://ngrok.com/) tunnel for self-hosted webhooks

---

## 🧠 Files in This Project

| File | Description |
|------|--------------|
| `smart-bot-sanitized.json` | Main AI Agent workflow handling all user interactions. |
| `CRM-workflow-sanitized.json` | Airtable CRM management workflow. |
| `Calendar-workflow-sanitized.json` | Google Calendar meeting booking workflow. |
| `Sales_Agent_Complete_Deployment_Guide.docx` | Detailed setup and deployment manual. |
| `README.md` | This documentation file. |

---

## 🛠️ Setup Instructions

### 1. Import Workflows into n8n

1. Open n8n → **Import from File**.
2. Import all three JSON files.
3. Do not activate them yet — first configure credentials.

---

### 2. Configure Credentials

In n8n → **Credentials → New**:

| Credential Type | Required Details |
|------------------|------------------|
| OpenAI API | Your API key for GPT-4 |
| Airtable | Personal Access Token |
| Google Calendar OAuth2 | OAuth JSON credentials |
| Facebook Graph API | App ID, App Secret, Page Token |
| Instagram Graph API | Meta App credentials |
| Supabase | API URL and Anon Key |
| PostgreSQL | DB host, port, user, password |

---

### 3. Replace Client Variables

Search and replace all placeholders in the workflows that start with `CLIENT_`.

| Variable | Replace With |
|-----------|---------------|
| `CLIENT_OPENAI_CRED_ID` | Your OpenAI credential ID |
| `CLIENT_AIRTABLE_BASE_ID` | Your Airtable Base ID |
| `CLIENT_AIRTABLE_CONTACTS_TABLE_ID` | Airtable Contacts Table ID |
| `CLIENT_AIRTABLE_OPPORTUNITIES_TABLE_ID` | Airtable Opportunities Table ID |
| `CLIENT_GOOGLE_CAL_CRED_ID` | Google Calendar credential ID |
| `CLIENT_GMAIL_CALENDAR_ID` | Your Google Calendar ID |
| `CLIENT_FACEBOOK_WEBHOOK_PATH` | Facebook webhook endpoint path |
| `CLIENT_INSTAGRAM_WEBHOOK_PATH` | Instagram webhook endpoint path |
| `CLIENT_SUPABASE_DOCUMENTS_TABLE` | Supabase table name (optional) |
| `CLIENT_POSTGRES_CRED_ID` | PostgreSQL credential ID (optional) |

---

## ☁️ Deployment Options

### **Option 1 – n8n Cloud**

1. Import workflows in your [n8n Cloud](https://n8n.io/cloud) workspace.
2. Set up all credentials.
3. Copy webhook URLs from:
   - **Facebook Trigger**
   - **Instagram Trigger**
4. Paste them in your Meta Developer Dashboard → Webhooks → Callback URLs.
5. Verify connection using your app token.
6. Activate all workflows.

---

### **Option 2 – Self-Hosted Deployment**

1. Install Docker and run n8n:

   ```bash
   docker run -it --rm -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n
   ```

2. Access n8n at [http://localhost:5678](http://localhost:5678).
3. Import all workflows and configure credentials.
4. Start an HTTPS tunnel using ngrok:

   ```bash
   ngrok http 5678
   ```

5. Copy the generated `https://` URL.
6. Use it in Facebook/Instagram Webhook settings as your callback URL.
7. Test and activate all workflows.

---

## 🔄 How It Works

1. User sends a message on Facebook, Instagram, or Chat Widget.  
2. Smart Bot workflow triggers automatically (via webhook).  
3. AI agent detects intent:  
   - If user provides name/email → Logs lead in Airtable via CRM workflow.  
   - If user requests consultation → Books via Calendar workflow.  
4. Calendar Workflow sends Google Calendar invite to the lead.  
5. Smart Bot confirms booking back to the user.  
6. Conversation is optionally logged in PostgreSQL memory.

---

## 🧰 Maintenance Tips

- Export all workflows weekly (JSON backup).
- Rotate API keys every 90 days.
- Test webhook endpoints after every deployment or domain change.
- Monitor Airtable record limits and Google API quotas.
- Use Supabase for embedding company data for richer AI context.

---

## 🩺 Troubleshooting

| Issue | Solution |
|-------|-----------|
| Webhook not triggering | Verify HTTPS URLs in Facebook/Instagram webhook settings |
| API Authentication failed | Check tokens in n8n credentials manager |
| Airtable data not syncing | Run `get_schema` in CRM workflow to refresh structure |
| Calendar booking fails | Verify attendee email format and Calendar ID |
| AI not responding | Check OpenAI API limits or model ID in the workflow |

---

## 📦 Optional Enhancements

- Add WhatsApp integration using Twilio API.
- Embed product catalog with Supabase + vector search.
- Connect Google Sheets for report generation.
- Enable Slack or Discord notifications for new leads.

---

## 👨‍💻 Credits

Developed using:
- **n8n** Automation Platform  
- **OpenAI GPT-4** for AI reasoning  
- **Airtable** for CRM  
- **Google Calendar** for scheduling  

---

## 🏁 License

This project is provided under the MIT License.  
Feel free to modify, distribute, or integrate into your automation stack.

---

### ✨ Ready to Go Live?

Follow the step-by-step guide in:
📘 **Sales_Agent_Complete_Deployment_Guide.docx**

Once everything is configured — activate your workflows and start capturing leads automatically 🚀
