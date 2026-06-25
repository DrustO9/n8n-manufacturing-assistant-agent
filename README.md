# n8n — Manufacturing Assistant Agent ("Sneha")

A multi-channel **AI manufacturing coordinator** built in [n8n](https://n8n.io/). The agent — "Sneha" —
helps manage vendor and supplier communications: comparing quotes, following up on delivery updates,
tracking purchase orders, and escalating delays, with a human-in-the-loop approval step for
high-impact actions.

## What it does

The agent is reachable through several entry points and is backed by OpenAI (GPT-4o-mini) with
conversation memory:

- **Microsoft Outlook Trigger** — reacts to new incoming emails.
- **Microsoft Teams Webhook** — responds when the bot is tagged.
- **Schedule Trigger** — proactively follows up when there's been no update for a couple of days.
- **Chat Trigger** — for direct testing.

It uses an **Outlook MCP server + client** to expose email and calendar capabilities as agent tools:

- Send, read, and draft Outlook emails
- Create, retrieve, and update Outlook calendar events

For high-impact decisions (placing orders, contract changes, vendor escalations), the agent first
sends a proposal to **Microsoft Teams** and waits for explicit human **approval** before acting.

## Nodes & flow

```
Outlook / Teams / Schedule / Chat triggers → AI Agent (GPT-4o-mini + memory)
   → Outlook tools (email + calendar) via MCP
   → Microsoft Teams "send & wait for approval" for critical actions
```

## Requirements

- An n8n instance (cloud or self-hosted) with the LangChain / MCP nodes
- **Microsoft Outlook** OAuth2 credential
- **Microsoft Teams** OAuth2 credential
- **OpenAI** credential
- A reachable n8n MCP (SSE) endpoint for the Outlook tools

## Setup

1. Import the workflow JSON into n8n.
2. Connect your Outlook, Teams, and OpenAI credentials.
3. Replace the placeholders with your own values:
   - `YOUR_OUTLOOK_CALENDAR_ID`
   - `YOUR_TEAMS_CHAT_ID` / `YOUR_TENANT_ID`
   - the MCP `sseEndpoint` host (`your-n8n-instance.example.com`)
   - the monitored mailbox address in the trigger notes
4. Review the agent's **system prompt** to fit your team's processes and approval policy.

## Security note

Email addresses, calendar IDs, Teams chat/tenant IDs, and the internal n8n host have all been
replaced with placeholders. Provide your own values via n8n credentials and node configuration.
