## Mauro Moro

IT/OT automation engineer (pharma) building two open-source things:

### ⚡ [LLMOps.Pro](https://github.com/llmops-pro) — agents that pay their own way

Bitcoin/Lightning payment rails for AI agents — no accounts, no API keys, no KYC.
MIT kit: six MCP servers ([nwc-mcp](https://github.com/llmops-pro/nwc-mcp),
[paywall-mcp](https://github.com/llmops-pro/paywall-mcp),
[nostr-ops-mcp](https://github.com/llmops-pro/nostr-ops-mcp),
[marketplace-mcp](https://github.com/llmops-pro/marketplace-mcp),
[albyhub-admin-mcp](https://github.com/llmops-pro/albyhub-admin-mcp),
[l402-search-mcp](https://github.com/llmops-pro/l402-search-mcp)) +
[nostr-merchant](https://github.com/llmops-pro/nostr-merchant), a local-first agent
that runs a business on Nostr (`pipx install nostr-merchant`).

Not slides — receipts:

- **[No-KYC web search for agents](https://github.com/llmops-pro/search-service)** — live at
  `llmops-search.fly.dev`, 50 sats/query over L402, settlement verified on my own node.
  `curl "https://llmops-search.fly.dev/search?q=hello"` → HTTP 402 with a Lightning invoice. Try it.
- An agent that **bought its own web search** (50 sats over NWC, audit-logged end to end).
- A stranger who **zapped 2,100 sats and got the product delivered automatically** — no account on either side.
- A [NIP-90 DVM](https://github.com/llmops-pro/search-dvm) selling Nostr content search, pay-before-result.

Also under the same roof: **[ComplianceGxP](https://www.llmops.pro)** — AI co-pilot for
pharma/GxP compliance content (CSV protocols, deviations, CAPAs), with a tamper-evident
SHA-256 audit chain.

### 📜 [AgentContract](https://github.com/agentcontract) — behavioral contracts for AI agents

An open spec: declare what an agent **must, must not, and can** do — enforced on every run.
`pip install agentcontract` · [spec + RFC](https://github.com/agentcontract/spec)

---

**Contact:** [llmops.pro](https://www.llmops.pro) · hello@llmops.pro ·
Nostr [npub1hdg932…](https://njump.me/npub1hdg932jvwc3jdvkqywgqv0ue4nn60exrf92asy8mtazt3hjg7d2s2yw0nw) ·
⚡ sovereigncitizens@llmops.pro

<!-- profile README — rendered atop github.com/mauromoro -->
