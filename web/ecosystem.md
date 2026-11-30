# TeqFW ecosystem

Tequila Framework (TeqFW) is an open-source JavaScript platform for building and evolving modular web applications with AI coding agents under human direction.

**Human-governed. Agent-built. Agent-ready.** Alex Gusev is TeqFW's sole human creator and architectural governor. Codex agents write and maintain the code under his direction. Agent Skills guide development; deployed applications do not require agents to run. [Alex's website](https://wiredgeese.com/).

## Platform packages

`@teqfw/di` is the required foundation for TeqFW applications. The host selects complementary packages as needed:

- [`@teqfw/di`](https://github.com/teqfw/di) — namespace resolution, dependency container, runtime composition, and late binding.
- [`@teqfw/log`](https://github.com/teqfw/log) — logging infrastructure.
- [`@teqfw/cfg`](https://github.com/teqfw/cfg) — application and plugin configuration.
- [`@teqfw/cli`](https://github.com/teqfw/cli) — Node.js application lifecycle and CLI composition.
- [`@teqfw/web`](https://github.com/teqfw/web) — web and server runtime infrastructure.
- [`@teqfw/dem`](https://github.com/teqfw/dem) — data entity management contracts.
- [`@teqfw/dem-rdb`](https://github.com/teqfw/dem-rdb) — relational database persistence for DEM.
- [`@teqfw/dem-idb`](https://github.com/teqfw/dem-idb) — IndexedDB persistence for DEM.
- [`@teqfw/email`](https://github.com/teqfw/email) — email infrastructure.

## Agent onboarding

The [TeqFW platform Agent Skill on npm](https://www.npmjs.com/package/@flancer32/skill-teqfw-platform) is the public starting point for coding agents. Package-owned skills are distributed with their packages and match the installed package version. The host project chooses how to discover and mount them. Links to repository `main` skills below are for discovery only; use the installed package's copy for version-matched guidance.

- [`@teqfw/di` skill](https://raw.githubusercontent.com/teqfw/di/main/skills/teqfw-di/SKILL.md)
- [`@teqfw/log` skill](https://raw.githubusercontent.com/teqfw/log/main/skills/teqfw-log/SKILL.md)
- [`@teqfw/cfg` skill](https://raw.githubusercontent.com/teqfw/cfg/main/skills/teqfw-cfg/SKILL.md)
- [`@teqfw/cli` skill](https://raw.githubusercontent.com/teqfw/cli/main/skills/teqfw-cli/SKILL.md)
- [`@teqfw/web` skill](https://raw.githubusercontent.com/teqfw/web/main/skills/teqfw-web/SKILL.md)
- [`@teqfw/dem` skill](https://raw.githubusercontent.com/teqfw/dem/main/skills/teqfw-dem/SKILL.md)
- [`@teqfw/dem-rdb` skill](https://raw.githubusercontent.com/teqfw/dem-rdb/main/skills/teqfw-dem-rdb/SKILL.md)
- [`@teqfw/dem-idb` skill](https://raw.githubusercontent.com/teqfw/dem-idb/main/skills/teqfw-dem-idb/SKILL.md)
- [`@teqfw/email` skill](https://raw.githubusercontent.com/teqfw/email/main/skills/teqfw-email/SKILL.md)

## Reusable plugins and applications

- [`teq-tmpl`](https://github.com/flancer32/teq-tmpl) demonstrates reusable TeqFW functionality.
- [`teq-cms`](https://github.com/flancer32/teq-cms) is a larger reusable product/plugin composed from TeqFW infrastructure and `teq-tmpl`.
- [`site_wg`](https://github.com/flancer32/site_wg) is a host application using `teq-cms` and powering [`wiredgeese.com`](https://wiredgeese.com/).
- [`mindstream`](https://github.com/flancer32/mindstream) demonstrates a structurally different database-backed TeqFW application, with a public route at [`mindstream.app.wiredgeese.com`](https://mindstream.app.wiredgeese.com/).

The composition path is `TeqFW platform → reusable plugins → host applications → working products`. ADSM is related methodology, not a required TeqFW layer.
