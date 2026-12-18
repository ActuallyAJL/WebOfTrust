# Web of Trust

A [Leisure Labs](https://leisurelabs.org) app. For now it is only a "Coming soon" page
(TypeScript, React, Vite) holding the web address.

## Develop

```powershell
npm install
npm run dev
```

## Deploy

URL: https://weboftrust.leisurelabs.org

Hosted on an Azure Static Web App (Free plan), defined in [`infra/main.bicep`](infra/main.bicep).

```powershell
./scripts/deployAzure.ps1   # infrastructure + GitHub sign-in IDs, then starts a code deploy
```

The script runs on its own; the Leisure Labs root deployment (`leisureLabsDeployment` repo,
checked out next to this one) deploys the same Bicep along with every other app. It needs the
Azure CLI signed in to the `Leisure_Labs` subscription as an Owner, the GitHub CLI signed in, and
the shared `leisurelabs.org` DNS zone to exist.

Code deploys from GitHub Actions ([`deploy.yml`](.github/workflows/deploy.yml)) on every push to
`main`, once the script has been run the first time. It signs in to Azure with OIDC, so GitHub
holds no credentials.
