# n8n content automation

Self-hosted [n8n](https://n8n.io) workflows that help me run my YouTube Shorts and Instagram Reels channel. A self-study project by Girish Bhatheja.

## Workflow 1: Daily idea finder

Every day at 11:00 it finds this week's most viewed short videos on my topics, asks an AI for 5 video ideas in my style, saves them to a Google Sheet and sends them to my phone.

```mermaid
flowchart LR
    S[Schedule<br/>daily 11:00] --> B[YouTube Data API<br/>search, last 7 days]
    M[Manual trigger] --> B
    B --> C[Split Out<br/>10 videos]
    C --> D[Aggregate<br/>titles]
    D --> E[LLM chain<br/>Google Gemini]
    E --> G[Google Sheets<br/>append row]
    G --> F[Telegram message]
```

| Node | What it does |
|---|---|
| Schedule Trigger | Starts the workflow daily at 11:00 (Europe/Berlin) |
| HTTP Request | `GET /youtube/v3/search`: short videos from the last 7 days, sorted by views |
| Split Out | Turns the one API response into one item per video |
| Aggregate | Collects only the titles, to keep the AI prompt small |
| Basic LLM Chain + Gemini | Writes 5 ideas, each with a hook, a message and a shot |
| Append row in sheet | Saves date, ideas and status to a "Content Tracker" sheet |
| Send a text message | Delivers the ideas through a Telegram bot |

## Run it

You need Docker, a [YouTube Data API key](https://console.cloud.google.com/), a [Gemini API key](https://aistudio.google.com/apikey), a Telegram bot from @BotFather and a Google OAuth client with the Sheets and Drive APIs enabled.

```bash
docker volume create n8n_data
docker compose up -d
```

1. Open http://localhost:5678 and create your account.
2. Create a Google Sheet with the headings `date`, `idea`, `status`, `script`.
3. Import `workflows/01-daily-idea-finder.json`.
4. Create the credentials and select them in the nodes:

   | Node | Credential type | Note |
   |---|---|---|
   | HTTP Request | Query Auth | Name must be `key`, value is your YouTube API key |
   | Google Gemini Chat Model | Google Gemini API | |
   | Append row in sheet | Google Sheets OAuth2 | Redirect URI: `http://localhost:5678/rest/oauth2-credential/callback` |
   | Send a text message | Telegram API | Bot token |

5. Replace `YOUR_GOOGLE_SHEET_URL` and `YOUR_TELEGRAM_CHAT_ID`.
6. Click **Execute workflow** to test, then **Publish** to enable the schedule.

## Security

- API keys and OAuth tokens are stored as n8n credentials, never typed into nodes.
- The YouTube key is restricted to the YouTube Data API v3.
- Exported workflows are stripped of credential references, chat IDs and sheet links, and checked for secrets before each commit.
- n8n listens on `127.0.0.1` only when started with this Compose file.

## Problems I solved

| Symptom | Cause | Fix |
|---|---|---|
| `403 Forbidden` from YouTube | The Query Auth parameter had a label as its name, so no `key` parameter was sent | Set the name to `key` |
| Telegram `400: can't parse entities` | The AI's Markdown symbols broke Telegram's formatting parser | Set Parse Mode to HTML |
| Telegram text lost its input after adding the Sheets step | `$json` refers to the previous node, which was now Google Sheets | Reference the AI node by name: `$('Basic LLM Chain').item.json.text` |

## Changelog

### 2026-12-11, 15:13 CET
- Added a daily Schedule Trigger at 11:00
- Added Google Sheets logging (date, idea, status)
- Fixed the Telegram text to read from the AI step

### 2026-12-11, first version
- YouTube search, Gemini idea generation and Telegram delivery
- Docker Compose setup

## Next

- Workflow 2: write a script for each approved idea
- Workflows for titles and captions, and weekly analytics
