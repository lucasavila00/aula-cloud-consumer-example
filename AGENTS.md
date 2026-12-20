# Agent notes

This repository is the aula-cloud install of videos.lucasavila.com. The `deploy` workflow deploys it on each push to `main`.

## Secrets

Ours are GitHub secrets of this repository. Never print or commit one.

| Secret | Used by |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | The deploy |
| `OIDC_CLIENT_SECRET` | The Worker; each deploy uploads it |
