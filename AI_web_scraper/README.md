# AI-Powered Web Scraper with Jina.ai & OpenAI 🕷️

An n8n workflow that automatically scrapes websites using Jina.ai, extracts structured data with OpenAI, and saves results to Google Sheets!

## ✨ How It Works

1. Jina.ai fetches the webpage content
2. OpenAI extracts structured data (name, price, availability, image, link)
3. Results are split and saved to Google Sheets

## 🛠️ Tech Stack

- **n8n** - Workflow automation
- **Jina.ai** - Web scraping
- **OpenAI** - Data extraction
- **Google Sheets** - Data storage

## 🚀 Setup

### Prerequisites
- n8n instance
- Jina.ai API key ([Get one here](https://jina.ai/))
- OpenAI API key
- Google Sheets account

### Import Workflow
1. Open n8n → New Workflow
2. Click **"..."** → **"Import from JSON"**
3. Paste the workflow JSON
4. Click **"Import"**

### Configure

**Replace these:**

| Node | What to Change |
|------|---------------|
| `Jina Fetch` | Replace URL with your target website |
| `Jina Fetch` | Add your Jina.ai API key credentials |
| `OpenAI Chat Model` | Add your OpenAI credentials |
| `Save to Google Sheets` | Connect your own Google Sheet |
| `Information Extractor` | Update schema to match your data |

### Google Sheets Setup
Create a sheet with these columns:
```
name | price | availability | image | link
```

## 💡 Use Cases

- Price monitoring
- Product catalogue scraping
- Competitor research
- Any structured data from websites