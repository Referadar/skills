# Workflows

These flows match the router in `SKILL.md`. Each ends at the stated stop
condition; do not continue into writes without a new user request.

## Free vs paid

| Capability                                                | Free  | Pro   | Studio |
| --------------------------------------------------------- | ----- | ----- | ------ |
| Library search, detail and preview                        | Yes   | Yes   | Yes    |
| Projects                                                  | 1     | 3     | 10     |
| MCP calls per month                                       | 100   | 1,000 | 5,000  |
| `analyze_website` action plan depth                       | Top 3 | Full  | Full   |
| Tracker writes (`save_opportunity`, `update_opportunity`) | No    | Yes   | Yes    |

Library data is free to read, but every MCP call still needs an API key and
counts against the plan quota. Paid listings are never presented as free.
`save_opportunity` and `update_opportunity` return
`Tracker is available on Pro and Studio` on Free.

## Quota checks

- Only `tools/call` counts. `initialize`, `tools/list` and `ping` are free.
- Call `get_account_usage` before a batch of five or more calls, or when the
  user asks for a broad comparison.
- `analyze_website` writes a snapshot and costs one call. `get_portfolio_score`
  is read-only and never starts a run; if no snapshot exists it returns
  `nextAction: "analyze_website"`.
- On HTTP 429, stop and state the monthly limit and upgrade path. Do not retry
  in a loop or suggest bypassing the quota.

## 1. Find and compare opportunities

1. Collect the product profile: niche, product type, audience, language, stage
   and budget. If the user has no budget, show both free and paid options.
2. Call `search_resources`. For a free-only pass use `cost: "free"` or
   `max_price_cents: 0`; for a ceiling use a value such as `max_price_cents:
   5000`. A ceiling excludes unknown prices, so say that.
3. Pick three to five candidates and call `get_resource` for each. Each detail
   call is a separate quota unit; do not fetch the whole result set.
4. Compare price (`priceAmountCents` + `priceCurrency`), `priceCheckedAt`,
   requirements, expected link attribute, verification status and effort.
5. Deliver the shortlist with the check date per item. If `priceCheckedAt` is
   `null` or older than 90 days, label the price unverified and offer
   `report_resource_issue`.
6. Stop when the shortlist is delivered. Only offer to save rows if the user has
   a project and tracker access, and only after explicit confirmation.

## 2. Assess a domain before creating a project

1. Collect domain, primary niche, product types, audiences, languages and stage.
2. Call `preview_gap_check`. It returns a limited preview only: top 3 gaps and
   top 3 actions, with no project created and nothing persisted.
3. Present the score, grade and top gaps. Say clearly that this is a preview,
   not a saved analysis.
4. Stop. If the user wants the full plan, ask whether to create a project; only
   then continue to workflow 3 with `create_project` and `confirm: true`.

## 3. Full plan for an owned site

1. Call `get_account_usage` when the user has not shared their plan, or when the
   remaining quota may be low.
2. Call `list_projects`. If it is empty, collect domain, name, niche, product
   types, audiences, languages and stage, then ask for confirmation before
   `create_project` with `confirm: true`. Free allows one project; a duplicate
   domain returns the existing project instead of creating another.
3. Call `analyze_website` for the chosen `project_id`. Note the score, weakest
   dimension, top gaps and `limited`. Free receives the Top 3 view.
4. Call `get_checklist`. Already-owned resources are excluded; take the first
   three actions.
5. Checklist items do not carry price or requirements. For each shortlisted
   action, call `get_resource` on its slug when price or eligibility matters,
   then report worth, odds with `basedOn`, match score, effort, price with check date, evidence,
   requirements and the exact submission step. Those calls consume quota; fetch
   only the three you will present.
6. Ask which actions to track. After explicit confirmation, call
   `save_opportunity` with `confirm: true` and `status: "saved"`. On Free,
   explain that the tracker requires Pro or Studio instead.
7. Stop with a short checklist and a follow-up date. Do not re-run
   `analyze_website` "just in case".

## 4. Review the current tracker

1. Call `list_opportunities`, optionally filtered by `project_id` or `status`.
2. Summarize counts by status and flag stale rows: submitted long ago without a
   result, approved without an acquired URL, or saved with no next action.
3. Propose each change one at a time and ask for confirmation. Do not batch
   confirmations the user has not seen.
4. After agreement, call `update_opportunity` with the new `status`, optional
   `acquired_url`, optional `note`, and `confirm: true`.
5. Stop after the summary and any confirmed updates. Re-analyze only if the user
   asks for a refreshed plan.

## 5. Mark a link acquired

1. Resolve the opportunity with `list_opportunities` if the ID is unknown. Ask
   for the live URL if the user has not provided it.
2. Confirm the exact row, the status `link_acquired`, and the URL.
3. Call `update_opportunity` with `opportunity_id`, `status: "link_acquired"`,
   `acquired_url` and `confirm: true`. This requires Pro or Studio.
4. Stop. Do not mark anything submitted or acquired without explicit agreement.

## 6. Report an outdated price or URL

1. If the resource ID is unknown, find it with `search_resources` and confirm
   with `get_resource`.
2. Compare what the user observed with the record: price, check date,
   submission URL, requirements or eligibility.
3. Call `report_resource_issue` with the `resource_id` and a specific `issue`
   (5-2,000 characters). Include what changed and where it was seen.
4. Tell the user the report is queued for review. Do not claim it is fixed, do
   not give a turnaround promise, and do not edit the resource or retry.
5. Stop. The admin review queue owns the change.
