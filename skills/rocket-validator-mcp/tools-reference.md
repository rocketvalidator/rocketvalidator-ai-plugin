# Rocket Validator MCP — tools reference

Read this before the first `create_report` or `recheck_web_pages` call, or when a
tool rejects your arguments.

- **Scopes:** every tool needs `mcp:read`, except the three guide tools, which
  work without signing in. The four write tools (`create_report`,
  `create_schedule`, `create_muting`, `recheck_web_pages`) need `mcp:write`;
  without it they get a 403 `insufficient_scope`.
- **Plan:** `info.your_access` lists the engines and features the user's plan
  includes. A create call that asks for something outside it is rejected with an
  error naming what's missing.
- **Actions:** the read tools take an `action`; `info` and the write tools don't.
- **Pagination:** `page` (default 1) and `page_size` (default 25, max 100). List
  responses carry `count` (this page) and `pagination.total_count`. A page past
  the last one comes back empty.
- Most responses include a `rocket_validator_url` deep link into the report UI.

## Hierarchy

`report` → `web_pages` → per-page issues (`w3c_validator_issues`, `axe_issues`,
`accesslint_issues`, `axe_manual_reviews`). The `common_*` tools aggregate one
engine's issues across the whole report. IDs flow downward: get a `report_id`,
list its `web_pages` to get a `web_page_id`, then query issues on that page.

Efficient drill-down: `reports action="list"` (`page_size=1`,
`sort_by=last_checked_at`, `sort_order=desc`) → `web_pages action="list"`
(`page_size=1`) → issues `list` (`page_size=1`); read each
`pagination.total_count` for totals without over-fetching.

---

## info

Takes a `query` string (any short question). Returns the company, country,
engines (with the current Axe and AccessLint versions), the plans on sale, the
user's own plan, and:

- `your_access`: `engines` (`w3c_validator`, `axe`, `accesslint`,
  `manual_reviews`), `features` (`schedules`, `mutings`, `browser_emulation`,
  `screenshots`, `dynamic_crawler`, `initial_urls_and_exclusions`,
  `raw_check_results`), `max_pages`, `remaining_credits`, `credits_period`.
  A guest account gets its host's plan.
- `how_to_buy`: the plans on sale are the ones in `plans`, plus Enterprise.

---

## reports

Actions: `list`, `get`.

**list** filters: `url` (partial), `tag`, `created_by` (`all`|`me`|`guests`,
needs Guest Accounts). Sort by `url`, `num_web_pages`, `w3c_validator_issues`,
`axe_issues`, `accesslint_issues`, `manual_reviews`, `last_checked_at` and more
(`sort_order` `asc`/`desc`, default `desc`).

**get**: `id`.

## create_report (write)

| Param | Type | Default | Notes |
|-------|------|---------|-------|
| `starting_url` | string | — | Required; publicly accessible sites only |
| `max_pages` | int | 10 | Up to `your_access.max_pages` |
| `deep_crawl` | bool | true | Follow linked pages |
| `dynamic_crawler` | bool | false | JS-rendered pages (`features.dynamic_crawler`) |
| `initial_urls` | string | — | Newline-separated seed URLs (`features.initial_urls_and_exclusions`) |
| `exclusions` | string | — | Newline-separated URL patterns to skip (same feature) |
| `tags` | string | — | One tag per line, with a **real newline**: `"production\nclient-a"`; max 10, ≤50 chars each |
| `rate_limit` | int | 1 | Requests/second |
| `prefer_canonical_urls` | bool | true | |
| `perform_w3c_validator_checks` | bool | — | **Required**, `true` or `false`: HTML markup + inline CSS |
| `perform_axe_checks` | bool | **false** | `engines.axe` |
| `perform_accesslint_checks` | bool | **false** | `engines.accesslint` |
| `store_incomplete_checks` | bool | **false** | Axe manual reviews (`engines.manual_reviews`) |
| `store_raw_*_checks` | bool | false | Raw engine payloads (`features.raw_check_results`) |
| `store_screenshot` | bool | false | `features.screenshots` |
| `device_id`, `device_rotated` | string, bool | —, false | Viewport preset from `devices` (`features.browser_emulation`) |
| `color_scheme` | string | `default` | `default`, `light`, `dark` (`features.browser_emulation`) |
| `reduced_motion` | string | `default` | `default`, `reduce`, `no-preference` (`features.browser_emulation`) |
| `shared` | bool | false | Publicly accessible report |

Returns `id` + `rocket_validator_url` right away; **counts are async**, so poll
`reports action="get"` until they populate. Spends credits; with none left it
returns an error and doesn't start the report.

---

## web_pages

Actions: `list`, `get`. Required: `report_id`.

