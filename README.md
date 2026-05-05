#  AI-Powered LinkedIn Lead Generation & Personalized Outreach

###  Overview
This n8n workflow is a complete lead generation pipeline that transforms a simple description (e.g., "Find 50 estate agents in London") into a structured list of leads with ready-to-send, hyper-personalized messages. It eliminates manual research by combining web scraping with advanced AI reasoning.

###  How It Works
1. **Natural Language Input**: A user submits a request via an n8n Form.
2. **Intent Parsing**: GPT-4o-mini converts the request into a structured JSON query (Keyword, Location, Count) using strict schema mapping.
3. **Automated Scraping**: An Apify Actor searches LinkedIn for matching profiles.
4. **Deep Research**: The workflow loops through each lead, using a second Apify Actor to scrape their latest posts and profile data.
5. **AI Personalization**: An LLM analyzes the lead's recent activity to draft a 2-3 sentence "human-sounding" opening message—avoiding salesy templates.
6. **Data Consolidation**: Name, Profile URL, and the Custom Message are appended to a Google Sheet.

###  Tech Stack
- **Orchestration**: n8n
- **Scraping Engine**: Apify (LinkedIn Lead & Profile Scrapers)
- **AI/LLM**: OpenAI GPT-4o-mini (Advanced Prompt Engineering)
- **Storage**: Google Sheets API

###  Key Innovation
The core strength of this project is the **personalization logic**. By feeding the scraper's raw JSON output back into an LLM with specific "human-tone" guardrails, the system generates outreach that actually gets responses, rather than looking like automated spam.
