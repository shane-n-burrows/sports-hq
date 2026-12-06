# Sports HQ 2.0 - AI-powered TV guide

Mobile-first website plus a Netlify serverless function. Your OpenAI API key remains on the server and is never sent to the browser.

## Deploy with Netlify + GitHub
1. Unzip this package.
2. Create a **private** GitHub repository named `sports-hq`.
3. Upload the contents of this folder to the repository root.
4. In Netlify choose Add new project -> Import an existing project -> GitHub, then select the repository.
5. Deploy. Netlify reads `netlify.toml` (publish folder `.` and functions folder `netlify/functions`).
6. In Netlify open Site configuration -> Environment variables -> Add variable.
   - Name: `OPENAI_API_KEY`
   - Value: your API key from https://platform.openai.com/api-keys
7. Save and trigger a fresh deploy.
8. Open the Netlify HTTPS URL in Safari on your iPhone -> Share -> Add to Home Screen.

Optional: set `OPENAI_MODEL` to change the model. Default is `gpt-6.2-sol`.

## API costs
ChatGPT subscriptions do not include API credit. API usage is billed separately. Current published standard rates: GPT-6.2 Sol is $2 per million input tokens and $10 per million output tokens. OpenAI web search is $10 per 1,000 search calls (one cent each), plus search-content tokens billed at model rates. One guide run may trigger several searches, so budget a few US cents per run as a rough planning estimate; actual cost varies with research depth and sports calendar. See https://developers.openai.com/api/docs/pricing . Start small, monitor Usage, and configure billing alerts/budget controls in the OpenAI Platform.

## Security
Never put the API key in `index.html`, GitHub, or a chat message. Only add it as a Netlify environment variable. Keep the GitHub repository private. This starter does not implement user authentication; anyone who knows the deployed URL could potentially trigger API usage. For a private personal deployment, use a site access-control feature or add authentication before sharing the URL.

## Local development
Install Node.js, run `npm install`, create a local `.env` file with `OPENAI_API_KEY=your_key_here`, then run `npm run dev`. Never commit `.env`.

Official docs: https://developers.openai.com/api/docs/guides/tools-web-search and https://docs.netlify.com/environment-variables/overview/ .
