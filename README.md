# LND AI

LND AI is an independent AI assistant project currently in development.

## Project goals
- Build a simple, dark-themed AI assistant interface.
- Explore integration with different AI model providers.
- Add coding assistance, file support, web access, and conversation memory over time.

## Current status
Early development / prototype. Features listed above are goals and may not all be implemented yet.

## Getting started
1. Install Python 3.10 or newer.
2. Open a terminal in this project folder.
3. Create and activate a virtual environment (recommended).
4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Start the starter web app:

   ```bash
   python app.py
   ```

6. Open the local address shown in the terminal (usually http://127.0.0.1:5000).

## Configuration and API keys
Copy `.env.example` to `.env` and add your own API key only if you integrate an AI provider.

**Never upload `.env`, passwords, or API keys to GitHub.**

## Roadmap
- [ ] Build the chat interface
- [ ] Connect an AI model provider
- [ ] Add safe API-key configuration
- [ ] Add conversation history
- [ ] Explore file and web tools

## Note
This repository is a starter structure. Replace or extend `app.py` with the actual LND AI code as development progresses.
