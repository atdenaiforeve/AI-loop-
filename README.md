# AI Loop

A ChatGPT-style experimental chat interface powered by a Cloudflare Workers AI backend.

## Stack
- Frontend: static HTML, CSS and JavaScript
- Backend: Cloudflare Worker `recursion-lab-ai`
- Model: `@cf/zai-org/glm-4.7-flash`

## Run locally
Open `index.html` in a browser. The interface is ready, but live AI responses are not available until the Worker is made public and its CORS policy is configured.

## Connect the Worker
The frontend sends a JSON `messages` array to:
`POST https://recursion-lab-ai.pagey101212.workers.dev/chat`

The Worker currently has its workers.dev route disabled. Keep it disabled until you're ready to configure public access and suitable usage controls. Then configure CORS for the deployed site origin and test `/health` and `/chat`.

## Deploy with GitHub Pages
In repository Settings → Pages, choose Deploy from a branch, select `main`, and use the `/(root)` folder.

## Notes
- Chat history is stored in this browser's local storage.
- No sign-in or account system is included.
- Do not put Cloudflare secrets or API keys in frontend code.


Live site: https://ai-loop-gwz.pages.dev

Cloudflare Pages deploy trigger updated.
