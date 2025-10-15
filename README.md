# Security News – n8n Workflow

This project is an n8n workflow that collects daily cybersecurity headlines from a few well-known sources and sends them as a single HTML email every morning.


<img width="632" height="352" alt="workflow" src="https://github.com/user-attachments/assets/f613c300-ac28-4af0-bee5-6747c3e6eff3" />

---

## What it does

- **Triggers automatically** every day at 6 AM (Berlin time)
- **Fetches articles** from three RSS feeds:
  - Heise Security
  - BleepingComputer
  - The Hacker News (Feedburner)
- **Merges** all incoming items
- **Filters** the articles so only posts from the last 24 hours are kept
- **Builds an HTML summary** with title, link, date, and source
- **Sends the summary** to your mailbox via SMTP

The whole workflow runs without manual interaction once it’s active.

---

## Setup

1. **Import the workflow** file into your n8n instance.  
2. **Create an SMTP credential** in n8n:
   - Type: `SMTP`
   - Name: `SMTP account`
   - Fill in your mail server details (for example Gmail with an app password).
3. **Add environment variables** to your n8n environment:
   ```bash
   SMTP_FROM=alerts@yourdomain.tld
   NEWS_TO=you@example.com
