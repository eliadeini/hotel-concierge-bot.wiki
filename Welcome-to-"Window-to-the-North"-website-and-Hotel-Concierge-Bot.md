# Hotel Concierge Bot

**Before you read about this project, try it yourself — here is a live chat with "Nahariya Expert," the regional-info bot currently running in production:**

### 👉 [Chat with the Nahariya guide bot](https://www.window-to-the-north.co.il/chatbot/nahariya)

Ask it about restaurants, beaches, attractions, or things to do around Nahariya — in Hebrew, English or any other language.

---
## A general backgound

After a long war, when the north of Israel was literally under fire, and many settlements were evacuated, it is time to bring the region back to life.
As a person who was born in Nahariya and has lived here for almost all of my life, it is important for me to help this region recover.

While talking with a friend, who is also a hotel owner in Nahariya, about how to help the city and the region after the war, he came up with the idea for a bot that would help his guests plan their vacation in the city and the area.
This bot should help the hotel's front desk clerk, in case there is one in a small hotel, answer the guests' questions and enhance their enjoyment of their vacation and the region.


## What this project is

A concierge chat bot: it answers questions by combining general LLM knowledge with a local, hand-curated knowledge base ("skills" files), and flags every answer with a structured `found_in_kb` field so it's always clear whether a response came from the curated local knowledge or from the model's general knowledge. Every conversation is logged anonymously for review.

The AI provider (OpenAI / Claude), the knowledge storage, and the messaging channel (WhatsApp, via Twilio or Meta) each sit behind an abstraction layer — all three are swappable through configuration, with no code changes required.

## Where the project stands: Phase 1 vs. Phase 2

- **Phase 1 (live now):** a public **website** chatbot — the Nahariya guide linked above — answering visitor questions about the Nahariya region. This is the current production product.
- **Phase 2 (planned):** a **WhatsApp concierge bot** deployed per hotel, so a single hotel's guests can message the bot directly throughout their stay. This was the original concept for the project (see the planning docs below) and the WhatsApp messaging layer already exists in the codebase, but it isn't the live product yet.

## Key links

- **Live site:** <https://www.window-to-the-north.co.il/chatbot/nahariya>
- **Main README:** [`README.md`](../blob/main/README.md) — setup, running locally, running tests, deployment
- **Strategic plan:** [`hotel_concierge_bot_plan.md`](../blob/main/hotel_concierge_bot_plan.md) — the staged plan behind the project (English translation + original Hebrew)
- **Implementation brief:** [`claude_code_brief_phase1.md`](../blob/main/claude_code_brief_phase1.md) — the technical brief for building the Phase 1 core (English translation + original Hebrew)

## Architecture at a glance

- `app/engines/` — `AIEngine` interface with OpenAI and Claude adapters, chosen per hotel via configuration
- `app/knowledge/` — `KnowledgeSource` interface, currently backed by Markdown files with YAML frontmatter, organized by region and category
- `app/messaging/` — `MessagingProvider` interface with Twilio and Meta WhatsApp adapters (Phase 2)
- `app/ui/` — the browser front ends: the public website (`/chatbot/nahariya`) and a WhatsApp-lookalike demo (`/demo`) for showing prospective hotel clients what the bot will feel like on WhatsApp
- `app/api/` — the `/chat` endpoint, hotel admin endpoints, and the WhatsApp webhooks

## Deployment

Runs on an Ubuntu EC2 instance behind Apache (reverse proxy to a `uvicorn`-served FastAPI app), with HTTPS via Certbot and deploys via GitHub Actions on push to `main`. The live domain, `window-to-the-north.co.il`, already has DNS and HTTPS configured. See the "Deployment" section of the [README](../blob/main/README.md) for the full bootstrap and deploy process.
