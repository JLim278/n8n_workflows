# Email AI Auto-Responder with RAG 📧

An n8n workflow that automatically reads incoming emails, summarizes them, classifies them, and sends AI-generated responses based on a company knowledge base!

## ✨ How It Works

1. IMAP trigger detects new incoming email
2. Email is converted to Markdown for better AI reading
3. DeepSeek R1 summarizes the email
4. Email Classifier determines if it's a company info request
5. AI Agent writes a response using company knowledge base (Qdrant RAG)
6. DeepSeek reviews and formats the email in HTML
7. Response is automatically sent via SMTP

## 🛠️ Tech Stack

- **n8n** - Workflow automation
- **DeepSeek R1** - Email summarization & review (via OpenRouter)
- **OpenAI GPT-4o-mini** - Email classification
- **Qdrant** - Vector database (company knowledge base)
- **Google Drive** - Document storage
- **IMAP/SMTP** - Email sending & receiving

## 🚀 Setup

### Prerequisites
- n8n instance
- Email account with IMAP/SMTP access
- OpenAI API key
- OpenRouter API key (for DeepSeek)
- Qdrant instance
- Google Drive account

### Import Workflow
1. Open n8n → New Workflow
2. Click **"..."** → **"Import from JSON"**
3. Paste the workflow JSON
4. Click **"Import"**

### Configure

**Replace these:**

| Node | What to Change |
|------|---------------|
| `Email Trigger (IMAP)` | Your IMAP credentials |
| `Send Email` | Your SMTP credentials |
| `DeepSeek R1` | Your OpenRouter API key |
| `OpenAI` nodes | Your OpenAI API key |
| `Qdrant Vector Store` | Your Qdrant credentials + `COLLECTION` name |
| `Create/Refresh collection` | Replace `QDRANTURL` and `COLLECTION` |
| `Get folder` | Your Google Drive folder ID |

### Setup Steps

**Step 1: Create Qdrant Collection**
- Replace `QDRANTURL` with your Qdrant URL
- Replace `COLLECTION` with your collection name
- Run the setup workflow to create the collection

**Step 2: Vectorize Company Documents**
- Add your company documents to Google Drive
- Run the vectorization workflow to populate Qdrant
- This becomes the AI's knowledge base for answering emails

**Step 3: Configure Email**
- Connect your IMAP account (incoming emails)
- Connect your SMTP account (outgoing emails)
- Activate the workflow

## 📋 Placeholders to Replace

| Placeholder | Description |
|-------------|-------------|
| `QDRANTURL` | Your Qdrant instance URL |
| `COLLECTION` | Your vector collection name |

## 💡 Use Cases

- Customer service auto-responder
- Business inquiry handling
- FAQ email automation
- Company information requests

## ⚠️ Note

By default only emails classified as **"Company info requests"** get auto-responded to. All other emails are ignored. You can add more categories in the **Email Classifier** node to handle different email types.