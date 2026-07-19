# SEO skills — merge-ready export

The useful, portable part of this repository: seven self-contained SEO agent
skills, rebranded to plain "SEO" and ready to drop into another project's
skills directory (e.g. bot-os).

## Contents

| Skill | What it does |
| --- | --- |
| `keyword-research` | Discover keyword opportunities, evaluate metrics and SERPs, save/tag promising terms |
| `keyword-clustering` | Cluster keywords by intent and map them to existing or proposed pages |
| `competitor-analysis` | Analyze one competitor's organic footprint, rankings, content themes, backlinks, and gaps |
| `competitive-landscape` | Map market leaders, winning content themes, keyword coverage, and strategic gaps |
| `link-prospecting` | Find link prospects, discover contact paths, draft outreach from SERP and backlink signals |
| `seo-coach` | Friendly SEO coach mode: explains workflows, recommends next steps |
| `seo-project-setup` | Set up a durable local SEO workspace with project context, notes, and goals |

## How to merge

Copy the skill directories (not this README) into the target repo's skills
directory — `.claude/skills/`, `.agents/skills/`, or wherever the host
project loads skills from:

```sh
cp -r bot-os-skills/*/ <target-repo>/.claude/skills/
```

Each skill is a single `SKILL.md` with standard `name`/`description`
frontmatter and no dependencies on this repository — no file paths, URLs, or
product-specific references.

## Requirement

The skills drive the **SEO MCP server** (tools like `research_keywords`,
`get_keyword_metrics`, `get_serp_results`, `list_projects`,
`save_keywords`, `get_search_console_performance`). The host agent needs a
connection to that MCP server for the workflows to run; without it the
skills still describe the workflow but can't fetch data.

## Not included (on purpose)

`merge-ready`, `papercuts`, `webapp-testing`, `maintain-greptile-rules`, and
`openseo-release-notes` are this repository's internal dev-workflow skills,
not SEO workflows, so they stay behind.
