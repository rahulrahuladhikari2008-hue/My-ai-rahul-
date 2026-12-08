# Rahul AI — complete starter website

This is a responsive AI chat website with a Node.js backend. It uses the Google Gemini API; the API key stays on the server and is never placed in browser JavaScript.

## What is included
- Responsive chat interface
- Real AI chat endpoint (`/api/chat`)
- Conversation context for the current chat
- Voice input where the browser supports Web Speech
- New chat and copy chat controls
- Server-side API key handling

## Run it on a computer
1. Install Node.js 20 or newer.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Add your own Gemini API key to `.env`.
6. Run `npm start`.
7. Open `http://localhost:3000`.

## API key
Create a Gemini API key from Google AI Studio: https://aistudio.google.com/app/apikey

Put it in `.env` like this:
```
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-2.5-flash
PORT=3000
```

Never share your API key, commit `.env`, or put the key in `public/index.html`. Usage may be subject to provider limits or charges.

## Deploy
Deploy this Node.js project to a host that supports Node.js server applications. Add `GEMINI_API_KEY` and (optionally) `GEMINI_MODEL` as environment variables in the host dashboard. Do not upload your `.env` file.

## Important
This is a starter app, not an official Google or OpenAI product. The app currently supports text chat and browser voice dictation; image uploads, user accounts, saved chat history, and billing are not implemented.
