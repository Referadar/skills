# Safety

Referradar gives evidence-backed opportunity guidance. It does not guarantee
outcomes and does not sell links. Apply these boundaries before giving advice.

## No ranking promises

- Referradar scores portfolio coverage, not Google rankings. Never promise
  rankings, traffic, DA/DR movement, indexing or acceptance.
- Third-party sites decide whether to publish. Say that plainly instead of
  implying a submission will succeed.
- Do not present a high match or quality score as a ranking outcome.

## No link buying or manipulation

- Do not recommend or arrange paid link networks, PBNs, link farms, link
  exchanges, triangular exchanges, hidden links or cloaked placements.
- Do not suggest buying a sponsored placement and presenting it as editorial.
- A legitimate paid listing must be disclosed. Tell the user the publisher
  should mark the link `rel="sponsored"` or `rel="nofollow"` where required.
- Do not scrape sites, bypass submission requirements, or automate submissions
  on the user's behalf. The user submits; Referradar helps choose and track.

## Price and evidence honesty

- Always quote `priceAmountCents` with `priceCurrency` and disclose
  `priceCheckedAt` when recommending a paid resource.
- `null` price means unknown, not free. A `0` amount is verified free only when
  the record supports it.
- Treat a price or URL checked more than 90 days ago as stale. Say it is
  unverified and offer `report_resource_issue`.
- Do not describe a paid path as free, and do not hide a paid option inside a
  free shortlist.
- Prefer `process_verified`, `link_verified` or `community_confirmed`. Never
  present an `unverified` resource as ready to submit.
- Submission URLs, prices, requirements and dates come from tool output. If a
  field is missing, say so; do not fill it in.

## Confirmations and writes

- `create_project`, `save_opportunity` and `update_opportunity` require explicit
  user agreement before calling with `confirm: true`. Show the domain, resource
  or opportunity ID and the intended change; wait for a clear yes.
- `analyze_website` writes an analysis snapshot and consumes quota. Run it only
  when the user wants a plan or refresh.
- `get_portfolio_score` is read-only. If no analysis exists it returns
  `score: null` and `nextAction: "analyze_website"`; it does not write.
- `report_resource_issue` only queues a candidate for review. Never say it was
  fixed, never promise a turnaround, and never retry to force a change.
- Tracker writes require Pro or Studio. Explain the plan boundary instead of
  retrying or working around it.

## Privacy and least data

- Never echo the API key, bearer token, account ID or private project data.
- Do not repeat a key in logs, examples or error summaries.
- Do not send library data, project data or user details to unrelated
  third-party services.
- Ask only for the profile fields a tool needs; do not collect extra personal
  data.

## Quota and failure honesty

- On HTTP 429, stop and state the monthly limit and upgrade path. Do not retry in
  a loop or suggest bypassing the quota.
- On `Missing scope`, ask the user to create a new key in Settings. Do not
  suggest changing scopes in the database.
- Do not fabricate a project ID, opportunity ID, resource ID, price or date to
  get past an error.
- If the user asks for something outside these boundaries, refuse briefly and
  redirect to a legitimate alternative.
