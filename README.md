# Hugging Face Trending AI Spaces & Demos API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://huggingface.co/api/spaces?sort=likes&direction=-1&limit=30` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/huggingface-trending-spaces
- **Apify Actor ID:** `furkan_orbeyi/huggingface-trending-spaces`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-huggingface-trending-spaces": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/huggingface-trending-spaces"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "_id": "67e454cdd4f34388bcd19c38",
  "id": "enzostvs/deepsite",
  "likes": 16554,
  "private": false,
  "sdk": "docker",
  "tags": [
    "docker",
    "region:us"
  ],
  "createdAt": "2025-03-26T19:26:05.000Z",
  "_sourceUrl": "https://huggingface.co/api/spaces?sort=likes&direction=-1&limit=30",
  "_extractedAt": "2026-12-11T12:03:57.566Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~huggingface-trending-spaces/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
