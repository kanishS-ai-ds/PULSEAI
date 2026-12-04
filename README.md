# Pulse AI Chatbot

A responsive AI chat application built with React, Tailwind CSS, shadcn-style UI primitives, Express, and the Google Gemini API. The Gemini API key is read only by the backend.

## Requirements

- Node.js 22 or newer
- A MongoDB instance for the existing backend's account and user routes
- A Google Gemini API key for a project with Gemini API billing enabled

## Configure the backend

1. In `pulseworks/TASK`, copy `.env.example` to `.env`.
2. Set `GEMINI_API_KEY` from a Google AI Studio project with billing enabled, and configure `URL`, `MONGO_DB_NAME`, and `JWT_SECRET_KEY`.
3. Install and start the backend:

   ```powershell
   cd "pulseworks\TASK"
   npm install
   npm start
   ```

The API listens on port 5000 by default. Keep `.env` private; it is excluded from Git.

## Start the frontend

In another terminal:

```powershell
cd "pulseworks\FRONT END TASK"
npm install
npm run dev
```

Open the Vite URL printed in the terminal (normally `http://localhost:5173`). Vite proxies `/api` requests to the backend.

## Chat API

`POST /api/ai/chat` accepts `{ "message": "...", "history": [] }` and returns `{ "reply": "..." }`. Messages are limited to 4,000 characters, history to 20 messages, and the AI API is limited to five requests per IP per minute.
