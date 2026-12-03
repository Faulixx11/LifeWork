# LifeWork · Personal Operating System

Version 0.2.0 — development release, not complete 1.0.

A local-first personal dashboard with task and goal management, automatic day planning, habits, focus timer, manually logged screen time, progression, projects and statistics.

## Run locally

```sh
npm test
npm start
```

Open http://localhost:8080. No external API or login is required. User data is stored in IndexedDB and never committed to this repository. Export backups regularly.

## Website

GitHub Pages: configure Settings → Pages → Deploy from a branch → main / (root), or use a configured Actions workflow. Expected URL: https://faulixx11.github.io/LifeWork/ — availability must be verified.

See [feature status](docs/FEATURE_STATUS.md), [guard setup](docs/GUARD_SETUP.md), [privacy](docs/PRIVACY.md).