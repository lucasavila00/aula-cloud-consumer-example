# Agent notes

This repository is the aula-cloud install of videos.lucasavila.com. The `deploy` workflow deploys it on each push to `main`.

## Where the secrets are

Ours are GitHub secrets of this repository. The `deploy` workflow passes them to Wrangler; no secret is in a file of the repository. Never print, copy or commit a secret value.

| Secret | What | How to change it |
| --- | --- | --- |
| `CLOUDFLARE_API_TOKEN` | The token that the deploy uses | Make a new token in Cloudflare, then `gh secret set CLOUDFLARE_API_TOKEN` |
| `OIDC_CLIENT_SECRET` | The secret of the Access client `clientId` of `aula-cloud.jsonc`. Each deploy uploads it to the Worker (`wrangler deploy --secrets-file`) | Access shows a client secret only when the app is made. Make a new Access for SaaS app (OIDC) like the current one, `gh secret set OIDC_CLIENT_SECRET` with its secret, change `issuer` and `clientId` in `aula-cloud.jsonc`, and push to `main` |
