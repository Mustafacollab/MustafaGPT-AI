# MustafaGPT AI

A responsive AI chat website starter with a Node.js backend and OpenAI Responses API streaming.

## Requirements

- Node.js 20+
- An OpenAI API key with API billing/credits enabled

## Run locally

1. Extract this project.
2. Open a terminal in the project folder.
3. Install packages:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env`.
5. Add your API key to `.env`:

   ```env
   OPENAI_API_KEY=your_real_key
   OPENAI_MODEL=gpt-6.2-sol
   PORT=3000
   ```

   If that model is not enabled for your API account, set `OPENAI_MODEL` to a model available in your account.

6. Start the server:

   ```bash
   npm start
   ```

7. Open http://localhost:3000

## Included in this starter

- Premium responsive chat interface
- Streaming AI responses
- Conversation history saved in the current browser
- New chat, load chat, clear history
- Markdown rendering with HTML sanitization
- Server-side API key handling
- Basic request validation, security headers and rate limiting
- Health endpoint at `/api/health`

## Important limitations of this first build

This is a working MVP foundation, not yet a production multi-user SaaS. Chat history currently lives in browser localStorage. Authentication, PostgreSQL persistence, file uploads, image input, voice, web search tools, billing, admin controls, monitoring and backups are planned next. Do not expose the server or API key publicly until authentication, deployment secrets, usage limits and abuse protections have been configured.

## Deployment outline

Deploy the Node service to a Node-compatible host. Set `OPENAI_API_KEY`, `OPENAI_MODEL`, `NODE_ENV=production`, and `PORT` in the host's secret/environment settings. Use HTTPS and a domain. Do not commit `.env`. For a public launch, add authentication, persistent storage, per-user quotas, privacy disclosures, logging/monitoring and backups first.
