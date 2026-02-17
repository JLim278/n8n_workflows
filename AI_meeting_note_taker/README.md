# Real-Time Meeting AI Agent 🤖

An n8n workflow that automatically joins virtual meetings, transcribes conversations in real-time, and uses an AI agent to capture notes and respond to triggers during the meeting.

## ✨ How It Works

1. Bot joins a meeting (Google Meet, Zoom, etc.) via Recall.ai
2. Real-time transcription is captured via AssemblyAI
3. Transcriptions are stored in a Supabase database
4. AI Agent monitors for keyword triggers (e.g. "Jimmy")
5. When triggered, OpenAI assistant generates insights and notes

## 🛠️ Tech Stack

- **n8n** - Workflow automation
- **Recall.ai** - Meeting bot (joins & records meetings)
- **AssemblyAI** - Real-time transcription
- **OpenAI** - AI assistant for insights
- **Supabase/PostgreSQL** - Database storage

## 🚀 Setup

### Prerequisites
- n8n instance
- Recall.ai API key
- OpenAI API key
- Supabase account

### Database Setup
Create the following table in Supabase:
```sql
create table
  public.data (
    id uuid not null default gen_random_uuid(),
    date_created timestamp with time zone not null default (now() at time zone 'utc'::text),
    input jsonb null,
    output jsonb null,
    constraint data_pkey primary key (id)
  ) tablespace pg_default;
```

### Import Workflow
1. Open n8n → New Workflow
2. Click **"..."** → **"Import from JSON"**
3. Paste the workflow JSON
4. Click **"Import"**

### Configure

**Replace these placeholders:**

| Placeholder | Where | Description |
|-------------|-------|-------------|
| Meeting URL | `Scenario 1 Start` node | Your meeting URL |
| Recall.ai credentials | `Create Recall bot` node | Your Recall.ai API key |
| OpenAI credentials | All OpenAI nodes | Your OpenAI API key |
| Supabase credentials | `Create data record` node | Your Supabase credentials |
| PostgreSQL credentials | All Postgres nodes | Your database credentials |
| n8n webhook URL | `Create Recall bot` node | Your n8n webhook URL |

### Keyword Trigger
By default the workflow triggers on the word **"Jimmy"**. To change it:
- Open the **"If Jimmy word"** node
- Replace `Jimmy` with your trigger word

## 📋 Two Scenarios

### Scenario 1 - Start Meeting Bot
Manually trigger to send bot into a meeting:
1. Set your meeting URL
2. Bot joins and starts transcribing
3. Creates OpenAI thread and database record

### Scenario 2 - Real-Time Processing
Handles live transcription webhooks:
1. Receives transcription from Recall.ai
2. Stores in database
3. Checks for keyword trigger
4. If triggered → AI Agent generates notes

## 💡 Use Cases

- Automated meeting notes
- Real-time meeting insights
- Keyword-triggered AI responses
- Meeting transcription storage