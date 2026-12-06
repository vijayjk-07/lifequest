# LIFEQUEST Premium Public — deployment package

## Included in this build
- Preserves the existing quests, XP, streaks, skill paths, boss encounters, achievements, timeline, local save and adaptive quest picker.
- Removes the stale sample-journey welcome copy and home-page fake rank/leaderboard preview.
- Adds a floating AI Companion chat panel.
- Adds a Netlify serverless function that calls the OpenAI Responses API. The API key is read only from server environment variables and is never placed in browser code.
- Adds an installable PWA manifest and a basic offline shell cache.
- Adds request size limits, basic instance-local throttling, no-store API responses and baseline security headers.

## Deploy on Netlify
1. Upload this folder to a Git repository and import it at https://app.netlify.com/.
   The Netlify Drop static drag-and-drop flow is not sufficient for serverless function deployment; use a Git-connected Netlify site or Netlify CLI.
2. In Netlify: Site configuration → Environment variables, add:
   - `OPENAI_API_KEY` = your OpenAI API key
   - `SITE_ORIGIN` = your exact public site origin, e.g. `https://your-site.netlify.app`
   - Optional `OPENAI_MODEL` = `gpt-6.2-astra` (default)
3. Trigger a fresh deploy. The function is available at `/.netlify/functions/coach` and `/api/coach`.
4. Test the AI Companion in the lower-right corner.

## Critical public-launch notes
- Do not put an OpenAI API key in `index.html`, localStorage, Git, or any browser-visible file.
- This build uses the OpenAI Responses API from a serverless function. API usage is billed separately by OpenAI and requires an API account with billing/credits.
- The included in-memory rate limit is best-effort per serverless instance, not a complete abuse-prevention system. Before public promotion, add a durable rate limit/WAF or CAPTCHA and consider user authentication.
- Game progress is still stored in each visitor's browser. There are no user accounts, cloud saves, cross-device sync, or true multiplayer leaderboards.
- The app sends the player's current game summary and chat messages to the AI service when they use the assistant. Avoid entering sensitive personal information.
- PWA caching is a basic app-shell fallback, not full offline sync. AI chat requires internet access.
- No API key has been configured in this package, and no live deployment has been performed from this environment.
