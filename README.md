# MarketSense AI

Indian stock market intelligence app for my personal use.
Stack: TypeScript, Netlify serverless functions, Kite Connect (Zerodha), Yahoo Finance fallback, ntfy for phone alerts, two-pass Claude analysis.

## About me
- I am new to coding and deployment. I only have an iPhone.
- Explain every step in plain English. Give one step at a time.
- Do the work yourself where you can. Ask me only for things I must do (logins, keys, approvals).

## Hard rules
- NEVER place, modify or cancel orders. Picks and alerts only.
- NEVER invent prices, signals or data. If data is missing or stale, send a "no picks today" alert instead.
- Never put API keys, tokens or the ntfy topic in code. Use environment variables.
- Every pick must include: instrument, entry, target, stop-loss, risk note, and the data timestamp.
- Picks are ideas, not advice. Include a short disclaimer in the dashboard.

## Schedule (IST, Mon-Fri, skip NSE holidays)
- 9:11 AM: top 2-3 F&O ideas
- 12:00 PM: status update on open ideas
- 3:00 PM: ideas for today or next day
- Netlify cron uses UTC, so convert times carefully.

## Working style
- Plan first, then build in small steps.
- Run tests after each change and tell me what passed or failed.
- Do not move to the next step if something is broken.
- Save every pick and its outcome so the dashboard shows a real track record.

## Known issues
- Kite access tokens expire daily and need a fresh login. Do not try to automate the login. Design a one-tap morning refresh instead.