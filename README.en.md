# StarTV · 星空影城

[简体中文](readme.md)

<div align="center">
  <img src="static/image/mainLogo.png" alt="StarTV logo" width="120">
  <p><em>A Norns Interactive Project.</em></p>
</div>

A lightweight video discovery and playback interface with server-side proxy support for media sources the user is authorized to access. This repository is based on [LibreSpark/LibreTV](https://github.com/LibreSpark/LibreTV). The package is named starTV, version 1.1.0, with bestZwei retained as the original package author.

<details><summary>Original project screenshot</summary>
  <img src="https://github.com/user-attachments/assets/df485345-e83b-4564-adf7-0680be92d3c7" alt="StarTV project screenshot" width="600">
</details>

## First local preview

In an isolated development directory:

```bash
git clone https://github.com/ksda9001/Jihad.git
cd Jihad
npm ci
npm run dev
```

Use the included lockfile with `npm ci`. Open the local URL shown in the server log; expect the discovery homepage rather than a static-only proxy error. Inspect navigation, settings, and player controls before making any third-party media request. Test playback only after you have an explicitly authorized test media source. If a page fails, check whether the Node process is listening and the port, route prefix and local configuration agree. Do not disable safeguards or use an unauthorized source to work around proxy failures.

Keep local passwords, real media credentials and user information out of Git.

## Features and layout

- Multi-source discovery and playback interface, with support for compatible Apple CMS V10 API formats for legally accessible sources.
- HTML5, CSS, JavaScript, Tailwind CSS, DPlayer and HLS.js; browser settings are stored in localStorage.
- Node.js / Express and serverless function variants provide backend proxy entry points.

| Path | Purpose |
| --- | --- |
| [html/](html/) | Home page, player and related pages |
| [static/js/](static/js/) | Discovery UI, player and settings |
| [server.mjs](server.mjs) | Node.js server entry |
| [api/](api/), [functions/](functions/), [netlify/](netlify/) | Platform-specific functions |
| [docs/](docs/) | Historical deployment and structure guides |
| [package.json](package.json) | Current dependencies and start scripts |

## Local development

1. Use a Node.js environment compatible with the current dependencies. If configuration is needed, consult [.env.example](.env.example); keep actual passwords and credentials local.
2. Install dependencies and start the developer server:

```bash
npm install
npm run dev
```

The original documentation specifies `http://localhost:8899` with an optional `PORT` setting; confirm the actual listening address in the server log. The production entry is `npm start`. A simple static file server cannot provide the backend proxy functionality.

## Deployment

- **Cloudflare Pages:** The original guide uses Git import, no build command and the repository root as output. Function implementation is under [functions/](functions/).
- **Vercel / Netlify:** The repository includes [vercel.json](vercel.json) and [netlify.toml](netlify.toml); review settings and environment variables before deploying your own fork.
- **Docker:** See the [Dockerfile](Dockerfile) and the existing [Node](docs/部署到dockerNode启动.md) and [Bun](docs/部署到dockerBun启动.md) guides. Hosting compatibility, proxy behavior and builds have not been retested.
- Hosting links: [Cloudflare](https://dash.cloudflare.com/), [Vercel](https://vercel.com/), [Netlify](https://app.netlify.com/), [Render](https://render.com/). Password protection should be relied on only after configuring and verifying the specific implementation.

### Player shortcuts (original documentation)

| Key | Function |
| --- | --- |
| Space | Play/pause |
| ← / → | Seek backward/forward |
| ↑ / ↓ | Adjust volume |
| M | Toggle mute |
| F | Toggle fullscreen |
| Esc | Exit fullscreen |

## Upstream synchronization

Avoid Pull Bot automation that creates repeated ineffective pull requests. Review the built-in [.github/workflows/sync.yml](.github/workflows/sync.yml), or follow GitHub's [Sync fork documentation](https://docs.github.com/cn/github/collaborating-with-issues-and-pull-requests/syncing-a-fork). Preserve fork-specific changes. Existing workflows have upstream-specific conditions, so automatic builds and image publishing are not guaranteed for this repository.

## Status, rights and license

The project implements media discovery, playback and proxy functionality; it does not provide media licenses or guarantees of availability. Only use sources you operate or have explicit authorization to access, and do not bypass access controls, copyright restrictions or applicable law. The original project states that it does not store, upload or distribute films itself; third-party media rights remain with their owners. No real media request, playback or deployment was performed during this documentation review.

[Apache-2.0](LICENSE), retaining LibreTV and original contributor attribution.

