# Chatur AI Assistant

A lightweight browser-based AI chat interface with typed input, optional speech recognition, and text-to-speech responses.

## Features
- Chat-style conversation interface
- Text input and Enter-to-send
- Browser speech recognition where supported
- Spoken responses through the Web Speech API
- Server-side AI provider requests to keep credentials out of browser code

## Technology
HTML, CSS, JavaScript, Node.js, Express, OpenRouter API, Web Speech API.

## Local setup
Requires Node.js 18 or newer. Install dependencies with `npm install`, copy `.env.example` to `.env`, add your own private provider key and model, then run `npm start`. Open the local address printed by the server (normally `http://localhost:3000`).

## Security
Keep provider credentials only in the server-side `.env` file. Never commit API keys or place them in frontend JavaScript. Revoke any key that may have been exposed previously.

## Status
Speech recognition depends on browser support. Chat requires a valid provider key and network access.
