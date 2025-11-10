# AI News Agent

**What it does**  
AI News Agent automatically collects recent news from multiple RSS feeds, summarizes and ranks items, and sends a styled HTML email digest every morning. It includes separate handling for India vs Global news sectors and enforces per-category caps to ensure diversity of topics.

**Features**
- Collects articles from configured RSS feeds across India + Global sectors.
- Scores & ranks candidate articles, filters duplicates, composes short summaries.
- Builds a clean HTML email (headline, short summary, “why it matters”, source & link).
- Sends the digest via Gmail SMTP.
- Can be scheduled to run automatically daily at 08:00 using Windows Task Scheduler.
- Configured with environment variables stored in `.env` (OpenAI key, Gmail creds, recipient).

---

## Getting started (local)

1. Clone repo:
```bash
git clone https://github.com/ramakrishnajalakam679-cmd/ai-news-agent.git
cd ai-news-agent
# ai-news-agent
