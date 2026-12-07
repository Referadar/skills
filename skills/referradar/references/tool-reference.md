# Tool reference

The endpoint defaults to `full`. Add `/mcp?profile=library|analysis|tracker|full`
to limit discovery; profiles are cumulative and `create_project` enters at
`analysis`. Every tool returns `content[0].text` as a JSON string; tools with an
output schema also return `structuredContent`. Business
failures return `isError: true` with one actionable line; missing scope is a tool
failure, while authentication and quota failures are HTTP 401/403/429.

"Write" means a persistent state change. "Confirm" means the input must include
`confirm: true` after the user explicitly agrees.

## `search_resources`

- **Profile minimum:** `library`
- **Access:** read; no confirmation
- **Key inputs:** `query`, `type` (directory, launch_platform, guest_post, resource_page, review, community, newsletter, podcast, open_source, partnership), `niche`, `product_type`, `audience`, `cost` (free, free_tier, paid, unknown), `max_price_cents`, `min_quality`, `difficulty`, `limit`.
- **Returns:** `{ items, total, page, pageSize }`. Items include `priceAmountCents`, `priceCurrency`, `priceCheckedAt`, `priceNote`, `verificationStatus`, `lastVerifiedAt`, `qualityGrade` and `submissionUrl`.
- **Fails:** invalid filter returns `Invalid filter: ...`; missing scope returns `Missing scope: ...`. `max_price_cents: 0` means verified free only and excludes unknown prices.

## `get_resource`

- **Profile minimum:** `library`
- **Access:** read; no confirmation
- **Key inputs:** `slug`
- **Returns:** `{ resource, paths }`. `paths` carry the public submission routes, each with label, channel, ask, cost type, price, price check date, period, expected and observed link attribute, link condition, requirement flags, review window and submission URL. Missing scalar values are `null`; enum-style unknowns are `unknown`, not zero or false.
- **Fails:** `Resource not found`; missing scope.

## `preview_gap_check`

- **Profile minimum:** `library`
- **Access:** read; nothing is persisted; no confirmation
- **Key inputs:** `domain`, `primary_niche`, `product_types`, `audiences`, `languages`, `stage` (idea, launched, growing)
- **Returns:** `{ preview }` with domain, score, gap map, top 3 actions, coverage, `limited: true`, computed time and algorithm version.
- **Fails:** `Invalid profile: ...` for a bad domain or taxonomies; missing scope. It consumes one MCP call but creates no project.

## `list_projects`

- **Profile minimum:** `analysis`
- **Access:** read; no confirmation
- **Key inputs:** `limit` (1-50, default 20)
- **Returns:** `{ items, total, page, pageSize }`; each project includes its `id`, domain, niche and stage. Use `id` as `project_id`.
- **Fails:** missing scope.

## `create_project`

- **Profile minimum:** `analysis`
- **Access:** write; **confirmation required**
- **Key inputs:** `domain`, `name`, `primary_niche`, `product_types`, `audiences`, optional `description`, `niches`, `languages`, `stage`, `market`, and `confirm: true`.
- **Returns:** `{ created: true, project }`. A duplicate domain is a success with `{ created: false, duplicateDomain: true, project, message }`.
- **Fails:** missing `confirm`; `Plan limit reached: ...` (Free 1, Pro 3, Studio 10); `Invalid project: ...`; missing scope.

## `analyze_website`

- **Profile minimum:** `analysis`
- **Access:** write (analysis snapshot); no confirmation, but consumes quota
- **Key inputs:** `project_id`
- **Returns:** `{ analysis }` with score, gap map, action plan, coverage, `limited`, computed time and algorithm version. Free plans get the limited Top 3 view.
- **Fails:** `Project not found`; missing scope. Do not run it every turn.

## `get_portfolio_score`

- **Profile minimum:** `analysis`
- **Access:** read; never writes, never starts an analysis; no confirmation
- **Key inputs:** `project_id`
- **Returns:** `{ score, coverage }` when a snapshot exists. Otherwise `{ score: null, coverage: null, nextAction: "analyze_website", message }`.
- **Fails:** `Project not found`; missing scope.

## `get_checklist`

- **Profile minimum:** `analysis`
- **Access:** read; no confirmation
- **Key inputs:** `project_id`, `limit` (1-50, default 15)
- **Returns:** `{ project: { id, domain, name }, items }`. Items are sorted by `worth` (0-100) and include `odds` (0-1), `scoreReasons`, `basedOn` (`observed` or `heuristic`), match score, effort, reason, gap flags, verification evidence and submission URL; already-owned resources are excluded. Items do not carry price or requirements; call `get_resource` for those before quoting a price.
- **Fails:** `Project not found`; missing scope.

## `list_opportunities`

- **Profile minimum:** `tracker`
- **Access:** read; no confirmation
- **Key inputs:** optional `project_id`, optional `status` (saved, submitted, approved, link_acquired, rejected, expired), `limit` (1-50, default 20)
- **Returns:** `{ items, total, page, pageSize }`. Each opportunity includes its `id`, project, resource summary, status, notes, submitted/approved/acquired timestamps and `acquiredUrl`.
- **Fails:** missing scope. A Free account can read rows but cannot write them.

## `save_opportunity`

- **Profile minimum:** `tracker`
- **Access:** write; **confirmation required**
- **Key inputs:** `project_id`, `resource_id`, optional `status` (default `saved`), optional `note`, optional `acquired_url`, and `confirm: true`.
- **Returns:** `{ opportunity }`. The project + resource pair is upserted, so saving an existing pair updates it.
- **Fails:** missing or false `confirm`; `Tracker is available on Pro and Studio`; `Invalid opportunity: ...`; `Project or resource not found for this account`; missing scope.

## `update_opportunity`

- **Profile minimum:** `tracker`
- **Access:** write; **confirmation required**
- **Key inputs:** `opportunity_id`, `status` (required), optional `acquired_url`, optional `note`, and `confirm: true`.
- **Returns:** `{ opportunity }`.
- **Fails:** missing or false `confirm`; `Tracker is available on Pro and Studio`; `Opportunity not found`; missing scope. Use `status: "link_acquired"` with the live URL when a link goes live.

## `report_resource_issue`

- **Profile minimum:** `library`
- **Access:** write to the review queue only; no confirmation
- **Key inputs:** `resource_id`, `issue` (5-2,000 characters)
- **Returns:** `{ queued: true, candidate }`. This creates an admin review candidate; it does not edit the resource.
- **Fails:** `Resource not found`; missing scope. Say "queued", never "fixed", and do not retry to force an update.

## `get_account_usage`

- **Profile minimum:** `analysis`
- **Access:** read; no confirmation
- **Key inputs:** none
- **Returns:** `{ plan, limits, usage, remaining }` for projects and monthly MCP calls.
- **Fails:** missing scope. Use it before a batch of five or more calls.
