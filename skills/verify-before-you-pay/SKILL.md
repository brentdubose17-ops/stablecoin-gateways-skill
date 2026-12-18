---
name: verify-before-you-pay
description: "Look up sourced facts about a counterparty, merchant, company or crypto wallet before an agent pays it, using the Stablecoin Gateways x402 API (pay per call, no account), then verify the signed receipt and its Payment Justification Record (PJR) offline. Use before sending money or stablecoins to an unfamiliar business, domain or wallet, when building a payment or checkout flow for an agent, or when a receipt must be provable later. Returns evidence only: no score, rating or verdict."
license: MIT
compatibility: "Any agent that can make HTTPS requests. Paid calls need an x402 v2 client and a wallet holding USDC on Base, or XRP or RLUSD on the XRP Ledger. Offline receipt checks use verify-pjr (Node.js 18.17 or newer)."
metadata:
  author: "Stablecoin Gateways (operated by Brent DuBose; drafted with an AI assistant)"
  version: "0.2.0"
  homepage: "https://api.stablecoingateways.com/llms.txt"
  openapi: "https://api.stablecoingateways.com/openapi.json"
  mcp: "https://api.stablecoingateways.com/mcp"
  verifier: "https://github.com/brentdubose17-ops/verify-pjr"
---

# Verify before you pay

Use this skill when an agent is about to send money or stablecoins to a company, merchant, vendor or crypto wallet and wants sourced facts about that counterparty first, plus a receipt it can prove later.

It calls **Stablecoin Gateways** (`https://api.stablecoingateways.com`), a pay-per-call data API for agents. Every paid answer is **evidence only**: what named public sources showed, when, and with what limits. It has no score, rating, verdict or recommendation, and it is not a compliance, KYB or AML determination.

Base URL: `https://api.stablecoingateways.com`

## When to use it

- Before paying an unfamiliar business, merchant, domain or wallet, when the principal has authorized spending on that payment.
- When building an agent payment or checkout flow and you want a counterparty check plus a verifiable record of what was checked.
- When you need to show later *what was checked, from which source, and when* (signed receipt, provenance block, Merkle inclusion proof).
- Do **not** use it to screen private individuals (the data covers entities, vessels, aircraft and wallet addresses, not people), to profile anyone, or as the only basis for a legal or compliance decision.

## 1. Pick the endpoint

Prices are USD per call, read from the live catalog on 2026-12-18. Always re-read the price from the 402 response.

| Need | Call | Price |
|---|---|---|
| Is this crypto wallet on the OFAC lists (exact match, program and entry ID) | `GET /v1/sanctions/address?address=` | 0.002 |
| Is a company, vessel, aircraft or wallet name on the OFAC, EU or UK lists (`lists=` picks lists; UN designations are flagged as carried in the EU and UK lists). Match `score` is name similarity, not risk | `GET /v1/sanctions/screen?name=` (or `imo=`, `address=`, `min_score=`, `lists=`) | 0.005 |
| A merchant you will pay, by domain: domain age and registrar, DNS and email-auth, OFAC name screen, LEI and SEC matches | `GET /v1/merchant-check?domain=` (optional `name`, `ticker`, `lei`, `country`) | 0.01 |
| One-call bundle for a business: OFAC/EU/UK name screen, SAM.gov federal exclusions (firms), OFAC wallet match, LEI match, domain facts, EU VAT **format** check | `GET /v1/counterparty-check?name=&domain=&lei=&vat=&country=&address=&uei=` (all optional) | 0.01 |
| Legal Entity Identifier by code or name, with parents | `GET /v1/lei?lei=` or `?name=` | 0.002 |
| Domain age, registrar, expiry, DNS, SPF/DMARC/DKIM | `GET /v1/whois?domain=` (alias `/v1/domain-facts`) | 0.003 |
| US public company financials and filings (SEC EDGAR) | `GET /v1/sec/company-facts?ticker=` or `?cik=` | 0.003 |
| US product recalls (CPSC, FDA) | `GET /v1/recalls?q=` | 0.002 |
| ECB reference FX rates / currency conversion | `GET /v1/fx/rates`, `GET /v1/fx/convert` | 0.001 |
| US Treasury yields, BLS CPI, unemployment, payrolls | `GET /v1/us/rates-macro` | 0.002 |
| Business days and public holidays (250 countries) | `GET /v1/business-days` | 0.001 |
| Public web page to Markdown (respects robots.txt) | `GET /v1/page-to-markdown?url=` | 0.002 |

