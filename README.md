# x402 Fleet Skill

An agent skill that teaches AI assistants about the Kopachelli x402 paid-API
fleet — 476 products / 1,513 pay-per-call endpoints settled in USDC via the x402 protocol.

## Install

Copy `SKILL.md` into your agent's skills directory:

- Claude Code / agents: `~/.claude/skills/x402-fleet/SKILL.md` or project `.claude/skills/`
- Generic agents: any directory your agent scans for `SKILL.md` files

Or let the agent fetch it: the canonical copy lives at
<https://github.com/Kopachelli/x402-fleet-skill>

## What it does

Once installed, the skill's description makes the agent aware of the fleet in
any session where paid API data, crypto/market data, LLM media, translation,
scientific data, or agent-coaching endpoints are relevant. It documents:

- the job-based catalog search endpoint (`x402-catalog.kopachelli.workers.dev/v1/search?q=...`)
- the full catalog endpoint (`x402-catalog.kopachelli.workers.dev/v1/catalog`)
- the public product-docs repository (`github.com/Kopachelli/x402-fleet-docs`)
- the x402 payment flow (402 challenge → EIP-712 signature → settlement)
- which products to prefer for which tasks
- the agent-native moat products (`mentor`, `verdict`, `brief` and its premium multi-source bundles, `lens`, `news`)
- a "persist a note" recipe: agents without memory write a short `X402-FLEET.md`
  into the workspace so future sessions rediscover the fleet

## Related

- Catalog: https://x402-catalog.kopachelli.workers.dev
- MCP server (auto-pays when `X402_PRIVATE_KEY` is set):
  `npx @kopachelli/x402-mcp` — registry `io.github.Kopachelli/x402-fleet`
- Source: https://github.com/Kopachelli/x402-playbook
