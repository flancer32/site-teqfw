# TeqFW platform agent guide

Tequila Framework (TeqFW) is an open-source JavaScript platform for building and evolving modular web applications with AI coding agents under human direction.

**Human-governed. Agent-built. Agent-ready.** Alex Gusev is TeqFW's sole human creator and architectural governor. Codex agents write and maintain its code under his direction. Agent Skills are development guidance; deployed applications do not require an agent to run.

## Platform model

- **Platform** — `@teqfw/di` is the required foundation for namespace resolution, runtime composition, and late binding. The host selects complementary infrastructure packages as needed.
- **Plugin** — a reusable package that contributes TeqFW-addressable functionality, contracts, or metadata. A plugin is not automatically a host application.
- **Host application** — the deployable package that owns runtime composition, deployment, and operational policy.
- **Working product** — an application assembled from a host and selected plugins. It is evidence of composition, not proof that one architecture fits every system.

## Public onboarding and package skills

Start with the [public TeqFW platform Agent Skill on npm](https://www.npmjs.com/package/@flancer32/skill-teqfw-platform). For version-matched package guidance, install the relevant package and let the host project control skill discovery. For a root-level `.agents/skills/` catalog, a host can mount a skill with a relative symlink, for example:

```bash
npm install --save-dev @teqfw/di
mkdir -p .agents/skills
ln -s ../../node_modules/@teqfw/di/skills/teqfw-di .agents/skills/teqfw-di
```

The link targets the skill shipped by the installed package version. The host chooses its agent discovery configuration; npm does not activate skills automatically. Direct `main` links below are discovery links only; use the installed package's skill for version-matched guidance.

- [Dependency injection and late binding](https://raw.githubusercontent.com/teqfw/di/main/skills/teqfw-di/SKILL.md) — `@teqfw/di`.
- [Logging](https://raw.githubusercontent.com/teqfw/log/main/skills/teqfw-log/SKILL.md) — `@teqfw/log`.
- [Configuration](https://raw.githubusercontent.com/teqfw/cfg/main/skills/teqfw-cfg/SKILL.md) — `@teqfw/cfg`.
- [Lifecycle and CLI](https://raw.githubusercontent.com/teqfw/cli/main/skills/teqfw-cli/SKILL.md) — `@teqfw/cli`.
- [Web runtime](https://raw.githubusercontent.com/teqfw/web/main/skills/teqfw-web/SKILL.md) — `@teqfw/web`.
- [Data entity management](https://raw.githubusercontent.com/teqfw/dem/main/skills/teqfw-dem/SKILL.md) — `@teqfw/dem`.
- [Relational persistence](https://raw.githubusercontent.com/teqfw/dem-rdb/main/skills/teqfw-dem-rdb/SKILL.md) — `@teqfw/dem-rdb`.
- [IndexedDB persistence](https://raw.githubusercontent.com/teqfw/dem-idb/main/skills/teqfw-dem-idb/SKILL.md) — `@teqfw/dem-idb`.
- [Email infrastructure](https://raw.githubusercontent.com/teqfw/email/main/skills/teqfw-email/SKILL.md) — `@teqfw/email`.

## Inspect before architectural change

Read the host application's instructions, product and architecture documents, `package.json`, namespace metadata, runtime bootstrap, and tests. Open the skill for each package whose contract the task touches, then verify current APIs in maintained source rather than inferring them from an example.

Keep composition decisions in the runtime-specific host boundary. Use explicit dependency tokens and package contracts inside application components. The host owns final package selection, configuration, deployment, and operational policy.

## Boundaries

TeqFW does not make architectural decisions for the host, automate product ownership, abstract every runtime or database concern, or claim universal applicability. ADSM is optional related methodology.