That is 14 paid endpoints. Start with `/v1/sanctions/address` for a wallet, or `/v1/sanctions/screen` for a name. Add LEI, SEC, merchant or domain facts as needed. `/v1/counterparty-check` is an optional bundle.

## 2. Pay with x402 (no account, no API key)

1. Send the `GET`. Without payment the API answers **HTTP 402**. The x402 v2 offer is in the `PAYMENT-REQUIRED` response header (base64 JSON) and in the JSON body: `accepts` lists each network, asset, amount and `payTo`. An unpaid request with **no query parameters** returns the price quote only.
2. Mainnet offers (read from a live 402 on 2026-12-18):
   - **USDC on Base**: `eip155:8453`, asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, amount in 6-decimal units.
   - **XRP on the XRP Ledger**: `xrpl:0`, asset `XRP`, amount in drops. Pegged to the USD price with a live quote plus a 3% margin, shown in `extensions.xrp_quote`.
   - **RLUSD on the XRP Ledger**: `xrpl:0`, asset `524C555344000000000000000000000000000000`, issuer in `extra.issuer`.
   - `/v1/lei` also offers USDC on Incentiv (`eip155:24101`).
   - Testnets (Base Sepolia `eip155:84532`, XRPL testnet `xrpl:1`) appear in the 402 body for testing. Never send real funds to them.
   - **Solana is not offered.**
3. Pay with any x402 v2 client and retry the same request with the payment header (`PAYMENT-SIGNATURE`).
4. Charging rules: the answer is produced and validated **before** payment settles. Bad parameters return **400** before any payment is requested. If a dataset is past its freshness limit, the endpoint returns **503 before any payment is requested** instead of serving stale data; respect `Retry-After` and retry later. The EU and UK lists are checked separately on 48-hour windows: `lists=ofac` and `/v1/sanctions/address` need neither; `lists=eu` needs the EU list; `lists=uk` needs the UK list; a default screen needs both.
5. A paid 200 is `{ "data": ..., "receipt": ... }`. The receipt is Ed25519-signed and appended to a public hash-chained, Merkle-logged receipt log.

**Spending rules for the agent:** pay only from funds and a budget your principal authorized for this purpose; never pay more than the 402 quotes; do not loop paid retries; keep the receipt with the decision record.

**MCP alternative:** remote MCP server at `https://api.stablecoingateways.com/mcp` (Streamable HTTP). Each endpoint is a tool. Paid tools use the x402 MCP transport: an unpaid call returns a payment-required error (`isError: true`); retry with `params._meta["x402/payment"]`. Free tools: `catalog`, `health`, `verify_receipt`.

## 3. Read the answer as evidence

