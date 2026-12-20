# AI Loop

A ChatGPT-style experimental chat interface powered by Cloudflare Workers AI.

## Live site
https://ai-loop-gwz.pages.dev

## Stack
- Frontend: static HTML, CSS and JavaScript
- Hosting: Cloudflare Pages, connected to this GitHub repository
- Backend: Cloudflare Worker `recursion-lab-ai`
- Model: `@cf/zai-org/glm-4.7-flash`

## How it works
The browser sends the conversation to:
`POST https://recursion-lab-ai.pagey101212.workers.dev/chat`

Health check:
`GET https://recursion-lab-ai.pagey101212.workers.dev/health`

No sign-in or user account system is included. Conversation history is stored in the browser's local storage.

## Important
The AI endpoint is public and does not require a key or sign-in. Anyone who knows the endpoint can send requests, which use the Cloudflare Workers AI allowance on the connected account. Do not put account secrets in frontend code.
