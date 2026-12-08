# n8n AI Automation Projects

Workflows I built while learning from Ed Donner's course *Become an AI Builder in 3 weeks: build low-code AI agents and voice agents in n8n*. They use n8n, Claude, ElevenLabs, Pipedrive, Google Calendar and Firecrawl.

No API keys or credentials are included. Each file only references credentials by name, so you add your own after importing.

## 1. Voice sales agent with n8n sub-agents

An ElevenLabs voice agent (Account Executive Agent) talks to callers. When it needs to do something, it calls one of two n8n workflows through a webhook.

| File | What it does |
|---|---|
| `deal-recording-sub-agent.json` | Looks up the caller in Pipedrive. If the person exists, it creates a deal for them. Sends a Pushover alert for success or failure. |
| `demo-booking-sub-agent.json` | Checks Google Calendar for the requested time slot, books the demo if it's free, and replies to the voice agent with a summary. |

![ElevenLabs agent tools](screenshots/elevenlabs-agent-tools.png)
![Deal recording sub-agent](screenshots/deal-recording-sub-agent.png)
![Demo booking sub-agent](screenshots/demo-booking-sub-agent.png)

## 2. Lead-prospecting agent

A chat-based agent that finds sales prospects for a given query.

| File | What it does |
|---|---|
| `lead-prospecting-agent.json` | Searches with Firecrawl for 5 to 8 candidate companies, scrapes each one to check it fits, stops once it has 3 qualified prospects, and returns them in a fixed JSON format (name, company, role, predicted email, reason). |
| `scrape-tool-safe.json` | Sub-workflow that scrapes one URL. If the page is blocked or fails, it returns a short message instead of an error, so the agent skips that site and moves on. |

The scrape sub-workflow originally had its URL hardcoded, so every scrape failed. I changed it to take the URL from the agent, and the agent now reads each company's site before choosing it.

![Lead-prospecting agent](screenshots/lead-prospecting-agent.png)
![Scrape tool](screenshots/scrape-tool-safe.png)

## Running these yourself

1. In n8n, go to **Workflows**, then **Import from file**, and import each JSON file.
2. Add your own credentials for Anthropic, Pipedrive, Google Calendar, Pushover and Firecrawl.
3. Replace `YOUR_PUSHOVER_USER_KEY` and `your-calendar@example.com` with your own values.
4. In each Anthropic Chat Model node, select your own Anthropic credential.
5. In `lead-prospecting-agent.json`, point the **Call 'Scrape Tool (Safe)'** node at your imported copy of `scrape-tool-safe.json`.
