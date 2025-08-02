# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Telegram CAPTCHA bot built with TypeScript that requires users to solve a visual CAPTCHA before sending messages in groups. The bot uses Telegraf for Telegram API integration, Drizzle ORM for database operations, and Neon DB (PostgreSQL) for data persistence.

## Key Commands

### Development

- `npm start` - Run the bot in production mode using tsx
- `npm run dev` - Run with file watching for development
- `npm run build` - Compile TypeScript to JavaScript (outputs to ./dist)

### Database Management

- `npm run db:push` - Apply schema changes to the database
- `npm run db:generate` - Generate SQL migrations from schema changes

## Architecture Overview

### Core Components

1. **Bot Entry Point** (`src/bot.ts`)
   - Main Telegraf bot instance and command handlers
   - Middleware for CAPTCHA verification (`requireCaptcha`)
   - Admin commands (`/stats`, `/reset_user`)
   - Message handling and user session management

2. **CAPTCHA System** (`src/captcha.ts`)
   - `generateCaptchaImage()` - Creates visual CAPTCHAs using Canvas
   - `createCaptchaSession()` - Stores CAPTCHA sessions in database
   - `verifyCaptcha()` - Validates user input against stored session
   - 5-minute expiration, 6-character alphanumeric codes

3. **Database Layer** (`src/db/`)
   - `schema.ts` - Drizzle ORM table definitions (users, captchaSessions, messageLogs)
   - `index.ts` - Neon database connection setup
   - Uses PostgreSQL-specific features (serial, timestamp types)

4. **Authentication** (`src/auth.ts`)
   - Better-Auth configuration with Drizzle adapter
   - Currently minimal setup (no email/password, no social providers)

### Key Patterns

- **User Flow**: Unverified users → Message deletion → `/start` command → CAPTCHA generation → Verification → Message access
- **Rate Limiting**: 30-second cooldown enforced via `lastCaptchaAttempt` timestamp
- **Admin Permissions**: Commands check Telegram chat member status (`creator` or `administrator`)
- **Session Management**: In-memory Map for active CAPTCHA sessions, persistent verification in database

### Database Schema

- **users**: Telegram user data + CAPTCHA verification status
- **captchaSessions**: Temporary CAPTCHA challenges with expiration
- **messageLogs**: Audit trail of blocked/allowed messages

### Environment Requirements

```env
BOT_TOKEN=<telegram_bot_token>
DATABASE_URL=postgresql://<neon_connection_string>
```

### TypeScript Configuration

- Strict mode enabled with all strict checks
- CommonJS module output
- ES2022 target
- Source maps and declarations generated

### Important Implementation Details

- Messages from unverified users are deleted immediately
- CAPTCHA images include noise lines and dots for security
- Bot must be admin in Telegram groups with delete message permissions
- Uses `sql` template tag for raw PostgreSQL queries (e.g., `NOW() - INTERVAL '24 hours'`)
- All timestamps stored as PostgreSQL native timestamp type
