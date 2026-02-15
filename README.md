<div align="center">

<img src="https://i.postimg.cc/hvsshWdC/summarizer-cover.jpg" alt="Summarizer Banner" width="100%"/>

<br/>
<br/>

# Summarizer

### AI-Powered Chat Summaries for Telegram

*Catch up on any group conversation in seconds. One command. Instant summary.*

<br/>

[How It Works](#how-it-works) · [Key Features](#key-features) · [Commands](#commands) · [Get Started](#get-started)

<br/>

---

</div>

<br/>

## About

**Summarizer** is a Telegram bot that uses AI to generate concise summaries of group chat conversations. Miss hundreds of messages? Just type `/sum` and get up to speed instantly — in whatever language your chat speaks.

Managed entirely through Telegram. Add the bot, grant permissions, summarize.

<br/>

## How It Works

```
Add the bot to your group chat
        ↓
Bot silently collects messages in the background
        ↓
Someone types /sum [number of messages]
        ↓
AI reads the conversation and detects the language
        ↓
A clean, structured summary is sent to the group
        ↓
Cooldown activates to prevent spam
```

<br/>

## Key Features

| | Feature | Description |
|---|---|---|
| **AI** | Smart Summarization | Uses GPT-4o-mini to produce accurate, context-aware summaries |
| **Language** | Auto-Detection | Automatically responds in the same language as the chat |
| **VIP** | Premium Tier | Faster cooldowns, encrypted message storage, and message memorization |
| **Payments** | Flexible Billing | Subscribe via Telegram Stars or cryptocurrency (Cryptomus) |
| **Security** | Encryption | VIP messages are encrypted at rest using Fernet symmetric encryption |
| **Admin** | Broadcast Tools | Post announcements to all groups or users directly from Telegram |
| **Safety** | Access Control | Admin-only commands and per-chat cooldown system |

<br/>

## Commands

### General

| Command | Context | Description |
|---|---|---|
| `/start` `/help` | DM / Group | Show welcome message and menu |
| `/sum [limit]` | Group | Summarize the last N messages (default: 300, min: 10) |
| `/subscription` | DM | View subscription options and payment methods |
| `/faq` | DM / Group | Display frequently asked questions |
| `/support` | DM / Group | Get support channel link |
| `/install` | DM | Get a link to add the bot to your group |
| `ping` | Group | Bot responds with "pong" |

### Admin

| Command | Description |
|---|---|
| `/post [limit]` | Broadcast a message to groups |
| `/user_post [limit]` | Broadcast a message to users |
| `/debug` | Receive bot log files |
| `/gift user_id [message]` | Grant VIP status to a user |

<br/>

## VIP vs Free

| | Free | VIP |
|---|---|---|
| Summarization | Yes | Yes |
| Cooldown | 10 minutes | 1 minute |
| Message Memorization | In-memory only | Encrypted file storage |
| Duration | — | 30 days |
| Expiration Reminders | — | 10-day warning |

<br/>

## Under the Hood

| Component | Technology |
|---|---|
| Bot Framework | Aiogram 3 |
| AI Engine | OpenAI GPT-4o-mini |
| Database | Firebase Realtime Database |
| Encryption | Fernet (cryptography) |
| Payments | Telegram Stars, Cryptomus |
| Language | Python 3.8+ |

<br/>

## Project Structure

```
summarizer/
├── main.py                    # Entry point & VIP status checker
├── requirements.txt
└── app/
    ├── constants/
    │   ├── config.ini         # API keys & settings
    │   └── wrap.py            # Constants & message templates
    ├── handlers/
    │   ├── start.py           # /start, /help, bot join events
    │   ├── summarize.py       # /sum & message collection
    │   ├── subscription.py    # Payments & VIP activation
    │   ├── post.py            # Admin broadcasts
    │   ├── gift.py            # Admin VIP gifting
    │   ├── debug.py           # Admin log access
    │   ├── faq.py             # FAQ display
    │   ├── support.py         # Support link
    │   ├── installation.py    # Bot install helper
    │   └── ping.py            # Ping/pong
    ├── database/
    │   └── db.py              # Firebase operations
    ├── utils/
    │   ├── summarize_ai.py    # OpenAI integration
    │   └── encryption.py      # Message encryption
    └── keyboards/
        ├── reply.py           # Menu buttons
        └── inline.py          # Inline buttons
```

<br/>

## Get Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/MistixM/Summarizer.git
   cd summarizer
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure** — fill in `app/constants/config.ini` with your API keys:
   - Telegram Bot Token
   - OpenAI API Key
   - Firebase credentials
   - Cryptomus API keys (optional, for crypto payments)

4. **Run**
   ```bash
   python main.py
   ```

<br/>
