### 🔗 Live demo: **[aura-meets.vercel.app](https://aura-meets.vercel.app)**
No sign-up needed. You land in a seeded demo workspace.

# Aura

An AI meeting notetaker. It records the call, transcribes it, writes the summary and action items, and lets you search and chat across every meeting you've had.

![Overview](docs/screenshots/calls.png)

## What makes it different

- **You can talk to the notetaker mid-call.** Say *"Hey Aura, what did we decide on pricing last week?"* and it answers out loud, pulling from your past meetings.
- **It won't leak to guests.** When someone outside your team is on the call, Aura leaves protected meetings out of its search and refuses questions about pricing, revenue and similar topics.
- **A real call, not a fake bot.** The test room puts you on a two-way voice call with an AI participant (Gemini Live). The recording, transcript and speaker labels all come from that real conversation.
- **Two models check every Ask.** A Groq model screens each question for scope, jailbreak attempts and unsafe content before it reaches Gemini, so a prompt that tricks one vendor's model still has to get past the other.
- **Alerts that understand meaning.** "Sounds like churn risk" matches by meaning, and "mentions *churn*" matches the exact word. Both run over every new meeting.

## Tour

**Meeting page.** The recording plays in sync with the transcript, which you can filter by speaker. The summary can be rewritten as General, Sales, 1:1 or Standup.

![Meeting](docs/screenshots/meeting.png)

**Action items.** Each one has an owner and a due date, and links to the moment in the call where it was agreed.

![Action items](docs/screenshots/actions.png)

**Ask.** Chat across all your meetings. Answers cite the meetings and timestamps they came from.

![Ask](docs/screenshots/ask.png)

**Semantic search.** Finds moments by meaning, not just keywords.

![Search](docs/screenshots/search.png)

**Alerts.** Name a topic once and get flagged whenever it comes up in any meeting.

![Alerts](docs/screenshots/alerts.png)

**Test meeting room.** Join a live call. Recording starts automatically, and "Hey Aura" reaches the notetaker.

![Room](docs/screenshots/room.png)

## Stack

Next.js 16 · Gemini (Live API, summaries, embeddings) · Neon Postgres + pgvector · Groq guardrail · Vercel Blob · Drizzle

## Run locally

```bash
cp .env.example .env.local   # fill in keys (every service has a free tier)
npm install
npm run db:push && npm run seed
npm run dev
```
