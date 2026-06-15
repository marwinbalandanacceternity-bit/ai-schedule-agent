# AI Schedule Agent

An AI-powered scheduling assistant built with **n8n** that sends your daily Google Calendar summary to **Telegram** every morning.

## Features

- **Daily morning briefing** — Fetches your Google Calendar events at 6 AM and sends a formatted summary to Telegram
- **Smart formatting** — Events are listed with times, titles, and locations in a clean Markdown message
- **Empty day handling** — If your calendar is clear, you get a "free day" message instead of silence
- **Timezone-aware** — All times are displayed in your configured timezone (default: Asia/Dubai)
- **Weekly trigger** — Includes a secondary weekly trigger at 9 PM for planning reminders

## How It Works

```
Schedule Trigger (6 AM daily / 9 PM weekly)
    → Google Calendar (fetch today's events)
        → JavaScript Code (format into one message)
            → Telegram Bot (send to your chat)
```

The JavaScript node aggregates all events into a single, well-formatted Telegram message with Markdown, so you get one notification — not one per event.

## Setup

### Prerequisites

- [n8n](https://n8n.io/) installed (`npx n8n` or `npm install -g n8n`)
- A Telegram bot (create via [@BotFather](https://t.me/botfather))
- Google Cloud project with Calendar API enabled + OAuth2 credentials

### Installation

1. Open n8n at `http://localhost:5678`
2. Click **+** > **Import from file**
3. Select `n8n-workflows/schedule-agent-workflow.json`

### Configuration

Replace these placeholders in the imported workflow:

| Placeholder | Where to find it |
|---|---|
| `YOUR_TELEGRAM_CHAT_ID` | Message [@userinfobot](https://t.me/userinfobot) on Telegram |
| `YOUR_GOOGLE_CALENDAR_EMAIL` | Your Google account email |
| `YOUR_GCAL_CREDENTIAL_ID` | Auto-filled when you connect Google Calendar in n8n |
| `YOUR_TELEGRAM_CREDENTIAL_ID` | Auto-filled when you add your Telegram bot token in n8n |

To change the timezone, update `Asia/Dubai` in the Google Calendar node and the JavaScript code node.

### Activate

Toggle the workflow to **Active** in n8n and keep n8n running.

## Example Output

```
☀️ Good morning!
📅 Sunday, June 15

Your schedule:

• AI Agents
   🕐 9:00 AM – 10:30 AM

• Exercise
   🕐 10:30 AM – 11:10 AM
   📍 Gym

• IELTS Prep
   🕐 12:00 PM – 1:00 PM

🔢 3 events today — make it count! 💪
```

## Built With

- [n8n](https://n8n.io/) — Workflow automation
- Google Calendar API
- Telegram Bot API

## Author

Built by [Marwin Balandan](https://github.com/marwinbalandanacceternity-bit)
