# Rocket Validator plugin

[Rocket Validator](https://rocketvalidator.com) crawls a website and checks
every page with the W3C Validator (HTML), Axe Core and AccessLint Core
(accessibility, WCAG). This plugin connects your AI assistant to the
Rocket Validator MCP server and adds skills that tell it how to run an audit,
triage the results and verify the fixes.

## What's inside

| | |
|---|---|
| MCP server | `https://rocketvalidator.com/mcp/server` (Streamable HTTP, OAuth) |
| `rocket-validator-mcp` skill | The audit workflow: check the plan, create a report, triage by severity, locate elements, read the fix guide, re-check |
| `responsive-audit` skill | One report per device, orientation and color scheme (laptop, phone portrait and landscape, light and dark, optionally reduced motion), then the issues only some of them have |
| `deploy-regressions` skill | Compare a report after a deploy with the one before it, and check every deploy with a schedule |
| `validate-sitemap` skill | Validate exactly the pages an XML or TXT sitemap lists |

## Install

**Claude Code**

```sh
claude plugin marketplace add rocketvalidator/rocketvalidator-ai-plugin
claude plugin install rocket-validator@rocket-validator
```

**Codex and the ChatGPT desktop app**

```sh
codex plugin marketplace add rocketvalidator/rocketvalidator-ai-plugin
```

Then install Rocket Validator from the Plugins Directory.

**Any other MCP client:** add `https://rocketvalidator.com/mcp/server` as a
remote MCP server. Setup for each client:
https://rocketvalidator.com/docs/mcp

## Account

The guide tools (`w3c_validator_guides`, `axe_guides`, `accesslint_guides`)
work without an account. Everything else asks you to sign in to Rocket
Validator the first time it's used. Every plan includes the MCP server, the
free trial too: the trial validates HTML on up to 25 pages, and Axe Core and
AccessLint Core need a paid plan. See https://rocketvalidator.com/pricing.

## What it sends and where

- The plugin runs no local code. Its only network destination is
  `rocketvalidator.com`, through the MCP server.
- The tools send Rocket Validator what you ask for: the URLs to validate and
  the report settings. Rocket Validator's crawler then fetches those public
  pages from its own servers.
- Reports are stored in your Rocket Validator account. Each MCP request is
  logged with your account for 30 days, without your IP address or any free
  text from the request. Your prompts and chats never reach Rocket Validator.
- Privacy policy: https://rocketvalidator.com/privacy
- Terms: https://rocketvalidator.com/terms

## Support

support@rocketvalidator.com

## License

MIT. See [LICENSE](LICENSE).
