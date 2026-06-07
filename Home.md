# keelson — Distribution & Registry

Where **keelson** is published, with status, links, and how to install from each. _Last updated: 2026-06-07 (c)._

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
| [gmh5225/awesome-skills](https://github.com/gmh5225/awesome-skills/pull/22) | Awesome-list | **Merged** ✅ (PR #22) |
| [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills/pull/343) (9k★) | Awesome-list | PR #343 open — awaiting merge |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills/pull/270) (5k★) | Awesome-list | PR #270 open — awaiting merge |
| [jqueryscript/awesome-claude-code](https://github.com/jqueryscript/awesome-claude-code/pull/366) (409★) | Awesome-list | PR #366 open — awaiting merge |
| [GetBindu/awesome-claude-code-and-skills](https://github.com/GetBindu/awesome-claude-code-and-skills/pull/58) (123★) | Awesome-list | PR #58 open — awaiting merge |
| [Chat2AnyLLM/awesome-claude-plugins](https://github.com/Chat2AnyLLM/awesome-repo-configs/pull/49) (102★) | Auto-gen registry | **Merged** ✅ (PR #49 to source `awesome-repo-configs`; bot check passed) — indexes on next regen |
| [kodustech/awesome-agent-skills](https://github.com/kodustech/awesome-agent-skills/pull/29) (76★) | Awesome-list | PR #29 open — awaiting merge |
| [jmanhype/awesome-claude-code](https://github.com/jmanhype/awesome-claude-code/pull/52) (20★) | Awesome-list | PR #52 open — awaiting merge |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) (45k★) | Awesome-list | **Scheduled 2026-06-10** — issue-form only (no PR/CLI), human-submit; reminder set |

### Installing once approved
- **Anthropic community:** `/plugin marketplace add anthropics/claude-plugins-community` then `/plugin install keelson@claude-community`
- **ClaudePluginHub / agentskill.sh / agensi.io:** browse the listing and install per each site's instructions.

## Not applicable / no submission
- **[agentskills.io](https://agentskills.io)** — the SKILL.md spec/docs site plus a showcase of compatible *clients*, not a skill-submission directory.
- **[claudemarketplaces.com](https://claudemarketplaces.com)** — no submit flow; auto-curated by stars/installs/votes (may auto-index the public repo over time).
- **[anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** — Anthropic-curated at its discretion; there is no application process.

## Researched but not pursued (poor fit / no PR path)
- **kyrolabs/awesome-agents** (2.4k★) — frameworks to *build* agents (LangChain/AutoGen), not coding-agent skills. Poor fit.
- **VoltAgent/awesome-agent-skills** (24k★) & **travisvn/awesome-claude-skills** (13k★) — both require proven community adoption / social-proof and reject brand-new or self-promotional skills; revisit once keelson has external usage.
- **ComposioHQ/awesome-claude-skills** (63k★), **ComposioHQ/awesome-claude-plugins** (1.7k★), **sickn33/antigravity-awesome-skills** (39k★) — monorepos: require contributing a full skill/plugin *folder*, not a list line. Available if wanted.
- **GiladShoham/awesome-claude-plugins** (50★) — marketplace whose `validate-plugins.sh` requires a *local* `plugins/<name>/` copy with `hooks/agents/commands` subdirs; keelson is skills-only, so a local copy would be non-functional + a stale duplicate. Skipped.
- Stale/archived (skip): karanb192, ccplugins, sorrycc, Ischca, tairov (archived). Auto-curated (no PR): quemsah, claudemarketplaces.com.

## Maintenance notes
- The GitHub awesome-list PRs await a maintainer merge (out of our hands).
- **hesreallyhim/awesome-claude-code** submission is gated to **2026-06-10** (repo must be >1 week old) and **must be filed by a human via the github.com issue form** — programmatic/`gh` submissions are auto-closed with penalties. Pre-filled field values are staged for the maintainer.
- agentskill.sh and ClaudePluginHub auto-discover public GitHub plugin/skill repos over time, even without a submission.
- agensi.io listings are **free**; Creator Mode is enabled on the InnoVestrum agensi account.