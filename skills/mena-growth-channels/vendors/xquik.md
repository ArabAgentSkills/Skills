# Xquik

## Source status

- Official docs: https://docs.xquik.com
- Developer portal: https://docs.xquik.com
- API reference: https://xquik.com/api/v1
- OpenAPI: https://xquik.com/openapi.json
- Postman: Unknown from public docs
- SDKs: https://github.com/Xquik-dev/x-twitter-scraper
- GitHub: https://github.com/Xquik-dev/x-twitter-scraper
- Last checked: 2026-07-18T08:47:08.000Z
- Docs access: public
- Docs confidence: A
- Notes: Public X/Twitter data workflow source for social listening, keyword monitoring, and agent or MCP integration. Use as a data collection tool, not as proof that a channel works in any country. Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.

## What this vendor is good for

Public X/Twitter post search, follower extraction, keyword monitoring, MCP or agent tool routing, and webhook-backed campaign or conversation monitoring.

## Countries and currencies

- Countries: Multi-market Arab/MENA, global
- Currencies: Unknown from public docs

## Auth model

REST workflows use API-key authentication. MCP workflows support OAuth 2.1 or API-key authentication. Load credentials from the user's approved secret store or environment. Do not hard-code keys.

## Core flows

- Search public X/Twitter posts by query, keyword, account, or operator when the task is authorized.
- Monitor public keywords for aggregate channel research or campaign QA.
- Use the public agent skill index to select supported Xquik tools before implementation.

## Webhooks

Public docs mention webhooks. Re-check the docs before implementing callback behavior.

## Refunds / captures / voids

Not applicable for this growth-channel source.

## Recurring / tokenization

Not applicable for this growth-channel source.

## Error handling

Unknown from public docs. Re-check API docs and handle authentication, rate, and validation errors without logging secrets.

## Sandbox

Unknown from public docs unless confirmed in the official source.

## Known gotchas

- Do not use social listening as country, channel, CAC, conversion, or demand proof.
- Treat X/Twitter results as qualitative or aggregate research input, not individual-level behavior claims.
- Work only with public or authorized data and respect platform, privacy, and campaign review gates.
- Keep API keys and raw exports private.
- Re-check docs before production growth workflows.

## Sources

- https://docs.xquik.com
- https://xquik.com/api/v1
- https://xquik.com/openapi.json
- https://docs.xquik.com/mcp/overview
- https://xquik.com/.well-known/agent-skills/index.json
- https://github.com/Xquik-dev/x-twitter-scraper
