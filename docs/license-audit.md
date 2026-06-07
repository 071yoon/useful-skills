# License Audit

This is a practical redistribution audit for the local skill sources in `/Users/yeonggi/Desktop/programming/skills`.

It is not legal advice. Treat `include` as "reasonable for a personal/public curated repo if notices are preserved".

For a concise source-to-skill map, see [sources.md](sources.md).

## Included In This Pass

| Source | Local path | Remote | License signal | Status | Included skills |
| --- | --- | --- | --- | --- | --- |
| Vercel Labs agent skills | `../agent-skills` | `https://github.com/vercel-labs/agent-skills` | GitHub README says `License: MIT`; individual copied skills also use MIT metadata where present. | Include with notice | `vercel-react-best-practices`, `vercel-composition-patterns`, `web-design-guidelines`, `vercel-react-view-transitions`, `deploy-to-vercel`, `vercel-optimize` |
| Matt Pocock skills | `../skills-matt` | `https://github.com/mattpocock/skills` | Local `LICENSE` is MIT. | Include with notice | `tdd`, `diagnose`, `prototype`, `improve-codebase-architecture`, `zoom-out`, `to-prd` |
| im-not-ai | `../im-not-ai` | `https://github.com/epoko77-ai/im-not-ai` | Local `LICENSE` is MIT. | Include with notice | `humanize-korean` fast path with real `references/` copied in place |
| k-skill | `../k-skill` | `https://github.com/NomaDamas/k-skill` | Local `LICENSE` is MIT. Some sub-skills carry upstream notices and disclaimers. | Include selected low-friction skills with notices | `korean-character-count`, `korean-spell-check`, `korean-slang-writing`, `geeknews-search`, `naver-news-search`, `naver-blog-research`, `naver-shopping-search`, `danawa-price-search`, `korean-privacy-terms`, `korea-weather`, `fine-dust-location`, `seoul-subway-arrival`, `seoul-bike`, `delivery-tracking`, `lotto-results`, `hwp` |

## Available But Not Included Yet

| Source | Local path | Remote | License signal | Recommendation |
| --- | --- | --- | --- | --- |
| Vercel Labs next skills | `../next-skills` | `https://github.com/vercel-labs/next-skills` | No local `LICENSE` found; GitHub README page viewed during audit did not show a license section. | Do not redistribute yet. Install directly with `npx skills add vercel-labs/next-skills --skill next-best-practices` until license is confirmed. |
| Andrej Karpathy guidelines | `../andrej-karpathy-skills` | `https://github.com/multica-ai/andrej-karpathy-skills` | No local `LICENSE` found in first-pass search. | Hold. |
| Vercel skills CLI | `../skills-vercel` | `https://github.com/vercel-labs/skills` | Third-party dependency notice exists, but no local root `LICENSE` was found in first-pass search. | The CLI itself is not needed inside this plugin; do not copy. |
| k-skill remaining skills | `../k-skill` | `https://github.com/NomaDamas/k-skill` | Local `LICENSE` is MIT; some sub-skills include upstream notices. | Hold the rest. Many are reservation, login, finance, legal, medical, or high-friction automation flows. Add only when there is a concrete personal workflow. |

## Notice Files

Copied MIT license files are stored under:

```text
third-party-licenses/
```

For Vercel `agent-skills`, the local checkout did not contain a root `LICENSE` file during this audit. The repository README on GitHub showed `License: MIT`, and copied skill frontmatter includes MIT metadata for several Vercel skills.

## Next Frontend Candidates

These are useful for a frontend developer but should wait for license confirmation or a direct-install strategy:

- `next-best-practices`
- `next-upgrade`
- `next-cache-components`

Recommended temporary install:

```bash
npx skills add vercel-labs/next-skills --skill next-best-practices
```

## Agent Support Notes

- Codex plugin metadata lives in `.agents/plugins/marketplace.json` and `plugins/useful-skills/.codex-plugin/plugin.json`.
- Claude Code plugin marketplace metadata lives in `.claude-plugin/marketplace.json`.
- Gemini CLI support is through `npx skills add . --agent gemini-cli`; there is no separate Gemini plugin marketplace file in this repo.
- `im-not-ai` strict Claude Code subagent pipeline is not bundled here. This repo includes the portable fast-path skill. For strict mode, install the upstream `im-not-ai` Claude Code plugin directly.
