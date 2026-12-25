# n8n content automation

A self-hosted content pipeline for my YouTube Shorts and Instagram Reels channel, built with [n8n](https://n8n.io), Google Gemini and Telegram. I run all of it from my phone through a Telegram bot. A self-study project by Girish Bhatheja.

## How it works

1. **Ideas:** every day Workflow 1 finds 5 ideas from real, trending videos and sends them to me.
2. **Scripts:** I reply `approve 2` and Workflow 2 writes two scripts. I pick one and film it.
3. **Metadata:** I drop the finished video into a Drive folder and Workflow 3 watches it with Gemini. It writes the title, descriptions and hashtags and gives the video a number.
4. **Scheduling:** I answer in plain words, for example `1 tomorrow 9 am`, and the bot saves the publish time in Berlin time.
5. **Posting:** at that time Workflow 4 uploads the video to YouTube, then to Instagram, and sends me the links.

Everything is logged in one Google Sheet, so I can see every idea, script and video in one place.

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

## Workflow 3: Metadata generator and scheduling

When I drop a finished video into a Google Drive folder, Gemini watches it and writes the title, YouTube description, Instagram caption and hashtags. The video gets a number, a row in a `Reels` tab, and a Telegram message that asks when to publish it. The time is always Berlin time (CET or CEST).

```mermaid
flowchart LR
    D[Drive folder<br/>new video] --> L[Download]
    L --> G[Gemini watches the video<br/>title, descriptions, hashtags]
    G --> F[Split Fields<br/>one item per video]
    F --> R[Read Reels]
    R --> N{already added?}
    N -->|yes| W[Telegram: exists as video number]
    N -->|no| S[Save row with video number]
    S --> Q[Telegram: when should I publish it?]
```

The Script Writer workflow also reads my replies to that question, so one bot handles everything:

| I send | What happens |
|---|---|
| `1 tomorrow 9 am` | Video 1 is scheduled. Gemini reads free wording: `day after tomorrow morning`, `coming Tuesday at 6 pm`, `24.12 at 10` |
| `1 tomorrow 9 am, 2 Friday 6 pm` | Several videos in one message |
| `cancel 2` | Removes the time, the video waits again |
| `delete 3` | The video will never be published (the row stays, marked `deleted`) |
| `cancel 3 and schedule 4 tomorrow at 11 am` | Several actions in one message |
| `schedule` | Lists what is scheduled, what waits for a time, and what was published in the last 3 days, each with its title |

Cancel and delete only work when I name the video by number or title, so the workflow never guesses. Uploading the same file again does not add a row: the bot tells me which number it already has.

The `Reels` tab needs these columns in row 1: `id, date, file_name, title, youtube_description, instagram_caption, hashtags, publish_time, status, file_link, video_no, instagram_status`. Statuses are `awaiting_time`, `scheduled`, `publishing`, `published`, `failed` and `deleted`.

## Workflow 4: Publisher

Every 5 minutes it looks for one video that is `scheduled` and whose time has passed. It downloads the file from Drive, uploads it to YouTube, then posts it to Instagram as a Reel.

```mermaid
flowchart LR
    S[Every 5 minutes] --> R[Read Reels] --> D{video due?}
    D -->|yes| F[Download from Drive]
    F --> Y[Upload to YouTube]
    Y --> YM[Sheet + Telegram]
    F --> C{under 300 MB?}
    C -->|yes| IC[Instagram: create container]
    IC --> IU[Resumable upload]
    IU --> IW[Wait until processed]
    IW --> IP[Publish Reel]
    IP --> IM[Sheet + Telegram]
    C -->|no| X[Telegram: failed]
```

- The video goes straight from my server to Instagram (resumable upload), so it never needs a public link.
- Instagram allows 5 hashtags, so only the first five are sent. YouTube gets all of them.
- YouTube treats a vertical video of up to 3 minutes as a Short.
- To skip Instagram for one video, put `posted` in its `instagram_status` cell.

Status: YouTube posting is tested. The Instagram branch is built and its tokens are checked, but it has not yet posted a real video.

### Setup

1. **YouTube:** a Google Cloud OAuth client (Web application) with the YouTube Data API v3 enabled, saved in n8n as a YouTube OAuth2 credential. While the app is in Testing, add your channel's account as a test user. The sign-in then expires every 7 days.
2. **Instagram:** a professional account linked to a Facebook Page, and a Meta app with `instagram_basic`, `instagram_content_publish`, `pages_show_list`, `pages_read_engagement` and `business_management`.
3. Save the Page token twice: as a **Facebook Graph API** credential, and as a **Header Auth** credential (name `Authorization`, value `OAuth <token>`) for the upload step.
4. Replace `YOUR_INSTAGRAM_ACCOUNT_ID` and `YOUR_GOOGLE_SHEET_URL`, and add the column `instagram_status` to the `Reels` tab.

## Run it

You need Docker, a [YouTube Data API key](https://console.cloud.google.com/), a [Gemini API key](https://aistudio.google.com/apikey), a Telegram bot from @BotFather and a Google OAuth client with the Sheets and Drive APIs enabled.

```bash
docker volume create n8n_data
docker compose up -d
```

1. Open http://localhost:5678 and create your account.
2. Create a Google Sheet with the headings `id`, `date`, `idea`, `status`, `script`. Copy `.env.example` to `.env` and add your bot token and chat ID.
3. Import the files in `workflows/`.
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
| Telegram `400: can't parse entities` when a message contained a file name | `_` in `IMG_4373.MOV` was read as Markdown formatting | Send the message as HTML and escape `&`, `<` and `>` |
| Only one of two videos dropped together was saved | The code node read only the first item | Loop over every item and pair each with its own file |
| `schedule` got no reply | A deleted node left a gap, so the data never reached the next step | Reconnect the line |
| A due video was never uploaded | The sheet shows `0:55`, and the code expected two-digit hours | Parse the hour with `H` instead of `HH` |
| Google `403 access_denied` at sign-in | The OAuth client in n8n belonged to another project than the one with the test user | Create the client in the project where the test user is |

## Changelog

### 2026-12-25
- Added Workflow 4: scheduled videos are uploaded to YouTube automatically
- Added the Instagram Reels branch with a size check and Telegram messages (not yet tested with a real post)

### 2026-12-21
- Added Workflow 3: a new video in a Drive folder gets a title, descriptions and hashtags from Gemini, a video number, a sheet row and a Telegram question about the publish time
- The Script Writer now reads my replies: free-wording times, `schedule`, `cancel`, `delete`, several actions in one message
- Duplicate uploads are detected and reported instead of added twice
- Several videos in one batch are numbered one after the other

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

- Test Instagram posting with a real video
- Publish the Google app, so the YouTube sign-in does not expire weekly
- Scripts that sound like me, using my own reels as examples
- Weekly analytics
