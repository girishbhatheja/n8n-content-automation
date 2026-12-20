# n8n content automation

Self-hosted [n8n](https://n8n.io) workflows that help me run my YouTube Shorts and Instagram Reels channel. A self-study project by Girish Bhatheja.

## Workflow 1: Daily idea finder

Every day at 11:00 it finds this week's most viewed short videos on my topics, asks an AI to pick 5 of them for me. Each idea has two versions: A is the original video's idea (with its link), B is the AI's recreation of it in my style. It saves them to a Google Sheet and sends them to my phone.

```mermaid
flowchart LR
    S[Schedule<br/>daily 11:00] --> B[YouTube Data API<br/>search, last 7 days]
    M[Manual trigger] --> B
    B --> C[Split Out<br/>10 videos]
    C --> D[Aggregate<br/>titles]
    D --> E[LLM chain<br/>Google Gemini]
    E --> P[Split Out<br/>5 ideas, 2 versions]
    P --> G[Google Sheets<br/>one row per idea]
    G --> F[Telegram message]
```

| Node | What it does |
|---|---|
| Schedule Trigger | Starts the workflow daily at 11:00 (Europe/Berlin) |
| HTTP Request | `GET /youtube/v3/search`: short videos from the last 7 days, sorted by views |
| Split Out | Turns the one API response into one item per video |
| Aggregate | Collects only the titles, to keep the AI prompt small |
| Basic LLM Chain + Gemini | Picks 5 videos and recreates each idea, as structured output (Structured Output Parser) |
| Split Out | Turns the list of ideas into one item per idea |
| Append row in sheet | Saves id, date, idea and status to a "Content Tracker" sheet |
| Send a text message | Delivers the ideas through a Telegram bot |

## Workflow 2: Script writer

I control it from Telegram. Every minute it checks my bot for a new command and writes two 30 to 45 second Hinglish scripts so I can choose.

| I send | What happens |
|---|---|
| `approve 2` | Two scripts for idea 2: A follows the original video, B the AI's recreation |
| `pick A` / `pick B` | Marks the script I chose in the sheet |
| `new <topic>` | Adds the topic to the sheet and writes two scripts for it |
| `remake shorter` | Writes two new scripts, following my instruction |

```mermaid
flowchart LR
    S[Schedule<br/>every minute] --> T[Telegram getUpdates]
    T --> F[Filter<br/>my chat, known command]
    F --> D[Remove Duplicates]
    D --> I{new topic?}
    I -->|yes| A[Add row]
    I -->|no| G[Read sheet]
    A --> G
    G --> P[Pick the right row]
    P --> K{row found?}
    K -->|no| N[Telegram: nothing found]
    K -->|yes| Q{pick?}
    Q -->|yes| V[Save choice<br/>and confirm]
    Q -->|no| Y[YouTube<br/>same video, or search]
    Y --> C[Top comments]
    C --> L[Script A<br/>Google Gemini]
    L --> LB[Script B<br/>Google Gemini]
    LB --> U[Save both in sheet]
    U --> M[Send to Telegram]
```

n8n has no public address, so Telegram cannot call it. The workflow polls `getUpdates` instead.

## Run it

You need Docker, a [YouTube Data API key](https://console.cloud.google.com/), a [Gemini API key](https://aistudio.google.com/apikey), a Telegram bot from @BotFather and a Google OAuth client with the Sheets and Drive APIs enabled.

```bash
docker volume create n8n_data
docker compose up -d
```

1. Open http://localhost:5678 and create your account.
2. Create a Google Sheet with the headings `id`, `date`, `idea`, `status`, `script`. Copy `.env.example` to `.env` and add your bot token and chat ID.
3. Import both files in `workflows/`.
4. Create the credentials and select them in the nodes:

   | Node | Credential type | Note |
   |---|---|---|
   | HTTP Request | Query Auth | Name must be `key`, value is your YouTube API key |
   | Google Gemini Chat Model | Google Gemini API | |
   | Append row in sheet | Google Sheets OAuth2 | Redirect URI: `http://localhost:5678/rest/oauth2-credential/callback` |
   | Send a text message | Telegram API | Bot token |

5. Replace `YOUR_GOOGLE_SHEET_URL` and `YOUR_TELEGRAM_CHAT_ID`.
6. Click **Execute workflow** to test, then **Publish** to enable the schedule.

## Hosting

n8n runs 24/7 on an Oracle Cloud Always Free server (Ubuntu, Docker Compose). Setup steps, problems and interview notes: [docs/ORACLE_SERVER_SETUP.md](docs/ORACLE_SERVER_SETUP.md).

## Security

- API keys and OAuth tokens are stored as n8n credentials, never typed into nodes.
- The YouTube key is restricted to the YouTube Data API v3.
- Exported workflows are stripped of credential references, chat IDs and sheet links, and checked for secrets before each commit.
- n8n listens on `127.0.0.1` only when started with this Compose file. On the server I open the editor through an SSH tunnel, so only SSH is reachable from outside.
- The bot token lives in `.env` (ignored by Git) and is read with `$env`. This needs `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`, which lets any workflow read the container's environment variables, so only import workflows you trust.

## Problems I solved

| Symptom | Cause | Fix |
|---|---|---|
| `403 Forbidden` from YouTube | The Query Auth parameter had a label as its name, so no `key` parameter was sent | Set the name to `key` |
| Telegram `400: can't parse entities` | The AI's Markdown symbols broke Telegram's formatting parser | Set Parse Mode to HTML |
| The script was saved in a blank row | Missing quotes in `$('Limit')` left the match `id` empty | Restore the quotes |
| The workflow stopped with no error | A whole paragraph was used as the YouTube search, which returned 0 videos | Search with the first 4 words only |
| `approve` got no reply | The YouTube search returned no videos, so the run ended early | Fetch the idea's own video, and continue even with no results |
| Telegram text lost its input after adding the Sheets step | `$json` refers to the previous node, which was now Google Sheets | Reference the AI node by name: `$('Basic LLM Chain').item.json.text` |

## Changelog

### 2026-12-20, 02:57 CET
- Moved n8n to an Oracle Cloud Always Free server, so Telegram works 24/7
- Added a step-by-step setup guide: [docs/ORACLE_SERVER_SETUP.md](docs/ORACLE_SERVER_SETUP.md)

### 2026-12-16, 14:45 CET
- 5 ideas from real videos, each with an original and a recreated version
- Two scripts per approve, with `pick A` / `pick B`
- Scripts are still written when YouTube returns nothing, and a reply is sent when no row matches

### 2026-12-16, 10:11 CET
- Added Workflow 2: script writer controlled from Telegram (approve, new, remake)
- Workflow 1 now saves one row per idea, each with an id

### 2026-12-11, 15:13 CET
- Added a daily Schedule Trigger at 11:00
- Added Google Sheets logging (date, idea, status)
- Fixed the Telegram text to read from the AI step

### 2026-12-11, first version
- YouTube search, Gemini idea generation and Telegram delivery
- Docker Compose setup

## Next

- Workflows for titles and captions, and weekly analytics
