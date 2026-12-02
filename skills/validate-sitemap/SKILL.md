---
name: validate-sitemap
description: Use when the user wants to validate the pages listed in an XML or TXT sitemap, a section of a site, or exactly a known set of URLs with the Rocket Validator MCP, instead of letting the crawler discover pages.
---

# Validating a sitemap

Rocket Validator takes an XML or TXT sitemap as the `starting_url` and validates
the pages it lists. Tool details are in the `rocket-validator-mcp` skill.

## Steps

1. **Find the sitemap.** The user's URL, or `/sitemap.xml`, or the `Sitemap:`
   lines of `/robots.txt`. A sitemap index lists other sitemaps: pass one of
   those child sitemaps, the one for the section the user cares about. The
   sitemap has to be on the same host as the pages it lists.
2. **Size it.** Count the URLs in the sitemap. `info` → `your_access.max_pages`
   caps each report and `remaining_credits` caps the month. A sitemap larger
   than `max_pages` gets split: one report per child sitemap of the index, or
   tell the user how many pages fit.
3. **Report.** `create_report` with `starting_url` = the sitemap URL,
   `max_pages` = its URL count (up to the cap), `deep_crawl=false` so only the
   listed pages are validated, the engines the plan has, and a tag naming the
   sitemap. Poll until the counts populate.
4. **Check coverage.** `web_pages action="list"`: `pagination.total_count`
   should match the sitemap's URL count. Fewer pages usually means redirects,
   errors or duplicate canonical URLs (`prefer_canonical_urls`); name the
   missing URLs.
5. **Triage** as in `rocket-validator-mcp`: common issues by severity, then
   pages affected.

Done when the user has the issue summary and the list of sitemap URLs that
weren't validated, if any.
