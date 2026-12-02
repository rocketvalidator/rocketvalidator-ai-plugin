---
name: rocket-validator-mcp
description: Use when an AI assistant has the Rocket Validator MCP connected and needs to audit or fix a website's HTML validation or accessibility (WCAG) issues — creating validation reports, reading W3C Validator / Axe Core / AccessLint Core results, locating and fixing affected elements, prioritising by severity, and verifying fixes.
---

# Auditing and fixing a site with the Rocket Validator MCP

## Overview

Rocket Validator (rocketvalidator.com) crawls a website and validates every page
with up to three engines in a single crawl:

| Engine | Checks | CSS selector? |
|--------|--------|---------------|
| **W3C Validator** (Nu) | HTML markup + **inline** CSS (not standalone CSS files) | No — locate by code snippet + line/column |
| **Axe Core** | Accessibility (WCAG) | Yes, when available |
| **AccessLint Core** | Accessibility (WCAG) | Yes, when available |

**Core loop:** check what the plan allows → baseline report → triage common
issues → fix HTML first, then accessibility, most critical first → re-check to
verify.

Full per-tool parameters and response fields: **[tools-reference.md](tools-reference.md)**.
Read it before your first `create_report` or `recheck_web_pages`, or when a tool
rejects your arguments.

## Setup

1. **Connect the MCP server.** Streamable HTTP endpoint:
   `https://rocketvalidator.com/mcp/server`. Setup for Claude, Codex and OpenCode:
   `https://rocketvalidator.com/docs/mcp`.
2. **Accounts.** The three guide tools (`w3c_validator_guides`, `axe_guides`,
   `accesslint_guides`) work without signing in. Everything else needs an
   account, and every plan includes the MCP, the free trial too. Any other tool
   called before signing in gets a 401, and the client opens the OAuth sign-in.
3. **Scopes.** On sign-in the client asks for `mcp:read` and `mcp:write`, and
   the consent screen offers write access ticked. The four tools that create
   something or spend credits need `mcp:write`: `create_report`,
   `create_schedule`, `create_muting`, `recheck_web_pages`. If the user unticked
   write, those get a 403 `insufficient_scope`. Some clients then ask the user
   to approve write access; with the others, tell the user to remove the
   connection and add it again, ticking write access.
4. **Tool names.** Some clients prefix them (e.g. `mcp__<server>__reports`). This
   skill uses the bare names. The 21 tools:
   - Account: `info`
   - Reports and pages: `reports`, `create_report`, `web_pages`, `recheck_web_pages`
   - Per-page issues: `w3c_validator_issues`, `axe_issues`, `accesslint_issues`, `axe_manual_reviews`
   - Report-wide issues: `common_w3c_validator_issues`, `common_axe_issues`, `common_accesslint_issues`, `common_axe_manual_reviews`
   - Guides: `w3c_validator_guides`, `axe_guides`, `accesslint_guides`
   - Schedules, mutings, devices: `schedules`, `create_schedule`, `mutings`, `create_muting`, `devices`

## The workflow

### 1. Check what the user's plan allows

Call `info` (it takes a `query` string; any short question works). Its
`your_access` says what the user can use right now:

- `engines`: `w3c_validator` (always), `axe`, `accesslint`, `manual_reviews`
- `features`: `schedules`, `mutings`, `browser_emulation`, `screenshots`,
  `dynamic_crawler`, `initial_urls_and_exclusions`, `raw_check_results`
- `max_pages` per report, and `remaining_credits` in this `credits_period`

Offer the user only what it allows, and ask which of those engines they want.
On the free trial that's W3C Validator, up to 25 pages. When the user wants
something their plan lacks, say so; `how_to_buy` in `info` says which plans are
on sale. Suggest only those, never a plan that isn't in `plans`.

### 2. Create the baseline report

One reference report to measure everything against. Every call sets
`perform_w3c_validator_checks`; **Axe and AccessLint are off unless asked**, so
enable the other engines the plan includes, and store Axe's manual-review checks:

```
create_report
  starting_url="https://example.com"
  max_pages=<enough to cover the site, up to your_access.max_pages>
  perform_w3c_validator_checks=true  # required, true or false
  perform_axe_checks=true            # if your_access.engines.axe
  perform_accesslint_checks=true     # if your_access.engines.accesslint
  store_incomplete_checks=true       # if your_access.engines.manual_reviews
  tags="baseline"
```

Creating a report spends credits. The crawl is **async**: the response returns
the report `id` and `rocket_validator_url` right away, with counts null or 0.
Poll `reports action="get"` (or `web_pages action="list"`) until pages and counts
populate before triaging.

### 3. Triage: severity first, then breadth

Start from the **`common_*` tools**: they aggregate one engine's issues across the
whole report, so you fix a root cause once instead of page by page.

- `common_w3c_validator_issues`: group by message; **errors before warnings**.
- `common_axe_issues` / `common_accesslint_issues`: filter by `impact`
  (`critical` → `serious` → `moderate` → `minor`) to find the worst rules.
