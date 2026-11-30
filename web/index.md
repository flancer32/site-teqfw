# TeqFW

Tequila Framework (TeqFW) is an open-source JavaScript platform for building and evolving modular web applications with AI coding agents under human direction.

**Human-governed. Agent-built. Agent-ready.** Alex Gusev is TeqFW's sole human creator and architectural governor. Codex agents write and maintain its code under his direction. Agents participate in development; deployed applications do not require an agent to run. [Alex's website](https://wiredgeese.com/).

TeqFW adapts mature architectural ideas to native JavaScript: dependency injection, late binding, modular composition, explicit contracts, lifecycle management, configuration, persistence, and web infrastructure. `@teqfw/di` is the required foundation for a TeqFW application; hosts select other packages as needed.

## Platform foundation

- [`@teqfw/di`](https://github.com/teqfw/di) — foundation: namespace resolution, dependency container, runtime composition, and late binding.
- [`@teqfw/log`](https://github.com/teqfw/log) — logging infrastructure.
- [`@teqfw/cfg`](https://github.com/teqfw/cfg) — application and plugin configuration.
- [`@teqfw/cli`](https://github.com/teqfw/cli) — Node.js application lifecycle and CLI composition.
- [`@teqfw/web`](https://github.com/teqfw/web) — web and server runtime infrastructure.
- [`@teqfw/dem`](https://github.com/teqfw/dem) — data entity management contracts.
- [`@teqfw/dem-rdb`](https://github.com/teqfw/dem-rdb) — relational database persistence for DEM.
- [`@teqfw/dem-idb`](https://github.com/teqfw/dem-idb) — IndexedDB persistence for DEM.
- [`@teqfw/email`](https://github.com/teqfw/email) — email infrastructure.

Package-owned Agent Skills provide version-matched development guidance. A host installs the relevant package and chooses how to mount the skill from that installed version; applications do not need agent skills at runtime. The [public TeqFW platform Agent Skill](https://www.npmjs.com/package/@flancer32/skill-teqfw-platform) is a public consumer entry point. Direct links to repository `main` skills elsewhere on this site are for discovery; use the skill bundled with the installed package for version-matched guidance.

## Composition model

`TeqFW platform → reusable plugins → host applications → working products`

The [Showcase](https://teqfw.com/showcase.md) provides factual evidence through `teq-tmpl`, `teq-cms`, `site_wg` / `wiredgeese.com`, and `mindstream`. ADSM is secondary related methodology, not the TeqFW product.

TeqFW and Showcase products are developed primarily by coding agents under Alex Gusev's direction, architectural control, and final responsibility. This supports the agent-readiness claim; it does not imply autonomous architecture or team replacement.
