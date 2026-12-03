---
name: responsive-audit
description: Use when the user wants to know which accessibility or HTML issues a website has only on some devices, screen orientations or color schemes (phone vs laptop, portrait vs landscape, light vs dark theme, reduced motion), with the Rocket Validator MCP.
---

# Responsive audit

Several reports of the same site, one per **combination** of device,
orientation and color scheme, then a comparison that separates the issues every
combination has from the ones only some have. Tool details are in the
`rocket-validator-mcp` skill.

## Steps

1. **Plan.** `info` → `your_access`. Emulation needs
   `features.browser_emulation`; without it, tell the user and stop. Use every
   engine the plan has: most device differences show up in Axe Core and
   AccessLint Core, rarely in W3C Validator.
2. **Ask the user** how many pages each report covers (default 100, up to
   `max_pages`), whether to add reduced motion, and whether to run the reports
   **in parallel** (faster) or **one first, then the rest** (every report checks
   the same pages, see step 5). Parallel is safe for their site: Rocket
   Validator caps the requests to one host across all reports. Each report
   spends credits for its pages: tell them the total (pages × reports) against
   `remaining_credits` and wait for their go-ahead before creating anything.
3. **Pick the devices.** `devices action="list"`: one with `category` `laptop`
   (not the 800×600 "Default"), one with `category` `phone`.
4. **The combinations**, each with `color_scheme` set explicitly:

   | Combination | `device_id` | `device_rotated` | `color_scheme` |
   |---|---|---|---|
   | laptop-light | laptop | false | `light` |
   | laptop-dark | laptop | false | `dark` |
   | phone-portrait-light | phone | false | `light` |
   | phone-portrait-dark | phone | false | `dark` |
   | phone-landscape-light | phone | true | `light` |
   | phone-landscape-dark | phone | true | `dark` |

   With reduced motion, one more: laptop-light-reduced-motion, as laptop-light
   with `reduced_motion="reduce"`. Add it to every combination only if the user
   asks.
5. **The pages.** Hidden menus change what the crawler finds on each device,
   so reports crawled separately can cover different pages.
   - **In parallel:** create every combination at once (step 6) and compare
     only the URLs present in every report.
   - **One first, then the rest:** create laptop-light and wait for it to
     finish. When `features.initial_urls_and_exclusions`, give the other
     reports its page URLs (`web_pages action="list"`) as `initial_urls` with
     `deep_crawl=false`. Without that feature, this gains nothing: run in
     parallel instead.
6. **Create the reports** with identical settings apart from the emulation,
   each tagged `responsive` plus its combination name. Poll until every report
   has its counts.
7. **Compare.** For each engine, `common_*_issues action="list"` on every
   report. Match W3C Validator issues by message and Axe/AccessLint issues by
   `rule_id`, and build one table: an issue per row, a combination per column,
   the pages affected in each cell (the `web_pages` action of the common tool).
   Then class each issue by the combinations that have it:
   - **every combination**: not device-specific; list it once, briefly.
   - **one dimension**: all phone, all dark, all landscape… Name the
     dimension (dark theme contrast, phone target size, landscape reflow).
   - **one combination**: name it.
   - **same issue, different spread**: in every combination but on more pages
     in some.
8. **Report** the device-specific issues first, by impact then pages, each
   with an affected page, its element (`*_issues` on that page) and the guide
   (`*_guides action="get"`). Link every report's `rocket_validator_url`.

The comparison is done when every issue in any of the reports is in one of the
four classes.
