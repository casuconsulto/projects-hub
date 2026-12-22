# projects hub — history / design notes

material moved out of the README in the newcomer readme pass.

## deploy script (retired)

`deploy-hub.sh` was the deploy script, with strong opinions: it
aborted unless every required item existed in source, copied the
full deploy set (index.html + assets/ + how-i-use-ai/ + infra/ +
hardchats/ + api/ + cad-pems/ + vercel.json), deployed via the
vercel cli from a temp dir, and curl-checked /, /hardchats/,
/api/bouncer/outbox, /cad-pems/ after. it existed because hand-rolled
copy sets repeatedly dropped served directories — how-i-use-ai/ and
infra/ once, then hardchats/ + api/ several times, each silently
404ing live (the bouncer daemon included) until a full-set redeploy
restored them. that copy list now lives in the deployment driver's
manifest, where it cannot be forgotten at 1am. history, not
instructions.

## deploy mechanics

deploys go through the deployment driver, preview-first — no direct
vercel cli, no hand-staged copy sets:

    driver/deploy.py projects-hub --channel preview --what ... --verified ...
    driver/deploy.py projects-hub --what ... --why-prod ... --verified ...

(run from the deploy-budget checkout.) preview lands at
hub.preview.casuconsulto.click; prod is casuconsulto.click (vercel
project `projects-hub-ten-psi`). a deploy counts as successful only
when the driver-minted token is observed live at `/.deploy-token`
on the deployed surface.

source_dir wrinkle: the registry entry for slug `projects-hub`
points at the hub tree in oz's local workspace (the taskitus tree),
not this repo clone. the driver deploys that tree; this repo and the
deploy source are two copies of the hub that have to be kept honest
with each other.
