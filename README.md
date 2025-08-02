# Telegram CAPTCHA Bot

A Telegram bot that requires users to complete a CAPTCHA verification before they can send messages in a group. Built with TypeScript, Telegraf, and Neon DB.

## Features

- **CAPTCHA Verification**: Generate image-based CAPTCHAs that users must solve
- **Message Filtering**: Automatically delete messages from unverified users
- **Rate Limiting**: 30-second cooldown between CAPTCHA attempts
- **TypeScript**: Full type safety with TypeScript

## Prerequisites

- Node.js 22+
- A Telegram Bot Token (from [@BotFather](https://t.me/botfather))
- A Neon database account (free tier available at [neon.tech](https://neon.tech))

## Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd telegram-capcha
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env` file in the root directory:

```env
BOT_TOKEN=your_telegram_bot_token_here
DATABASE_URL=postgresql://user:password@host/database?sslmode=require
```

### 4. Set up the database

1. Create a free account at [neon.tech](https://neon.tech)
2. Create a new project and database
3. Copy the connection string from the Neon dashboard
4. Replace the `DATABASE_URL` in your `.env` file with your connection string

### 5. Create database tables

```bash
npm run db:push
```

### 6. Start the bot

```bash
npm start
```

For development with auto-reload:

```bash
npm run dev
```

## Bot Commands

### User Commands

- `/start` - Begin CAPTCHA verification process

### Admin Commands

- `/stats` - View bot statistics (total users, verified users, blocked messages)
- `/reset_user <user_id>` - Reset a user's verification status (reply to message or provide user ID)

## How It Works

1. When a new user tries to send a message in the group, the bot automatically deletes it
2. The user is prompted to use `/start` to begin verification
3. The bot generates a 6-character CAPTCHA image with visual noise
4. User has 5 minutes to solve the CAPTCHA
5. Once verified, the user can send messages freely
6. All message attempts (blocked and allowed) are logged in the database

## Project Structure

```
src/
├── db/
│   ├── schema.ts    # Database schema definitions
│   └── index.ts     # Database connection
├── auth.ts          # Better-Auth configuration
├── captcha.ts       # CAPTCHA generation and verification
└── bot.ts           # Main bot logic
```

## Scripts

- `npm start` - Start the bot
- `npm run dev` - Start with auto-reload
- `npm run build` - Compile TypeScript
- `npm run db:push` - Apply database schema
- `npm run db:generate` - Generate database migrations

## Configuration

### Bot Settings

The bot includes several configurable settings:

- **CAPTCHA expiration**: 5 minutes (in `captcha.ts`)
- **Rate limit cooldown**: 30 seconds (in `bot.ts`)
- **CAPTCHA length**: 6 characters (in `captcha.ts`)

### Adding the Bot to Your Group

1. Add the bot to your Telegram group
2. Make the bot an administrator with these permissions:
   - Delete messages
   - Ban users (optional, for future features)
   - Pin messages (optional)

## Security Features

- Rate limiting to prevent CAPTCHA spam
- Case-insensitive CAPTCHA verification
- Automatic message deletion for unverified users
- Admin-only commands with permission checks
- All user data stored securely in PostgreSQL

## Technologies Used

- **[Telegraf](https://telegraf.js.org/)** - Telegram Bot API framework
- **[TypeScript](https://www.typescriptlang.org/)** - Type-safe JavaScript
- **[Drizzle ORM](https://orm.drizzle.team/)** - TypeScript ORM
- **[Neon](https://neon.tech/)** - Serverless PostgreSQL
- **[Better-Auth](https://www.better-auth.com/)** - Authentication library
- **[Canvas](https://www.npmjs.com/package/canvas)** - CAPTCHA image generation

## License

MIT
