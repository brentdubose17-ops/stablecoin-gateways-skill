# stablecoin-gateways-skill

Agent skill for [Stablecoin Gateways](https://api.stablecoingateways.com), a pay-per-call data API for AI agents.

The skill, **verify-before-you-pay**, shows an agent how to look up sourced facts about a counterparty, merchant, company or crypto wallet before paying it, and how to verify the signed receipt and its Payment Justification Record (PJR v0.1) afterwards.

- API: https://api.stablecoingateways.com
- Docs for agents: https://api.stablecoingateways.com/llms.txt
- OpenAPI: https://api.stablecoingateways.com/openapi.json
- Remote MCP server: https://api.stablecoingateways.com/mcp
- Offline receipt and PJR verifier: https://github.com/brentdubose17-ops/verify-pjr

## Install

```bash
npx skills add brentdubose17-ops/stablecoin-gateways-skill
```

To install only this skill:

```bash
npx skills add brentdubose17-ops/stablecoin-gateways-skill --skill verify-before-you-pay
```

Or copy `skills/verify-before-you-pay/SKILL.md` into your agent's skills directory.

## What the API offers

- 14 paid endpoints, $0.001 to $0.01 per call: OFAC wallet-address lookups, OFAC/EU/UK sanctions name screens, counterparty and merchant checks, LEI, SEC, domain facts, FX, recalls, business days and more.
- Payment per call over x402 v2 in USDC on Base, or XRP or RLUSD on the XRP Ledger (`/v1/lei` also accepts USDC on Incentiv). No account or API key.
- Every paid response carries a provenance block and an Ed25519-signed receipt in a public Merkle log. Free verification routes include `/v1/log/sth`, `/v1/sanctions/snapshot`, `/v1/log/witness` and `POST /v1/verify-receipt`.
- Evidence only: named sources, retrieval times and limits. No score, rating or verdict, and not a compliance determination.

## Layout

```
skills/verify-before-you-pay/SKILL.md
```

## License

MIT (c) 2026 Brent DuBose. Operated by Brent DuBose; drafted with an AI assistant.

Contact: hello@stablecoingateways.com
