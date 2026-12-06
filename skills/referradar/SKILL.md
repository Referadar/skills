---
name: referradar
description: Routes link-building requests to the right Referradar MCP tool and workflow. Use when the user asks which backlink opportunities to pursue, whether a directory or paid listing is worth its price, how to plan links for a site they own, or wants to review a tracker, mark a link acquired, or report a stale price or URL. Referradar is a free backlink opportunity library with a paid analysis and tracking layer for SaaS and developer products. Not for buying links, PBNs, link exchanges, ranking guarantees, generic SEO audits, keyword research, content writing, or scraping.
license: CC-BY-4.0
compatibility: Requires an MCP client with Streamable HTTP and a Bearer API key.
metadata:
  version: 1.2.0
---

# Referradar

Referradar turns a link-building request into a short, evidence-backed plan. It is
a free opportunity library plus a paid analysis and tracking layer for SaaS and
developer products. Route from the user's intent first; open the tool reference
only when you need inputs or failure branches.

## Setup

The MCP server is a Streamable HTTP endpoint at `https://referradar.app/mcp`.
Authenticate with a Referradar API key created in Settings:

```bash
claude mcp add --transport http referradar https://referradar.app/mcp \
  --header "Authorization: Bearer $REFERRADAR_API_KEY"
```

Every call, including library reads, needs a valid key. Quotas count
`tools/call` only: Free 100/month, Pro 1,000, Studio 5,000. Check
`get_account_usage` before a batch. A `Missing scope` result means the key lacks
a scope; ask the user to create a new key, do not work around it.

## Route by intent

Pick the first tool from the request. Do not run the whole chain when the stop
condition is already met.

| User request                              | First tool                                                                                               | Follow-up                                                                                                | Stop condition                                                                              |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Find or compare link opportunities        | `search_resources` with niche, product type and cost ceiling                                             | `get_resource` for shortlisted slugs to confirm price, requirements and submission path                  | A shortlist is delivered; every item shows `priceCheckedAt` or says the price is unverified |
| Assess a domain before creating a project | `preview_gap_check` with the domain and product profile                                                  | None; call `create_project` only if the user explicitly asks to proceed                                  | Score and the top 3 gaps are reported                                                       |
| Build a full plan for an owned site       | `list_projects`; if empty, `create_project` after explicit confirmation                                  | `analyze_website`, then `get_checklist`                                                                  | A prioritized action list is delivered and already-owned resources are excluded             |
| Review the current tracker                | `list_opportunities`, optionally filtered by project or status                                           | `update_opportunity` only after the user confirms each change                                            | Tracker state is summarized; confirmed changes are applied                                  |
| Mark a link acquired                      | `update_opportunity` with `status: "link_acquired"` and `acquired_url`, only after explicit confirmation | If the opportunity ID is unknown, resolve it with `list_opportunities` and confirm again before updating | The row shows `link_acquired`, or the user declines                                         |
| Report an outdated price or URL           | `report_resource_issue` with the resource ID and what changed                                            | `search_resources` or `get_resource` first if the resource ID is unknown                                 | The report is queued; do not claim it is fixed                                              |

For any tool that takes `project_id` or `opportunity_id`, resolve the ID with
`list_projects` or `list_opportunities` first. Never invent an ID.

## Do not use

Referradar is for finding, assessing and tracking legitimate link opportunities.
Refuse or redirect requests for:

- buying links, paid link networks, or sponsored placements sold as editorial
- PBNs, link farms, or hidden links
- link exchanges or triangular exchanges
- ranking, traffic, or acceptance guarantees
- generic SEO audits unrelated to link opportunities
- keyword research
- content writing or guest-post ghostwriting
- scraping third-party sites or bypassing submission processes

## Ask before write

- `create_project`, `save_opportunity` and `update_opportunity` require explicit
  user agreement before you call them with `confirm: true`. State the domain,
  resource or opportunity ID, and the intended status, then wait.
- `analyze_website` writes an analysis snapshot and consumes quota. Run it when
  the user wants a plan or a refresh, not on every turn.
- `get_portfolio_score` is read-only. When no analysis exists it returns
  `score: null` and `nextAction: "analyze_website"`; it never starts a run.
- `report_resource_issue` only queues a candidate for review. It does not edit
  the resource; say "queued", not "fixed".
- Tracker writes fail on Free. Explain the Pro/Studio requirement instead of
  retrying.

## Profiles

The endpoint accepts `/mcp?profile=library|analysis|tracker|full`. Profiles are
cumulative, so discovery stays small for read-only agents.

| Profile    | Tools                                                                                                                              | Use when                                                |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `library`  | 4: `search_resources`, `get_resource`, `preview_gap_check`, `report_resource_issue`                                                | Research and issue reporting, or a tight context budget |
| `analysis` | 10: library plus `list_projects`, `create_project`, `analyze_website`, `get_portfolio_score`, `get_checklist`, `get_account_usage` | The user wants a plan, or needs to add a website first  |
| `tracker`  | 13: analysis plus `list_opportunities`, `save_opportunity`, `update_opportunity`                                                   | The user maintains submissions and acquired links       |
| `full`     | 13: every tool allowed by the API key's scopes (default)                                                                           | One client for every workflow                           |

Recommend `library` for read-only agents and when context budget matters.
`create_project` enters at `analysis`, so a plan can start from an empty account.

## Answer shape

Keep the answer short: what fits, why, effort, price with check date when known,
evidence, and the next action. Mark unknown or stale data as unverified. End with
one clear question if a write is next.

## Failures

| Result                                        | What to do                                                  |
| --------------------------------------------- | ----------------------------------------------------------- |
| `Missing scope`                               | Ask for a new API key from Settings; stop.                  |
| HTTP 429                                      | Quota exhausted; state the plan limit and upgrade path.     |
| `Project not found`                           | Call `list_projects`; do not guess.                         |
| `Plan limit reached`                          | Explain the limit and offer the upgrade path.               |
| `Resource not found`                          | Search by name; the slug may have changed.                  |
| `Confirmation required`                       | Ask explicitly, then repeat with `confirm: true`.           |
| `Tracker is available on Pro and Studio`      | Explain the plan requirement; do not retry.                 |
| Price `null` or checked more than 90 days ago | Say the price is unverified; offer `report_resource_issue`. |

## References

- [Tool reference](references/tool-reference.md): inputs, outputs and failure branches for all 13 tools.
- [Workflows](references/workflows.md): end-to-end flows, free vs paid, and quota checks.
- [Safety](references/safety.md): boundaries, disclosure, privacy and confirmations.
