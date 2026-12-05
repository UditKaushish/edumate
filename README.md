# EduMate

Frontend for an AI storytelling app for children. A child picks a story theme, reads a generated story, chats with its characters and answers questions along the way. A dashboard tracks reading progress.

This repository contains the user interface only. The dashboard, login and signup screens use placeholder data. The chat screen (`/chatapp`) sends each message to a separate story backend that is not part of this repository; without that backend the chat replies "Sorry, I couldn't fetch an answer. Please try again."

## Screens

| Route | Screen |
|---|---|
| `/` | Landing page |
| `/login`, `/signup` | Authentication forms |
| `/chatapp`, `/[chatId]` | Story chat with sidebar and voice input button |
| `/dashboard` | Stories read, correct answers, engagement score and reading progress charts |

## Stack

Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui components, Recharts

## Run locally

Requires Node.js 18.17 or newer.

```bash
npm install
npm run dev
```

The app runs at http://localhost:3000.

Production build:

```bash
npm run build
npm start
```

## Story backend (optional)

The chat screen calls `POST <NEXT_PUBLIC_API_URL>/get-answer` with a JSON body `{ "question": "..." }` and expects `{ "answer": "..." }` back. The backend must allow cross-origin requests from the site.

`NEXT_PUBLIC_API_URL` defaults to `http://127.0.0.1:5000`. To point the app at a different backend, copy `.env.example` to `.env.local` and change the value, then restart (the value is read at build time for production builds).

On macOS, port 5000 is used by the AirPlay Receiver by default, so run a local backend on another port (for example 5001) and set `NEXT_PUBLIC_API_URL` to match.
