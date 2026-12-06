# Referradar skills

Agent Skill for link-building work with the [Referradar](https://referradar.app) MCP server.

> This repository is generated from the Referradar monorepo. Do not edit it here;
> changes are overwritten on the next sync. Source of truth for the version and
> digest below: [https://referradar.app/skills.json](https://referradar.app/skills.json).

## Skill

| Skill | Version | Digest | License |
| --- | --- | --- | --- |
| `referradar` | 1.2.0 | `sha256:25794d04d5e90dc562cb6cc9889ce12093b1a7da13e05afc787213e9de69bf0d` | CC-BY-4.0 |

Routes link-building requests to the right Referradar MCP tool and workflow. Use when the user asks which backlink opportunities to pursue, whether a directory or paid listing is worth its price, how to plan links for a site they own, or wants to review a tracker, mark a link acquired, or report a stale price or URL. Referradar is a free backlink opportunity library with a paid analysis and tracking layer for SaaS and developer products. Not for buying links, PBNs, link exchanges, ranking guarantees, generic SEO audits, keyword research, content writing, or scraping.

Read it: [`skills/referradar/SKILL.md`](skills/referradar/SKILL.md)

## Install

The MCP server is a Streamable HTTP endpoint:

```bash
claude mcp add --transport http referradar https://referradar.app/mcp \
  --header "Authorization: Bearer $REFERRADAR_API_KEY"
```

The API key is created in Referradar settings. Then copy `skills/referradar/`
into your agent's skills directory, or download the packaged directory from
[https://referradar.app/skills/referradar-skill.zip](https://referradar.app/skills/referradar-skill.zip).
The setup guide lives at [https://referradar.app/mcp](https://referradar.app/mcp).

No executable code ships in this repository. The skill text is licensed under
CC BY 4.0; the Referradar service, API and data remain proprietary.

## What is not here

- No API keys, customer data or private monorepo paths.
- No separate package for each reference: references load from the main file only.
