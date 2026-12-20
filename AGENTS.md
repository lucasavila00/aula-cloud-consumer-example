# Agent notes

This repository is the aula-cloud install of videos.lucasavila.com, on Cloudflare account `4a0e52c12656d1f05813cd6e272d791b`. The `deploy` workflow deploys it on each push to `main`.

## Where the secrets are

Never print, copy or commit a secret value.

| Secret | Where | How to change it |
| --- | --- | --- |
| `CLOUDFLARE_API_TOKEN` | GitHub secret of this repository (the deploy uses it) | Make a new token in Cloudflare, then `gh secret set CLOUDFLARE_API_TOKEN` |
| `OIDC_CLIENT_SECRET` | Worker secret of the Worker `aula-cloud` only. It is not in GitHub, and Cloudflare Access shows it only when the Access app is made | Make a new Access for SaaS app (OIDC) that copies the app "aula-cloud videos.lucasavila.com", put its `client_secret` straight into the Worker secret (Cloudflare API or `npx wrangler secret put OIDC_CLIENT_SECRET`), and change `issuer` and `clientId` in `aula-cloud.jsonc` |
| `UPLOAD_SECRET` | GitHub secret of this repository; aula-cloud 0.43 does not use it | — |

A Worker secret stays when the Worker is deployed again. It is lost when the Worker is deleted: then do the `OIDC_CLIENT_SECRET` step again before the deploy.
