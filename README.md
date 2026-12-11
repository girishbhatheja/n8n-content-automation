# n8n content automation

Self-hosted [n8n](https://n8n.io) workflows that help me run my YouTube Shorts and Instagram Reels channel. A self-study project.

## Workflow 1: Daily idea finder

Finds this week's most viewed short videos on my topics, asks an AI for 5 video ideas in my style, and sends them to my phone.

```mermaid
flowchart LR
    A[Manual trigger] --> B[YouTube Data API<br/>search, last 7 days]
    B --> C[Split Out<br/>10 videos]
    C --> D[Aggregate<br/>titles]
    D --> E[LLM chain<br/>Google Gemini]
    E --> F[Telegram message]
```

| Node | What it does |
|---|---|
| HTTP Request | `GET /youtube/v3/search`: short videos from the last 7 days, sorted by views |
| Split Out | Turns the one API response into one item per video |
| Aggregate | Collects only the titles, to keep the AI prompt small |
| Basic LLM Chain + Gemini | Writes 5 ideas, each with a hook, a message and a shot |
| Send a text message | Delivers the ideas through a Telegram bot |

## Run it

You need Docker, a [YouTube Data API key](https://console.cloud.google.com/), a [Gemini API key](https://aistudio.google.com/apikey) and a Telegram bot from @BotFather.

```bash
docker volume create n8n_data
docker compose up -d
```

1. Open http://localhost:5678 and create your account.
2. Import `workflows/01-daily-idea-finder.json`.
3. Create the credentials and select them in the nodes:

   | Node | Credential type | Note |
   |---|---|---|
   | HTTP Request | Query Auth | Name must be `key`, value is your YouTube API key |
   | Google Gemini Chat Model | Google Gemini API | |
   | Send a text message | Telegram API | Bot token |

4. Replace `YOUR_TELEGRAM_CHAT_ID` in the Telegram node.
5. Click **Execute workflow**.

## Security

- API keys are stored as n8n credentials, never typed into nodes.
- The YouTube key is restricted to the YouTube Data API v3.
- Exported workflows are stripped of credential references and chat IDs, and checked for secrets before each commit.
- n8n listens on `127.0.0.1` only when started with this Compose file.

## Problems I solved

| Symptom | Cause | Fix |
|---|---|---|
| `403 Forbidden` from YouTube | The Query Auth parameter had a label as its name, so no `key` parameter was sent | Set the name to `key` |
| Telegram `400: can't parse entities` | The AI's Markdown symbols broke Telegram's formatting parser | Set Parse Mode to HTML |

## Next

- Run daily with a Schedule Trigger
- Save ideas to a Google Sheet
- Workflows for scripts, titles and captions, and weekly analytics
