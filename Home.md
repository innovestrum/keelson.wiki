# keelson — Distribution & Registry

Where **keelson** is published, with status, links, and how to install from each. _Last updated: 2026-06-05._

keelson ships in three forms, so it lives in two ecosystems:
- a Claude Code **plugin** (`.claude-plugin/plugin.json`)
- a self-hosting **marketplace** (`.claude-plugin/marketplace.json`)
- two **Agent Skills** — `adopt-keelson` and `tune-gates` — built on the open [SKILL.md standard](https://www.agensi.io/learn/agent-skills-open-standard)

## Install (self-hosted marketplace — always available)

```bash
/plugin marketplace add innovestrum/keelson
/plugin install keelson@keelson
```

## Where it's registered

| Channel | What | Status |
|---|---|---|
| [Anthropic community directory](https://github.com/anthropics/claude-plugins-community) | Claude Code plugin | Submitted — under review |
| [ClaudePluginHub](https://www.claudepluginhub.com) | Plugin + marketplace | Queued for indexing |
| [agentskill.sh](https://agentskill.sh) | Agent Skills (×2) | **Live** — both skills imported |
| [awesomeskills.dev](https://www.awesomeskills.dev) | Agent Skill | Listed (1 entry; per-repo dedupe) |
| [agensi.io](https://www.agensi.io) | Agent Skills (×2, free) | Submitted — pending review (24–48h) |
| [claudecodecommands.directory](https://claudecodecommands.directory) | Plugin-tagged listing | Submitted |
| [skillmatic-ai/awesome-agent-skills](https://github.com/skillmatic-ai/awesome-agent-skills/pull/101) | Awesome-list | PR #101 open — awaiting merge |
| [gmh5225/awesome-skills](https://github.com/gmh5225/awesome-skills/pull/22) | Awesome-list | PR #22 open — awaiting merge |

### Installing once approved
- **Anthropic community:** `/plugin marketplace add anthropics/claude-plugins-community` then `/plugin install keelson@claude-community`
- **ClaudePluginHub / agentskill.sh / agensi.io:** browse the listing and install per each site's instructions.

## Not applicable / no submission
- **[agentskills.io](https://agentskills.io)** — the SKILL.md spec/docs site plus a showcase of compatible *clients*, not a skill-submission directory.
- **[claudemarketplaces.com](https://claudemarketplaces.com)** — no submit flow; auto-curated by stars/installs/votes (may auto-index the public repo over time).
- **[anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** — Anthropic-curated at its discretion; there is no application process.

## Maintenance notes
- The two GitHub awesome-list PRs await a maintainer merge (out of our hands).
- agentskill.sh and ClaudePluginHub auto-discover public GitHub plugin/skill repos over time, even without a submission.
- agensi.io listings are **free**; Creator Mode is enabled on the InnoVestrum agensi account.