- `common_axe_manual_reviews`: Axe "incomplete" checks a human must judge.

**Priority = severity first, then how many pages it hits.** A `critical` rule on
5/5 pages outranks a `serious` one on 1 page. Filter by the highest `impact` in
the tool call instead of fetching everything and ranking by hand. Each common
issue's `web_pages` action lists the affected pages.

### 4. Fix HTML first, accessibility second

Invalid markup can cause or mask accessibility failures, so fix in this order:

1. **W3C Validator errors**, then warnings.
2. **Axe / AccessLint** violations, **critical → serious → moderate → minor**.
3. **Axe manual reviews**: inspect, then fix or mute (`create_muting`).

Read the fix guide for a rule before editing (step 6).

### 5. Locate the affected elements

The per-page tools (`w3c_validator_issues`, `axe_issues`, `accesslint_issues`,
`axe_manual_reviews`) return an `elements` list. Get `web_page_id` from
`web_pages`.

- **Axe / AccessLint:** each element has a **CSS selector** (`selector` / `target`)
  and an HTML snippet (`extract`). Prefer the selector to find the element in the
  source. AccessLint also gives a suggested `fix`, Axe a `failure_summary` and `checks`.
- **W3C (HTML):** **no CSS selector.** Locate by the `extract` snippet and its
  position (`first_line`/`first_column`, `last_line`/`last_column`;
  `hilite_start`/`hilite_length` mark the flagged substring).

### 6. Read the guide

Issues carry a `help_url` and, when a Rocket Validator guide exists, a
`guide_url`. Read the guide with the guide tools:

- `axe_guides` / `w3c_validator_guides`: `action="get"` with the slug, or
  `action="search"` by keyword.
- `accesslint_guides`: `action="get"` with the issue's `rule_id`
  (e.g. `distinguishable/color-contrast`).

`get` returns the guide's `intro` and `body` in Markdown. `list` and `search`
return 25 summaries per page (`page`, `page_size` up to 100).

### 7. Verify the fixes

After the fixes are deployed, re-validate instead of assuming:

- **Targeted:** `recheck_web_pages` with the `report_id` and the page `ids`.
  Spends credits like a manual re-check.
- **Full re-audit:** `create_report` again with the same settings and a tag like
  `verify-1`; compare counts against the baseline.

Repeat until the criticals are gone.

## Browser integration (when a browser is connected)

- **Show the Rocket Validator report.** Report, page and issue responses include
  a `rocket_validator_url` deep link. Open it to show the findings in the product
  UI, which has its own Highlighter for Axe issues.
- **Highlight on the live site.** Open the issue's `web_page_url`, then:
  - Axe / AccessLint: `document.querySelector(selector)` to scroll to and
    outline the element.
  - W3C: no selector; find the `extract` text or line/column in the page source.
- The **rv-highlighter Chrome extension** (decodes `#rv-highlight=` URL
  fragments) is a separate product and isn't present in automated browsers.
  Don't retry a fragment URL that didn't activate; use the selector yourself, or
  give the user the `rocket_validator_url`.

## Quick reference

| Need | Tool |
|------|------|
| What the plan allows | `info` → `your_access` |
| List or find reports | `reports action="list"` (`sort_by=last_checked_at`, `page_size=1` for the latest) |
| Run a new audit | `create_report` (write) |
| Pages in a report | `web_pages action="list"` (filter by `*_issue_id`) |
| Re-validate pages | `recheck_web_pages` (write) |
| Worst rules across a report | `common_axe_issues` / `common_accesslint_issues`, filter `impact` |
| Issues on one page | `w3c_validator_issues` / `axe_issues` / `accesslint_issues` (need `web_page_id`) |
| Manual-review checks | `axe_manual_reviews`, `common_axe_manual_reviews` |
| How to fix a rule | `*_guides action="get"` or `"search"` |
| Recurring audits | `schedules` to read, `create_schedule` (write) |
| Suppress noise | `mutings` to read, `create_muting` (write) |
| Viewport / device presets | `devices action="list"` |

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Offering engines the plan lacks | Read `info.your_access` first; options outside it are rejected |
| Baseline missing accessibility | Axe and AccessLint are **off** by default: set `perform_axe_checks` and `perform_accesslint_checks` |
| No manual-review data later | Set `store_incomplete_checks=true` at creation; it can't be added afterwards |
| Reading empty counts right after creating | The crawl is async; poll `reports action="get"` |
| Ranking by frequency alone | Severity **first**, then breadth (pages affected) |
| Looking for a CSS selector on an HTML issue | W3C issues have none: use `extract` + line/column |
| Several tags as one string | `tags` takes one tag per line: `"production\nclient-a"` with a real newline is two tags |
| Using the old actions | Creating and re-checking moved to `create_report`, `create_schedule`, `create_muting` and `recheck_web_pages`; `reports`, `schedules`, `mutings` and `web_pages` only read |
