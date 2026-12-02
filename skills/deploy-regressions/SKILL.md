---
name: deploy-regressions
description: Use when the user has deployed a website and wants to know whether the release introduced new HTML or accessibility issues, or wants Rocket Validator to check every deploy automatically.
---

# Regressions after a deploy

A regression is an issue present in the new report and absent from the
**baseline**: the latest report on the same site before the deploy. Tool details
are in the `rocket-validator-mcp` skill.

## Steps

1. **Find the baseline.** `reports action="list"` with `url` set to the site,
   `sort_by=last_checked_at`. The newest report before the deploy is the
   baseline. Without one, this run becomes the baseline: say so and stop after
   step 2.
2. **New report with the baseline's settings.** `reports action="get"` on the
   baseline, then `create_report` with the same `starting_url`, `max_pages`,
   engines, device and crawl options, tagged `deploy` plus the release name or
   commit if the user gave one. Poll until the counts populate.
3. **Compare.** Per engine, `common_*_issues action="list"` on both reports.
   Match W3C Validator issues by message and Axe/AccessLint issues by `rule_id`:
   - **New**: only in the new report. These are the regressions.
   - **Spread**: in both, on more pages now (`web_pages` action).
   - **Fixed**: only in the baseline.
   Pages that exist only in one report are new or removed pages, not regressions.
4. **Report** the regressions first, ordered by impact, each with the pages
   affected and the guide (`*_guides action="get"`), then spread, then fixed.
   Link both reports' `rocket_validator_url`.

The comparison is done when every issue of the new report is classed as new,
spread or unchanged.

## Checking every deploy

With `features.schedules`, `create_schedule` with the same settings and
`every="deploy"`. The schedule runs when the hosting platform calls its deploy
hook: open the schedule's `rocket_validator_url`, copy the hook URL there and
add it to the platform's post-deploy notifications
(https://rocketvalidator.com/docs/deploy-hooks). `schedules action="list_reports"`
then gives the report of each deploy to compare against the one before it.
