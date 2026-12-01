# Changelog

All notable changes to Pusula are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.0] - 2026-12-02

### ✨ New Features

- **feat(access):** visitors can ask for access from the landing page's new "Ask for access" form (name, email, optional reason). The operator reviews requests under API Manager → Access requests; approving one issues an API key with daily and weekly USD limits (default $1 / $5) and shows it once to pass on. The public endpoint is rate-limited per address, ignores honeypot submissions and stops accepting new requests past 200 pending ones.
- **feat:** Sync with upstream v3.8.52 (MIT): 17 more providers (375 in total), database migrations 190–212 and about 1,600 upstream fixes across routing, providers, auth, usage and resilience, ported with Pusula's design, brand, four locales and CI unchanged ([#39](https://github.com/Ferhat-Yasinoglu/pusula/pull/39)) — thanks to the upstream contributors

### 🐛 Bug Fixes

- **fix(cli):** the startup banner printed by `pusula` now spells Pusula ([#92](https://github.com/Ferhat-Yasinoglu/pusula/pull/92)).

### 📝 Maintenance

- **docs(readme):** rewritten around the landing page, with a new compass hero; the Turkish, German and Persian versions are rebuilt from the same text, and the broken images in the German and Persian versions are fixed ([#88](https://github.com/Ferhat-Yasinoglu/pusula/pull/88), [#91](https://github.com/Ferhat-Yasinoglu/pusula/pull/91)).
- **chore(dashboard):** the landing page footer carries the copyright line only ([#89](https://github.com/Ferhat-Yasinoglu/pusula/pull/89)).
- **chore(deps):** removed the unused `mermaid` dependency (nothing in the app, CLI, desktop app or scripts imported it; `docs:render-diagrams` uses a separately installed `@mermaid-js/mermaid-cli`). This drops 78 package entries from the lockfile and stops mermaid 12 from pulling in `elkjs` (EPL-2.0), which failed the `check:licenses` gate on the dependabot production-group update ([#38](https://github.com/Ferhat-Yasinoglu/pusula/pull/38))

### 🔧 CI / Build

- **ci(fly):** removed the `Deploy to Fly.io` workflow. It never deployed without a `FLY_API_TOKEN` and the public instance runs on our own server, so it was a no-op on every push to `main`.

## [1.0.0] - 2026-10-20

### ✨ New Features

- **feat(core):** first public release of Pusula — one OpenAI-compatible endpoint in front of hundreds of AI providers, with automatic fallback, quota-aware routing strategies and combos.
- **feat(compression):** RTK + Caveman stacked prompt compression with the adaptive context-budget dial.
- **feat(apps):** dashboard, CLI, MCP/A2A servers, desktop app (Electron) and PWA.
- **feat(i18n):** interface and documentation in English, Turkish, German and Persian.
