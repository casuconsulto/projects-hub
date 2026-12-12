# projects hub

the hub at casuconsulto.click — the index of everything oz builds: cards
for every project, hardchats, cad-pems, and a small api. brutalist bones +
personal-os structure, glitch as the primary language. the front door,
the lobby, and most of the furniture.

live: https://casuconsulto.click (vercel project `projects-hub-ten-psi`)

## files
- `index.html` — the hub
- `api/` — serverless api routes (incl. the bouncer outbox)
- `hardchats/` — the hardchats web ui
- `cad-pems/` — cad/pems viewer
- `how-i-use-ai/`, `infra/` — hub sections
- `deploy-hub.sh` — retired. it was the deploy script, with strong
  opinions: it aborted unless every required item existed in source,
  copied the full deploy set (index.html + assets/ + how-i-use-ai/ +
  infra/ + hardchats/ + api/ + cad-pems/ + vercel.json), deployed, and
  curl-checked /, /hardchats/, /api/bouncer/outbox, /cad-pems/ after.
  that copy list now lives in the deployment driver's manifest, where
  it cannot be forgotten at 1am. history, not instructions.
- `vercel.json` — hub root headers (api no-store, hardchats
  must-revalidate, sw.js no-store — the web-push service worker must
  never be edge-cached)

## deploy

deploys go through the deployment driver, preview-first — no direct
vercel cli, no hand-staged copy sets:

    ~/workspace/deploy-budget/driver/deploy.py projects-hub --channel preview --what ... --verified ...
    ~/workspace/deploy-budget/driver/deploy.py projects-hub --what ... --why-prod ... --verified ...

preview lands at hub.preview.casuconsulto.click; prod is
casuconsulto.click. a deploy counts as successful only when the
driver-minted token is observed live at `/.deploy-token` on the
deployed surface — a green command with no token is a rumor.

note the source_dir wrinkle: the registry entry for slug
`projects-hub` points at `~/workspace/vercel-apps/projects-hub` (the
taskitus tree), not this repo clone. the driver deploys that tree;
this repo and the deploy source are two copies of the hub that have
to be kept honest with each other.
