# Voice RAG Chatbot with ElevenLabs & OpenAI 🎙️

An n8n workflow that creates an AI-powered voice chatbot for businesses (restaurants, customer service, etc.) using RAG (Retrieval-Augmented Generation) to answer questions from a knowledge base.

## ✨ How It Works

1. Customer speaks to an ElevenLabs voice agent
2. Question is sent to n8n via webhook
3. AI Agent searches the Qdrant vector database for relevant information
4. OpenAI generates a response
5. ElevenLabs converts the response to voice

## 🛠️ Tech Stack

- **n8n** - Workflow automation
- **ElevenLabs** - Voice AI agent
- **OpenAI** - Language model & embeddings
- **Qdrant** - Vector database
- **Google Drive** - Document storage

## 🚀 Setup

### Prerequisites
- n8n instance
- OpenAI API key
- ElevenLabs account
- Qdrant instance
- Google Drive account

### Import Workflow
1. Open n8n → New Workflow
2. Click **"..."** → **"Import from JSON"**
3. Paste the workflow JSON
4. Click **"Import"**

### Configure

**Step 1: Create ElevenLabs Agent**
- Create a new agent on ElevenLabs
- Add a system prompt for your use case
- Add a webhook tool pointing to your n8n webhook URL

**Step 2: Set Up Qdrant Collection**
- Replace `QDRANTURL` with your Qdrant instance URL
- Replace `COLLECTION` with your collection name

**Step 3: Add Your Documents**
- Add documents to your Google Drive folder
- Run the vectorization workflow to populate Qdrant

**Step 4: Add Credentials**
- OpenAI API key
- Qdrant API key
- Google Drive OAuth


## 📋 Placeholders to Replace

| Placeholder | Description |
|-------------|-------------|
| `QDRANTURL` | Your Qdrant instance URL |
| `COLLECTION` | Your vector collection name |
| `AGENT_ID` | Your ElevenLabs agent ID |

## 💡 Use Cases

- Restaurant menu assistant
- Customer service bot
- Business FAQ assistant
- Product information agent