# methodology-pack

Clean, de-businessed, versioned engineering methodology pack (`v1.0.0`) for coding agents, compatible with `AGENTS.md` and `SKILL.md` (`skills.sh`) open standards.

## Structure

- [`CORE.md`](./CORE.md) — Always-on cognitive and engineering charter (strictly bounded under 2,200 Chinese characters / 15 principles) synced into each agent's global always-on rules.
- [`skills/`](./skills/) — Progressive-disclosure deep playbooks (`methodology-diagnosis`, `methodology-architecture`, `methodology-verification`, `methodology-collaboration`, `methodology-design-review`), compatible with `npx skills` and standard `SKILL.md` discovery.
- [`manifest.json`](./manifest.json) — Machine-readable version metadata, core budget limits, principle registry, and skill catalog.
- [`COLLABORATION.md`](./COLLABORATION.md) — Shared cross-host long-term collaboration principles (canonical source synced into each host's shared always-on prompt configuration).
- [`CHANGELOG.md`](./CHANGELOG.md) — Semantic versioning release history.

## Privacy & Standard Compatibility

- **Zero private or project-specific content**: Personal transcripts, credentials, incidents, daily retros, and host/project identifiers never enter this repository.
- **Open standards**: Every `SKILL.md` contains strictly standard `name` + `description` YAML frontmatter; extended lifecycle metadata lives in `manifest.json`.
- **Architecture & Sync Specification**: See [`../../docs/ARCHITECTURE.md`](../../docs/ARCHITECTURE.md).
