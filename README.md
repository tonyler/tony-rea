# Tony & Rea

Multi-model LLM workspace for community teams: moderator replies, project knowledge bases, X threads and long-form articles.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![discord.js](https://img.shields.io/badge/discord.js-5865F2?logo=discord&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white)
![MCP](https://img.shields.io/badge/MCP_SDK-000000)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)

## Features

- **Assistant:** moderator replies and education answers grounded in each project's knowledge base, plus grammar fixes.
- **Feed:** ingest project updates, curate them and compile a per-project knowledge base (`kb.md`).
- **Threads:** generate X threads with 280-character posts.
- **Articles:** long-form drafts with a per-article budget cap.
- **Voices:** analyze a writing voice and reuse it as a profile.
- **Multi-model council:** routes work across OpenAI, Anthropic, Google, xAI and Perplexity models.
- **Discord bot:** a queue-based companion bot that shares the same project data.
- **Guardrails:** per-IP rate limiting, request size limits, same-origin CORS, API keys kept on the server.

## Tech stack

| Part | Tech |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, DOMPurify |
| Backend | Express, TypeScript, Zod, express-rate-limit, Playwright |
| LLM SDKs | `openai`, `@anthropic-ai/sdk`, `@google/generative-ai`, `@modelcontextprotocol/sdk` |
| Discord bot | discord.js, OpenAI, Zod |
| Storage | Filesystem under `data/projects/`, append-only entries |

## Installation

Requirements: Node.js 20+.

```bash
git clone https://github.com/tonyler/tony-rea.git
cd tony-rea
cp .env.example .env
chmod +x scripts/*.sh
./scripts/install.sh
./scripts/start.sh      # http://your-server:3000
```

## Configuration

Root `.env`:

| Variable | Purpose |
|---|---|
| `PORT`, `NODE_ENV`, `DATA_DIR` | Server and storage |
| `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `DISCORD_REDIRECT_URI` | Discord sign-in |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `XAI_API_KEY`, `PERPLEXITY_API_KEY` | Model providers |
| `MAX_ARTICLE_BUDGET` | Spend cap per article |

`discord-bot/.env`: `DISCORD_BOT_TOKEN`, `OPENAI_API_KEY`, `OPENAI_MODEL`, `DATA_DIR`, `LOG_LEVEL`, `QUEUE_PROCESS_INTERVAL_MS`, `QUEUE_MAX_SIZE`.

## Usage

```bash
./scripts/start.sh     # start in the background
./scripts/stop.sh
./scripts/restart.sh
./scripts/health.sh    # health check
./scripts/logs.sh      # follow logs
```

Update:

```bash
git pull && ./scripts/stop.sh && ./scripts/install.sh && ./scripts/start.sh
```

Back up the data folder:

```bash
tar -czf backup-$(date +%Y%m%d).tar.gz data/
```

## Project structure

```
backend/       Express API: routes, prompts, services, schemas
frontend/      React UI
discord-bot/   Discord companion bot
shared/        shared types and OpenAI helpers
scripts/       install, start, stop, health, logs
docs/          architecture and design notes
data/          runtime data (gitignored)
```

## License

Private internal tool. Not licensed for redistribution.
