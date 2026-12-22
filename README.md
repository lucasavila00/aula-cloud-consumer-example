# aula-cloud-consumer-example

The example install of [aula-cloud](https://github.com/lucasavila00/aula/tree/main/packages/aula-cloud): the repository that a company keeps to deploy aula-cloud on its Cloudflare account. Each push to `main` deploys it. Each release of `@beff/aula-cloud` opens a pull request; its merge is the upgrade.

## Watch the videos

The videos of this install are public to watch: each person who has a link plays the video, with no account.

| What | Where |
| --- | --- |
| The published videos | `<APP_URL>/r/<repository>/<video>/` (not deployed yet) |

The pages of the app (the front page, the repositories, the branches) need sign-in.

## What is here

| File | Is |
| --- | --- |
| `package.json`, `package-lock.json` | The dependencies: `@beff/aula-cloud` and `wrangler`. |
| `aula-cloud.jsonc` | The settings of the install: its domains, its sign-in, its language, its visibility and traces. `npx aula-cloud wrangler` writes the Wrangler config of the installed release from it (into `.aula-cloud/`, which git ignores). |
| `.env.example` | The secret of the first deploy (`npx aula-cloud wrangler`, then `npx wrangler deploy --secrets-file .env`). Never commit `.env`. |
| `.github/workflows/deploy.yml` | Runs `npx aula-cloud wrangler`, the migrations of the database and `npx wrangler deploy` for each push to `main`. |
| `.github/dependabot.yml` | A pull request for each release of `@beff/aula-cloud`. |

## How this install is set up

[OPERATING.md](https://github.com/lucasavila00/aula/blob/main/packages/aula-cloud/OPERATING.md) of aula-cloud is the full guide. This install uses these values:

| Part | This install |
| --- | --- |
| The app and the media origin | `https://videos.lucasavila.com` and `https://videos-media.lucasavila.com`: `app` and `media` of `aula-cloud.jsonc`, custom domains of the zone `lucasavila.com`. |
| The sign-in | Cloudflare Access of the team `uvva`: one Access for SaaS application (OIDC), named `aula-cloud videos.lucasavila.com`. Its one redirect URI is `https://videos.lucasavila.com/callback`, refresh tokens are on (30 days; aula-cloud asks for the scope `offline_access`, without which Access gives none), and its policy lets the members of the Cloudflare account sign in. `issuer` and `clientId` in `aula-cloud.jsonc` are its issuer and its client ID. Refer to "Cloudflare Access" in OPERATING.md. |
| The secret of the Worker | `OIDC_CLIENT_SECRET`: the client secret of that Access application, which Access shows only when it makes the application. The Worker keeps it between deploys. To change one: `npx wrangler secret put <NAME>`. |
| The deploy | `.github/workflows/deploy.yml` runs the migrations of the database and `npx wrangler deploy` for each push to `main`. Its one repository secret, `CLOUDFLARE_API_TOKEN`, is an account token with the permissions in "The Cloudflare account" of OPERATING.md. |
| The data | The first deploy made the R2 bucket, the D1 database and the KV namespace (their bindings have no name). Until aula v1 they are disposable: a release can ask to delete the install and deploy it again. |

To connect Claude to this install, add the connector `https://videos.lucasavila.com/mcp`. Refer to "The MCP clients" in OPERATING.md.

## Operate it

Read [OPERATING.md](https://github.com/lucasavila00/aula/blob/main/packages/aula-cloud/OPERATING.md) and [testing-cf.md](https://github.com/lucasavila00/aula/blob/main/packages/aula-cloud/docs/testing-cf.md) of aula-cloud. The settings are in `aula-cloud.jsonc`. The deploy needs one repository secret, `CLOUDFLARE_API_TOKEN`; the Worker keeps its own secrets.
