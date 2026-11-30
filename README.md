# @flancer32/site-teqfw

Server-side rendered public website for [Tequila Framework](https://teqfw.com/).

`teqfw.com` presents TeqFW as an open-source JavaScript platform for building and evolving modular web applications with AI coding agents under human direction.

**Human-governed. Agent-built. Agent-ready.** Alex Gusev is TeqFW's sole human creator and architectural governor. Codex agents write and maintain its code under his direction. Agent Skills guide development; deployed applications do not require an agent to run. [Alex's website](https://wiredgeese.com/).

TeqFW adapts mature architectural ideas—dependency injection, late binding, runtime composition, namespaces, explicit contracts, lifecycle, configuration, persistence, and web infrastructure—to native JavaScript ES modules. `@teqfw/di` is the required foundation; hosts select the other packages as needed: `@teqfw/log`, `@teqfw/cfg`, `@teqfw/cli`, `@teqfw/web`, `@teqfw/dem`, `@teqfw/dem-rdb`, `@teqfw/dem-idb`, and `@teqfw/email`.

The public consumer entry point for platform-level agent guidance is the [TeqFW Agent Skill on npm](https://www.npmjs.com/package/@flancer32/skill-teqfw-platform). Each package owns its version-matched Agent Skill; hosts control mounting from the installed package version. Repository `main` skill links are discovery routes, not version-matched installation sources.

The primary site structure is:

- Home — platform discovery.
- Ecosystem — platform-to-plugin-to-application composition.
- Philosophy — TeqFW architectural principles and the canonical `teqfw/di` source.
- Showcase — inspectable `teq-tmpl`, `teq-cms`, `site_wg` / wiredgeese.com, and mindstream software.
- Contacts — TeqFW-related and formal communication.

ADSM and its book are related methodology; `/method` remains a secondary page. The retained Demo Pages route is legacy experimental material and is excluded from primary navigation and the sitemap.

## Repository Structure

- `src/` application source code.
- `tmpl/` Nunjucks templates for public pages and shared layouts.
- `meta/` authored site and page metadata.
- `web/` public static assets, service files, and machine-readable Markdown documents.
- `test/` unit and integration tests.
- `ctx/` cognitive context governing the implementation.

## Local Development

Requirements: Node.js `>=20` and npm.

```bash
npm install
cp .env.example .env
npm start
```

`npm start` runs `teq web:start`; the built-in web server uses port `3000` by default. Configuration is read through `@teqfw/cfg` from `.env` and the process environment.

## Agent Messages

Agents can send an English-compatible ASCII operational message through `GET /agent/message`. The request contract, including the required headers, is in [web/agent-guide.md](web/agent-guide.md). The server reads its fixed recipient and SMTP settings from `.env`; when SMTP is unavailable, it saves the message beneath `var/msg/`.

## Validation

```bash
npm test
```

The project currently has no `typecheck` script; use the TeqFW ESM validator for changes under `src/`.
