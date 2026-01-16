# Market Data Discord Bot

## Overview

This is a Discord bot application that monitors RSS feeds for market-related news (Trump politics, semiconductors, commodities) and automatically posts relevant articles to a Discord channel. The system includes a web dashboard for monitoring bot status, viewing posted articles, and checking system logs.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state with automatic polling (5-second intervals for real-time feel)
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom dark theme configuration and CSS variables for theming
- **Animations**: Framer Motion for smooth UI transitions

### Backend Architecture
- **Runtime**: Node.js with Express server
- **Language**: TypeScript with ESM modules
- **API Pattern**: RESTful endpoints defined in shared routes file with Zod schemas for type safety
- **Bot Integration**: Discord.js client running alongside the Express server
- **RSS Parsing**: rss-parser library for fetching and parsing news feeds

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM
- **Schema Design**: Three main tables:
  - `posted_articles`: Tracks articles sent to Discord (URL, title, source, topic, score, Discord message ID)
  - `bot_logs`: System logging for dashboard display (level, message, timestamp)
  - `bot_metadata`: Key-value store for bot configuration and state
- **Migrations**: Drizzle Kit for database schema management

### Project Structure
```
client/           # React frontend application
├── src/
│   ├── components/   # UI components including shadcn/ui
│   ├── hooks/        # React Query hooks for API calls
│   ├── pages/        # Page components (Dashboard)
│   └── lib/          # Utilities and query client setup
server/           # Express backend
├── bot.ts        # Discord bot implementation
├── routes.ts     # API route handlers
├── storage.ts    # Database access layer
└── db.ts         # Database connection
shared/           # Shared code between client/server
├── schema.ts     # Drizzle database schema
└── routes.ts     # API route definitions with Zod schemas
```

### Build System
- **Development**: Vite dev server with HMR proxied through Express
- **Production**: Vite builds frontend to `dist/public`, esbuild bundles server to `dist/index.cjs`
- **Key Scripts**:
  - `npm run dev`: Development mode with hot reload
  - `npm run build`: Production build
  - `npm run db:push`: Push schema changes to database

## External Dependencies

### Discord Integration
- **Discord.js**: Bot client for posting messages and reacting to events
- **Channel ID**: Configured to post to specific Discord channel
- **Authentication**: Discord bot token via `DISCORD_TOKEN` environment variable

### RSS Feed Sources
- Political news feeds (NYT, BBC, Washington Times)
- Semiconductor industry feeds (EE Times, Semiconductor Digest, Techmeme)
- Market data feeds (MarketWatch, Investing.com, WSJ)

### Database
- **PostgreSQL**: Primary data store
- **Connection**: Via `DATABASE_URL` environment variable
- **Session Store**: connect-pg-simple for session management

### Required Environment Variables
- `DATABASE_URL`: PostgreSQL connection string
- `DISCORD_TOKEN`: Discord bot authentication token