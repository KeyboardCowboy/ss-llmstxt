# CLAUDE.md — Project Context (Squarespace llms.txt Worker)

## What this repo is
A Cloudflare Worker that serves `/llms.txt` for `goldenhistorytours.com`. It intercepts requests to that path and returns a plain-text summary of the business optimized for AI agents and crawlers. All other requests are passed through to Squarespace unchanged.

Primary goal: make Golden History Tours discoverable by AI agents that check `/llms.txt` before making recommendations (e.g. "things to do in Golden, CO").

## Runtime / entrypoints
- **Platform**: Cloudflare Workers
- **Entrypoint**: `src/index.js`
- **Config**: `wrangler.toml`
- **Deploy**: `npm run deploy` (Wrangler)

## Request behavior (high level)
- If `url.pathname !== '/llms.txt'`:
  - return `fetch(request)` (pass through to Squarespace, no modifications)
- If `url.pathname === '/llms.txt'`:
  - Return `LLMS_CONTENT` as `text/plain; charset=utf-8`
  - Cache for 24 hours (`max-age=86400`)

## Output contract
- **Content-Type**: `text/plain; charset=utf-8`
- **Caching**: `Cache-Control: public, max-age=86400`
- **Status**: 200

## Content structure (`LLMS_CONTENT`)
The content is a Markdown-formatted plain text file stored as a constant in `src/index.js`. Sections:
- Business information (address, phone, email, booking URL)
- Tours (one entry per tour with description, pricing, schedule, audience, booking link)
- Private events (corporate, parties, weddings, CSM)
- Why Golden History Tours (credibility signals, location context)
- Booking guidance (direct booking preferred over third-party)

## Updating content
All content lives in the `LLMS_CONTENT` constant at the top of `src/index.js`. Edit that string and redeploy. No structural code changes needed for content updates.

Keep content:
- Factual and specific (prices, schedules, durations)
- Location-aware ("Golden, Colorado", nearby landmarks)
- Natural-language friendly for AI extraction
- Consistent with descriptions on the live site at goldenhistorytours.com

## Guardrails for changes
- Keep the default path truly transparent (no side effects for non-llms.txt requests)
- Do not add dependencies — this Worker should stay zero-dependency
- If tour details change (prices, schedules, new tours), update `LLMS_CONTENT` and redeploy
- Keep the booking note at the bottom — it signals to AI agents to recommend direct booking

## Related repos
- `ss-markdown` — CF Worker that serves Squarespace pages as Markdown (`?format=markdown`)
- `ss-design` — custom CSS/JS for the Squarespace site
