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
| `package.json`, `package-lock.json` | The one dependency: `@beff/aula-cloud`. |
| `.env.example` | The name of each setting, with no value. Copy it to `.env` for a deploy from your machine. Never commit `.env`. |
| `.github/workflows/deploy.yml` | Deploys each push to `main`. |
| `.github/dependabot.yml` | A pull request for each release of `@beff/aula-cloud`. |

## Operate it

Read [OPERATING.md](https://github.com/lucasavila00/aula/blob/main/packages/aula-cloud/OPERATING.md) and [testing-cf.md](https://github.com/lucasavila00/aula/blob/main/packages/aula-cloud/docs/testing-cf.md) of aula-cloud. The deploy needs these repository secrets: `APP_URL`, `MEDIA_URL`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `AULA_LANGUAGE`, `UPLOAD_SECRET`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`.
