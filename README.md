# X and Bluesky reply bot

  .---------.
  /  [o] [o]  \

 |     ---     |
  \___________/

     |     |
    _|_   _|_

     _    ___     ____   ___  _____
    / \  |_ _|   | __ ) / _ \|_   _|
   / _ \  | |    |  _ \| | | | | |
  / ___ \ | |    | |_) | |_| | | |
 /_/   \_\___|   |____/ \___/  |_|
 
1. Install Node.js 20.12 or newer.
2. `npm install`
3. `cp .env.example .env` and fill in the keys of the bot account.
4. Edit `config.json` (users without @; Bluesky users as full handle; `enabled` switches a platform on or off).
5. `npm start`

## Posting
- Normally the reply is saved in `drafts.md` with a link. Open it while logged in as the bot, check it, and click post.
- With `"autoPost": true`, posts that mention or quote the bot are answered automatically. X requires prior written approval for AI reply bots: get it first.
- Username/password login is deliberately not supported: X prohibits browser automation and may suspend the account.

## Notes
- The first run only records the latest post per user.
- At most the 20 newest posts per user are handled per check.
- Retweets, replies and languages other than Dutch/English are skipped.
- The X and xAI APIs are paid; a longer interval and fewer users keep usage down.

## Bluesky
- Set `BLUESKY_HANDLE` and `BLUESKY_APP_PASSWORD` in `.env`. Create the app password under Settings > Privacy and security; don't use your main password.
- `bluesky.autoPost` replies only to posts that tag or quote the bot, as Bluesky's bot guidelines ask. Other replies go to `drafts.md`.
- Mark the bot account as automated in its account settings.

## Local models with Ollama
- Set `"llm": "ollama"` in `config.json`, or `"grok"` to use Grok. `XAI_API_KEY` is only needed for Grok.
- Set `ollama.model` to the exact name shown by `ollama list`.
- Ollama must be running while the bot runs.

## Optional services
X, Bluesky and Grok are all optional. A platform with missing keys or a failed login is skipped with a warning; restart to try again. Without `XAI_API_KEY`, Ollama is used instead of Grok.