1. Read `data.provenance` (schema `sg-provenance/1`). Each fact gives the named source, `source_url`, `retrieved_at`, the source's own as-of date where it has one, and `limits`.
2. Report facts with their sources. Keep your own inferences separate and label them as inference.
3. Do not rewrite a result as "safe", "low risk" or a pass/fail label. No match is not proof of absence: names match by similarity, individuals are not screened, and public sources can be wrong or stale.
4. Sections are independent. Nothing shows that the name, domain, LEI, VAT number and wallet belong to the same party (`name_links` says so). Confirm identity separately.
5. Confirm any match at the official source (OFAC: https://sanctionssearch.ofac.treas.gov) before acting on it.
6. If something matched, stop and hand the decision, with sources, to a human.

## 4. Verify the receipt and its PJR

Free routes, no payment:

| Route | What it returns |
|---|---|
| `POST /v1/verify-receipt` | Send the `receipt` object (or `{ "receipt": ... }`). Returns `valid`, `signature_valid`, `in_log`, `log_entry`, the PJR v0.1 record (`pjr`, buyer profile), its `inclusion` proof, `pjr_schema`, and `current_terms`. |
| `GET /v1/log/sth` | Latest signed tree head (`sg-sth/1`: RFC 9162 Merkle root plus hash-chain head). The body wraps it as `{ sth, tree_size, chain_seq, tree_lag }`. Add `?tree_size=N` for the head at size N. The signed head is refreshed at most hourly, so it can trail the log. |
| `GET /v1/log/proof/inclusion?record_id=<hex64>&tree_size=N` | Inclusion proof for a record (hashes only). Use a `tree_size` that matches the signed head you check against. |
| `GET /v1/log/proof/consistency?first=M&second=N` | Proof that the log at size M is a prefix of the log at size N (nothing rewritten). |
| `GET /v1/sanctions/snapshot` | Signed manifest of the OFAC dataset version loaded (sha256, record counts, list publish dates), signed with the receipt key. |
| `GET /v1/log/witness` | Latest signed tree head anchored with OpenTimestamps (hash-only proof, Bitcoin calendars). Check the OpenTimestamps proof with an OpenTimestamps client. |
| `GET /schemas/pjr-v0.1.schema.json` | PJR v0.1 JSON Schema. |
| `GET /.well-known/receipt-key` | Receipt public key and key id (`rcpt-ed25519-2026-10-a`). |

Receipts carry a signed `evidence` object: service version, data timestamp, validation checks, terms version and hash, and `provenance_hash`. Recompute `provenance_hash` as the SHA-256 of `data.provenance` as canonical JSON (keys sorted at every level, no whitespace).

**Offline verification with verify-pjr** (MIT, zero dependencies, never calls the network): https://github.com/brentdubose17-ops/verify-pjr (tag `v0.1.0`; not on npm yet).

```bash
git clone --branch v0.1.0 https://github.com/brentdubose17-ops/verify-pjr && cd verify-pjr
npm test                                                   # offline test suite
node bin/verify-pjr.js sth sth.json                        # signed tree head (wrapper is unwrapped)
node bin/verify-pjr.js record pjr-buyer.json               # PJR record incl. receipt signature
node bin/verify-pjr.js inclusion pjr-buyer.json --proof p.json --sth sth.json
node bin/verify-pjr.js consistency --old a.json --new b.json --proof c.json
```

```js
import { keyMap, verifyReceipt } from "./verify-pjr/src/index.js";
import { readFileSync } from "node:fs";
const keys = keyMap(JSON.parse(readFileSync("verify-pjr/keys/pinned-keys.json", "utf8")));
const receipt = JSON.parse(readFileSync("my-receipt.json", "utf8")); // the "receipt" object from a paid response
console.log(verifyReceipt(receipt, keys)); // { signature: "valid", record_id: "<hex64>" }
```

A passing verification shows the service signed this exact record and that it sits at a fixed position in an append-only log. It says nothing about whether the data was correct or complete, and it is not a legal or regulatory determination.

## 5. Other free routes

`/v1/catalog`, `/v1/data-status` (dataset freshness), `/status`, `/openapi.json`, `/llms.txt`, `/.well-known/x402`, `/v1/log/head`, `/v1/log/audit`, `/v1/free/fx-latest`, `/v1/free/business-day`.

## Limits

- Entities, vessels, aircraft and wallet addresses only. Private individuals are not screened by name; SAM.gov data is firms only.
- Sanctions sources: OFAC SDN and Consolidated, EU consolidated financial sanctions, UK Sanctions List. Refreshed daily; each fact shows the list date and load time.
- The EU VAT check is a format check, not a registry lookup.
- Match `score` values are name similarity from 0 to 1, not probabilities or risk.
- Some result lists are capped; each fact's `limits` say so.
- Live status: `/status`.

## Terms

Terms of use: https://stablecoingateways.com/terms/ . Privacy: https://stablecoingateways.com/privacy/ . Before relying on this skill, re-read `/llms.txt`, `/openapi.json` and a 402 response for current prices, networks and terms.

## Not advice

This service and this skill provide factual data lookups with sources. They are not legal, financial, tax or compliance advice, not a KYB or AML determination, and not a recommendation to pay or not pay anyone. You and your principal remain responsible for the decision.

## Contact

hello@stablecoingateways.com