**list** filters: `url` (partial); or the pages affected by one issue:
`w3c_validator_issue_id`, `axe_issue_id`, `accesslint_issue_id`,
`axe_manual_review_id` (rule ID, e.g. `color-contrast`). Sort by `url` (default),
`w3c_validator_issues`, `axe_issues`, `accesslint_issues`.

**get**: `id`.

## recheck_web_pages (write)

`report_id` and `ids` (a list of web page IDs). Re-validates those pages to
verify fixes without a new report. Spends credits like a manual re-check.

---

## Per-page issue tools

All require `report_id` + `web_page_id`. Actions: `list`, `get` (by `id`).

### w3c_validator_issues
Filters: `message` (partial), `tag` (`error`|`warning`). Response per issue:
`id`, `type`, `sub_type`, `message`, `help`, `how_many`, `tags`, `web_page_url`,
and `elements[]`, each with the code `extract`, its position
(`first_line`/`first_column`/`last_line`/`last_column`) and the flagged substring
(`hilite_start`/`hilite_length`). **No CSS selector** for HTML issues.

### axe_issues
Filters: `help` (partial), `tag` (WCAG, e.g. `wcag2aa`). Response per issue:
`id`, `rule_id` (e.g. `color-contrast`), `engine`, `impact`
(`critical`/`serious`/`moderate`/`minor`), `impact_order` (4→1), `help`,
`help_url`, `description`, `engine_version`, `result_type` (`violation`),
`guide_url`, `tags`, `how_many`, `web_page_url`, and `elements[]`, each with the
HTML `extract`, CSS `selector`/`target`, `failure_summary`, and `checks`
(`any`/`all`/`none` → `id`/`message`/`data`).

### accesslint_issues
Filters: `message` (partial, ignoring case: the rule heading, any element
message or the rule ID), `impact`. No WCAG `tag` filter. Response per issue:
`id`, `rule_id` (e.g. `distinguishable/color-contrast`), `engine`, `message`,
`impact`, `impact_order`, `how_many`, `engine_version`, `guide_url`,
`web_page_url`, and `elements[]`, each with the HTML `extract`, CSS
`selector`/`target`, `message`, `context`, and a suggested `fix`.

### axe_manual_reviews
Axe "incomplete" checks a human must judge, only for reports created with
`store_incomplete_checks=true`. Filters: `help`, `tag`. `get` by rule `id`
(e.g. `color-contrast`). Response includes `rule_id`, `engine` (`axe`), `impact`,
`impact_order`, `help`, `help_url`, `description`.

---

## Common (report-wide) issue tools

`common_w3c_validator_issues`, `common_axe_issues`, `common_accesslint_issues`,
`common_axe_manual_reviews`. Required: `report_id`. Actions: `list`, `get` (by
the `id` that `list` returns: a sample issue ID for W3C Validator, the rule ID
for Axe and AccessLint), `web_pages` (the pages affected by that common issue).
Filters mirror the per-page tools (`help`/`message`, `tag`, `impact`). **Best
entry point for triage:** filter Axe/AccessLint by the highest `impact` first,
then use `web_pages` to see the spread.

---

## Guide tools

`w3c_validator_guides`, `axe_guides`, `accesslint_guides`. No account needed.

- `list` (filter `tag`; Axe also `ruleset`; AccessLint also `category`, `wcag`,
  `level`, `fixability`, `ruleset`) and `search` (`query` keyword) return 25
  summaries per page (`page`, `page_size` up to 100): title, `tags`,
  `guide_url`, and the key `get` takes.
- `get`: `query` = the slug (W3C, Axe) or the `rule_id` (AccessLint). Returns
  `intro` and `body` in Markdown (AccessLint: `description`, `guidance`, `body`),
  plus `links`.

Issue responses link the right guide via `guide_url`.

---

## schedules

Recurring reports. Actions: `list`, `get`, `list_reports` (`schedule_id`).
Filters: `url`, `tag`. Sort by `url`, `max_pages`, `checks`, `deep_crawl`,
`rate_limit`, `last_run_at`.

## create_schedule (write)

`starting_url` is required. Takes the same crawl and check options as
`create_report`, plus the cadence: `every` (`day`, `week`, `month` or `deploy`,
default `deploy`, which only runs when a deploy webhook triggers it), `weekday`,
`monthday` (1–28), `months` (newline-separated names) and `active`. Needs
`features.schedules`. Each run spends credits.

## mutings

Rules that hide matching issues. Actions: `list`, `get`, `report` (the mutings
active in a report, by `report_id`). `list` filter: `search` (URL, message or
comment). Sort by `url`, `message`.

## create_muting (write)

`url_match` (min 5 chars) and `message` (min 3 chars), plus an optional
`comment`. Applies to this and future reports. Needs `features.mutings`.

## devices

Viewport and user-agent presets for `device_id`. Actions: `list`, `get`. A
virtual "Default" device (null `id`) is pinned first. Sort by `name`, `width`,
`height`, `is_mobile`.
