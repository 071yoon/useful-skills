# Useful Skills

Personal skill collection for frontend development, Korean writing, Korean research, and practical Korean utilities.

This repository is organized so it can be cloned on a new machine, registered as a marketplace where supported, and installed as one bundle.

## Quick Install For AI Agents

If you are an AI agent helping install this repository, use this decision tree.

1. Confirm the current directory is the repository root. It must contain:
   - `.agents/plugins/marketplace.json`
   - `.claude-plugin/marketplace.json`
   - `plugins/useful-skills/.codex-plugin/plugin.json`
   - `plugins/useful-skills/skills/`
2. If the user is using Codex, register the Codex plugin marketplace:

   ```bash
   codex plugin marketplace add .
   ```

   Then install the plugin:

   ```bash
   codex plugin add useful-skills@personal
   ```

3. If the user is using Claude Code, run these commands inside Claude Code:

   ```text
   /plugin marketplace add .claude-plugin
   /plugin install useful-skills@useful-skills
   ```

4. If the user is using Gemini CLI, use the shared skills installer:

   ```bash
   npx --yes skills add . --agent gemini-cli --skill '*' -g
   ```

5. If the user wants the same skills installed into Codex, Claude Code, and Gemini CLI through the shared installer, run:

   ```bash
   npx --yes skills add . --agent codex --agent claude-code --agent gemini-cli --skill '*' -g
   ```

After installation, verify that `humanize-korean`, `vercel-react-best-practices`, and `korean-character-count` are visible in the target agent. These three cover different source groups and make a good smoke check.

## Repository Layout

```text
.
├── .agents/plugins/marketplace.json              # Codex marketplace entry
├── .claude-plugin/marketplace.json               # Claude Code marketplace entry
├── plugins/useful-skills/.codex-plugin/plugin.json
├── plugins/useful-skills/skills/                 # Installed skill bundle
├── skills.sh.json                                # skills CLI grouping metadata
├── docs/license-audit.md
└── third-party-licenses/
```

## Current Bundle

The current bundle includes:

- `vercel-react-best-practices` - React and Next.js performance patterns.
- `vercel-composition-patterns` - Scalable React component composition.
- `web-design-guidelines` - UI, accessibility, and UX review workflow.
- `vercel-react-view-transitions` - React View Transition API guidance.
- `deploy-to-vercel` - Preview deployment workflow.
- `vercel-optimize` - Vercel cost/performance audit workflow.
- `tdd` - Test-first development loop.
- `diagnose` - Debugging and performance diagnosis loop.
- `prototype` - Throwaway UI or logic prototyping workflow.
- `improve-codebase-architecture` - Architecture review and refactoring workflow.
- `zoom-out` - Higher-level codebase orientation.
- `to-prd` - Convert current context into a product requirements doc.
- `humanize-korean` - Korean AI-text humanizer fast path.
- `korean-spell-check` - Korean proofreading workflow.
- `korean-character-count` - Deterministic Korean character/byte counting.
- `korean-slang-writing` - Korean slang/style candidate lookup for casual writing.
- `geeknews-search` - GeekNews lookup and search.
- `naver-news-search` - Korean news search via k-skill proxy.
- `naver-blog-research` - Naver blog search/read/image workflow.
- `naver-shopping-search` - Naver Shopping product/price research.
- `danawa-price-search` - Danawa price comparison workflow.
- `korean-privacy-terms` - Korean privacy policy/terms/cookie UI wrapper for Next.js projects.
- `korea-weather` - Korean weather lookup.
- `fine-dust-location` - Korean air-quality lookup.
- `seoul-subway-arrival` - Seoul subway arrival lookup.
- `seoul-bike` - Seoul Bike station lookup.
- `delivery-tracking` - Korean parcel tracking.
- `lotto-results` - Korean Lotto draw/match lookup.
- `hwp` - HWP/HWPX read/convert workflow.

## Install After Clone

### Codex Plugin

From the repository root:

```bash
codex plugin marketplace add .
```

Then install `useful-skills`:

```bash
codex plugin add useful-skills@personal
```

The local marketplace file is:

```text
.agents/plugins/marketplace.json
```

The plugin is:

```text
plugins/useful-skills
```

### Claude Code Plugin

From a Claude Code session in the repository root:

```text
/plugin marketplace add .claude-plugin
/plugin install useful-skills@useful-skills
```

This uses:

```text
.claude-plugin/marketplace.json
```

### Skills CLI For Codex, Claude Code, And Gemini

For agents that use the shared `skills` installer, install from the repo path:

```bash
npx --yes skills add . --agent codex --agent claude-code --agent gemini-cli --skill '*' -g
```

Expected global targets:

- Codex: `~/.codex/skills/`
- Claude Code: `~/.claude/skills/`
- Gemini CLI: `~/.gemini/skills/`

Use this path for Gemini. Gemini CLI supports skills installation through the shared skills ecosystem; this repo does not define a separate Gemini plugin marketplace.

## Agent-Specific Notes

Codex:

- Preferred path is plugin marketplace registration from the repository root with `codex plugin marketplace add .`.
- The installed plugin is `plugins/useful-skills`.
- The Codex plugin manifest is `plugins/useful-skills/.codex-plugin/plugin.json`.

Claude Code:

- Preferred path is plugin marketplace registration through `.claude-plugin`.
- The marketplace plugin name is `useful-skills`.
- This repo bundles portable skills only. For `im-not-ai` strict multi-agent mode, install upstream `epoko77-ai/im-not-ai` directly.

Gemini CLI:

- Use `npx --yes skills add . --agent gemini-cli --skill '*' -g`.
- Gemini receives the same `SKILL.md` folders, but this repo does not define a separate Gemini plugin marketplace.

Shared skills installer:

- `skills.sh.json` groups skills for easier selection.
- Use `--skill '*'` when the goal is to install the whole curated bundle.

## Skill vs Plugin

A skill is one unit of agent behavior. It usually has a `SKILL.md` file and optional `references/`, `scripts/`, or assets. A skill tells the agent when to use it and what process to follow.

A plugin is a distributable Codex package. It can contain many skills, plus metadata in `.codex-plugin/plugin.json`. The plugin is what the marketplace installs; the skills inside it are what Codex uses during work.

In this repo, `useful-skills` is the plugin, and the folders under `plugins/useful-skills/skills/` are the individual skills. Claude Code also has a plugin marketplace manifest at `.claude-plugin/marketplace.json`; Gemini uses the same skills through the shared `skills` installer.

## License Notes

This repository contains third-party skills. Do not assume the whole repository has one uniform license.

See [docs/license-audit.md](docs/license-audit.md) for the current source-by-source audit.
