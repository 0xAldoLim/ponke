# Ponke

**A private Telegram assistant for your reminders, calendar, spending and decisions.**

Talk to Ponke in plain language in a private Telegram chat. It sets reminders, manages tasks and Google Calendar events, logs expenses from messages or receipt photos, imports bank statements, analyses your spending and helps you think through big decisions. You host it yourself, so your records stay in your own database.

## What you can say

- “Remind me tomorrow at 8 PM to water the plants.” / “Remind me every Friday at 6 PM to review spending.”
- “Gym Friday at 5 PM.” / “What's my schedule tomorrow?”
- “Finish project report by Friday.” / “What tasks are overdue?”
- “Spent 48k on coffee.” / send a photo of a receipt
- “How much did I spend on food this month?” / “Analyze my spending.”
- “Set my monthly budget to 8 million.” / “Export my finances.”
- Send a CSV, XLSX or PDF bank statement to preview and import it
- “What is BTC's price?” / “Should I spend Rp12m on a new PC?”
- “Give me my morning briefing.”

Small, clear actions such as logging a coffee happen immediately. Large amounts, account changes, calendar edits and deletions ask you to confirm first, and anything ambiguous gets a follow-up question instead of a guess.

## Features

- **Reminders and tasks**: one-off and recurring reminders that survive restarts, plus tasks with priorities and deadlines.
- **Google Calendar**: create, find, move and delete events.
- **Expenses**: log spending from text or receipt photos, with duplicate detection and category corrections that Ponke remembers.
- **Statement imports**: CSV, XLSX and text-based PDF statements, with uncertain rows held for your review.
- **Money overview**: budgets, accounts, holdings and net worth, all calculated in code rather than by the AI model.
- **Decision support**: a short “council” of specialist viewpoints for purchases, investments and career choices, with past advice you can look up later.
- **Market data**: crypto, stock and currency prices from public providers, always labelled with their source and time. Ponke never places trades.
- **Daily briefing**: your day's calendar, reminders, tasks and spending in one message.
- **Exports**: Excel and CSV, with optional sync to Google Sheets.

## How your data is handled

- Only Telegram accounts on your allowlist can use the bot, and only in private chats.
- Google sign-in uses OAuth with encrypted tokens. Ponke never asks for your Google password.
- Receipt images are stripped of metadata and not kept on disk.
- The AI model only interprets what you meant. Validated code does the actual work, and the model never writes database queries or runs commands.
- The default model is Google Gemini, which has a free tier. Google's free tier may use submitted data to improve its products, so read its terms before sending sensitive records. OpenAI is also supported.

## Get started

You need Docker, Python 3.12 or later, a Telegram bot token from [BotFather](https://t.me/BotFather) and a Gemini API key from [Google AI Studio](https://aistudio.google.com/api-keys).

```sh
git clone https://github.com/0xAldoLim/ponke.git
cd ponke
cp .env.example .env
python -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.lock
.venv/bin/python -m pip install --no-deps -e .
.venv/bin/python scripts/generate_key.py
```

On Windows, use `Copy-Item` instead of `cp` and `.venv\Scripts\python` instead of `.venv/bin/python`.

Put the generated key, your Telegram token, your Telegram user ID, your Gemini key and a database password into `.env`, then start everything:

```sh
docker compose up -d --build
```

Open your bot in Telegram and send `/start`.

New to self-hosting? The [step-by-step setup](SETUP_STEP_BY_STEP.md) walks through every value, including a low-cost VPS option. The [setup and operations guide](docs/GUIDE.md) covers Google Calendar, Google Sheets, market data providers, deployment, backups and testing in full.

## Built with

Python 3.12, FastAPI, PostgreSQL, SQLAlchemy 2 and Alembic, the Telegram Bot API, Google Calendar and Sheets APIs, and Gemini or OpenAI. Everything runs as one Docker Compose service.

## Limitations

- Live AI interpretation, Telegram delivery and Google sign-in need your own credentials and a quick live check after setup.
- Free market data has gaps, especially for Indonesian stocks and macro data. Missing values are reported as missing, never invented.
- No bank sync, no trading, no automatic currency conversion and no web dashboard.
- Scanned PDF statements are not supported. Export a CSV or XLSX instead.
- Reminder delivery is at-least-once: after a crash, a reminder can occasionally arrive twice.

See the [guide](docs/GUIDE.md#limitations-and-next-steps) for the full list and planned improvements.
