# Vercel deployment instructions

This branch prepares the repo for a Vercel static deployment.

Steps for you:
1. Push the branch `deploy/vercel` to GitHub: `git push -u origin deploy/vercel`
2. In Vercel, choose "Import Project" → select this GitHub repository → pick branch `deploy/vercel`.
3. For Framework Preset choose "Other" or "Static Site". Leave Build Command empty. Set Output Directory to `/`.
4. Deploy. Vercel will serve the static files from the repo root.

Notes:
- A `vercel.json` file is included to set static handling and route all requests to `index.html`.
- If routing for SPA is needed, Vercel will serve index.html for unmatched routes.

If you want the agent to push the branch automatically, provide GitHub push access or perform step (1) yourself.
