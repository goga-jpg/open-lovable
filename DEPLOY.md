# Deploying Open Lovable to `ais.5dm.africa/ai1` (FastPanel)

Open Lovable is a Next.js app with API routes. It cannot run on GitHub Pages
(static hosting). These instructions deploy it as a Node.js app under FastPanel,
served behind nginx at the subpath `/ai1`.

## 1. Prerequisites on the server

- Node.js 20 LTS (`node -v` should print v20.x)
- `pnpm` or `npm` (examples use `npm`)
- `pm2` installed globally: `npm i -g pm2`
- API keys for E2B, Firecrawl, and at least one LLM provider

## 2. Create the site in FastPanel

1. FastPanel → **Websites** → **Add website**
2. Domain: `ais.5dm.africa` (if it does not already exist)
3. Website type: **Node.js** (or **Static** — we will only use nginx from it)
4. Generate a Let's Encrypt certificate for HTTPS.
5. Note the site's document root, e.g. `/var/www/fastuser/data/www/ais.5dm.africa`.

## 3. Clone the repository and install

```bash
cd /var/www/fastuser/data/www/ais.5dm.africa
git clone -b claude/explore-project-ideas-OnoZt \
  https://github.com/goga-jpg/open-lovable.git ai1
cd ai1
npm ci
```

## 4. Configure environment

```bash
cp .env.example .env.local
nano .env.local
```

Fill in:

```env
NEXT_PUBLIC_BASE_PATH=/ai1
PORT=3001
E2B_API_KEY=...
FIRECRAWL_API_KEY=...
ANTHROPIC_API_KEY=...   # and/or OPENAI_API_KEY, GEMINI_API_KEY, GROQ_API_KEY
```

`NEXT_PUBLIC_BASE_PATH` must be set **before the build** — it is inlined into
the client bundle.

## 5. Build

```bash
npm run build
```

## 6. Start with PM2

```bash
pm2 start ecosystem.config.cjs
pm2 save
pm2 startup systemd    # follow the printed command once to enable boot start
```

The app now listens on `127.0.0.1:3001`.

## 7. Nginx reverse proxy (FastPanel → Edit nginx config)

In FastPanel → Websites → `ais.5dm.africa` → **Nginx settings** →
**Additional directives** (inside the HTTPS `server { ... }` block), add:

```nginx
location /ai1/ {
    proxy_pass http://127.0.0.1:3001;
    proxy_http_version 1.1;
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade           $http_upgrade;
    proxy_set_header Connection        "upgrade";

    # Long-running AI streams
    proxy_read_timeout  600s;
    proxy_send_timeout  600s;
    proxy_buffering     off;
    chunked_transfer_encoding on;
}
```

Notes:

- Keep the trailing slash on `location /ai1/` and the lack of trailing slash on
  `proxy_pass` — this forwards the full `/ai1/...` path to Next.js, which is
  what `basePath` expects.
- `proxy_buffering off` is important for the streaming routes
  (`apply-ai-code-stream`, `generate-ai-code-stream`).

Save, then reload nginx (FastPanel does this automatically, or
`sudo systemctl reload nginx`).

## 8. Verify

- Visit <https://ais.5dm.africa/ai1> — the Open Lovable UI should load.
- Open DevTools → Network — API calls should hit `/ai1/api/...` and return 200.
- Try creating a sandbox; E2B should spin one up.

## 9. Updating

```bash
cd /var/www/fastuser/data/www/ais.5dm.africa/ai1
git pull
npm ci
npm run build
pm2 restart open-lovable
```

## Troubleshooting

- **404s on `/ai1/_next/...`** — the build ran without `NEXT_PUBLIC_BASE_PATH`.
  Re-export it and rebuild.
- **API returns 404** — nginx `location` block is missing or the trailing slash
  is wrong. Check `curl -I https://ais.5dm.africa/ai1/api/sandbox-status`.
- **Streaming responses buffer for minutes** — add `proxy_buffering off;` to
  the location block.
- **E2B / Firecrawl errors** — confirm keys in `.env.local` and restart PM2.
