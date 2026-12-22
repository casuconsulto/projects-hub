# projects hub

the front door of casuconsulto.click — oz's personal site and the
index of everything he builds: cards for every project, plus a few
sections and small tools that live under the same roof. if you want
to see what exists, start here.

live: https://casuconsulto.click

history/design notes: [docs/history.md](docs/history.md).

## what's here

- `index.html` — the hub itself: project cards and navigation,
  brutalist bones with a glitch aesthetic, shared light/dark theme
  with oz's other sites.
- `hardchats/` — a web IRC client (chat over the IRC protocol in the
  browser, installable as a PWA with web-push notifications).
- `api/` — serverless API routes backing hardchats: the "bouncer"
  (the always-on relay that holds the IRC connection and queues
  messages — `ingest`, `outbox`, `messages`, `send`, `ack`, `auth`,
  `status`, and push-notification endpoints under `api/bouncer/`).
- `cad-pems/` — oz's personal daily check-in and lifelog viewer.
- `how-i-use-ai/` — a page about how oz works with AI tools.
- `infra/` — a page about the hosting/domain setup behind the site.
- `socials/` — links to oz's accounts elsewhere.
- `assets/` — shared styles, theme assets, icons, social-preview image.
- `vercel.json` — response headers: API responses are never cached
  (`no-store`), hardchats revalidates, and its service worker
  (`sw.js`, web-push) is never edge-cached.
- `deploy-hub.sh` — retired deploy script, kept as history (see
  docs/history.md); do not use it to deploy.

## run it

no build step and no dependencies — static HTML/CSS/JS plus the
serverless routes in `api/`. to look at the pages locally, serve the
directory with any static file server:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

note the `api/` routes are Vercel serverless functions; a plain
static server won't run them, so hardchats' live chat needs the
deployed site (or a Vercel-compatible local runtime).

## deploy

deploys go through oz's internal deployment driver, preview first
(hub.preview.casuconsulto.click), with production
(casuconsulto.click) a deliberate batched release. a deploy counts
as successful only when the driver-minted token is observed live at
`/.deploy-token` on the deployed surface. the deploy file set
(historically `index.html`, `assets/`, `how-i-use-ai/`, `infra/`,
`hardchats/`, `api/`, `cad-pems/`, `vercel.json`) lives in the
driver's manifest — every directory the hub serves must be in it, or
that section silently 404s after deploy. that failure mode is why
the copy list is no longer maintained by hand; see
[docs/history.md](docs/history.md).
