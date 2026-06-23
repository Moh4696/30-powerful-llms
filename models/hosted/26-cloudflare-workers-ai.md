# 26. Cloudflare Workers AI

**Type:** Free hosted API (edge) · **Hardware needed:** None

## Description
**Edge inference** running on Cloudflare's global network — low latency from anywhere. Free tier is **10,000 "neurons"/day** (Cloudflare's usage unit). Ideal for serverless apps and Workers; overages are cheap but not unlimited.

## PC requirements
None.

## How to set up
1. Sign up at **[dash.cloudflare.com](https://dash.cloudflare.com)** and note your **Account ID**.
2. Create an API token with **Workers AI** permission.
3. Call the REST endpoint (or bind it inside a Worker):

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/run/@cf/meta/llama-3.1-8b-instruct \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -d '{"messages":[{"role":"user","content":"Hello from the edge"}]}'
```

**Free tier:** 10,000 neurons/day across the model catalog. Best paired with Cloudflare Workers for serverless AI apps.
