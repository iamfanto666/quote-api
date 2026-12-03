# Quote API

A pay-per-call price quote API that runs on Cloudflare Workers and is listed
on vAPI, so autonomous agents can buy quotes with USDC micropayments on Base.

- **Endpoint:** https://iamfanto.pages.dev/quote
- **Price:** $0.001 per call, settled in USDC on Base via vAPI
- **What it returns:** a quote payload for the requested pair

No subscriptions and no API-key dashboard: an agent calls, pays a tenth of a
cent, and gets a quote. Machine-to-machine commerce, one call at a time.

## Code

`_worker.js` is the Cloudflare Worker (single file, no build step). Deploy it
with Wrangler or paste it into a Workers project, then point your vAPI listing
at the deployed URL.
