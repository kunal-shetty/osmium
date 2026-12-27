# Osmium

Describe an app and an AI agent builds it in a sandbox, with a live preview, file explorer and command logs.

> Based on Vercel's open-source [vibe coding platform](https://github.com/vercel/examples/tree/main/apps/vibe-coding-platform) template.

## Features

- Choose from several models through Vercel AI Gateway
- Generated code runs in an isolated Vercel Sandbox
- Live preview, file explorer and command logs
- Error monitoring that can feed problems back to the agent

## Built with

Next.js 16, React 19, TypeScript, AI SDK, Vercel AI Gateway, Vercel Sandbox, Tailwind CSS

## Getting started

```bash
git clone https://github.com/kunal-shetty/osmium.git
cd osmium
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project structure

| Path | Contents |
| --- | --- |
| `ai/tools` | Tools the agent can call |
| `app/api` | Chat, model, error and sandbox routes |
| `components` | Chat, preview, file explorer and logs |

## Credentials

The app needs access to Vercel AI Gateway and Vercel Sandbox. The simplest way is to link a Vercel project and pull its environment:

```bash
vercel link
vercel env pull
```
