# EveBrief Risk Oracle (ERO)

**On-chain rug-pull and risk checks for AI agents.** Send a token address (Ethereum, Base, BNB Chain, Optimism, Arbitrum, Polygon or Solana) or an EVM wallet and get back a structured risk verdict with on-chain evidence. You pay from $0.004 per check via [x402](https://x402.org): no account, no API key.

[Agent card](https://oracle.evebrief.org/.well-known/agent-card.json) · [Methodology](https://oracle.evebrief.org/.well-known/methodology.json) · [Live demo](https://oracle.evebrief.org/demo/) · [Website](https://evebrief.org) · [X](https://x.com/EveBrief_ERO)

---

## What ERO finds

- **Rug pulls proven on-chain.** Liquidity was pulled and went to the deployer side. The verdict includes the buyers' loss and links to the transactions on the block explorer.
- **Rug-factory networks:** collection hubs that bundle many attempts, pump bots, rotation wallets.
- **Linked wallets:** deployers, funding sources, beneficiaries, intermediaries. These are reasoned hints, not verdicts.
- **Fakes and copycats** of known tokens.
- **Live contract red flags** with `deep=true`: the owner can mint, pause, blacklist, change fees or limits, or upgrade the code.

Verdicts are `none` · `low` · `high` · `critical`. A `critical` verdict requires on-chain proof. `none` means there is no record. It does not mean the address is safe.

**Rug confirmation** (a money balance must show the buyers' loss):
- **EVM:** Base, Ethereum, BSC, Optimism, Arbitrum, Polygon (Uniswap V2/V3/V4, Aerodrome, Slipstream, PancakeSwap, SushiSwap, Biswap, Velodrome, Camelot, QuickSwap)
- **Solana:** Pump.fun, PumpSwap, Raydium, Meteora, Orca

**Flagged only:** BSC pools on PancakeSwap Infinity and Uniswap V4

## Try it free

```bash
# Free preview: does ERO have an on-chain proven record for this address?
curl "https://oracle.evebrief.org/v1/preview?address=0x0FB30397F744F9121C4902CBAed078AFAd9B8888"
```

```bash
# Full showcase answer for a confirmed rug token (demo addresses only, no payment)
curl "https://oracle.evebrief.org/demo/?address=0xce032bb804a28aa37947d6f00c158e7a2cfaeef3&chain=base"
```

An excerpt of the demo answer:

```json
{
  "risk": "critical",
  "labels": ["rug-token"],
  "reasons": ["Address is a token recorded in the rug feed 'BINU / WETH': Confirmed liquidity pull: 2.8988 WETH (2026-09-22T17:51:01+00:00)."],
  "findings": {
    "confirmed": [{
      "kind": "liquidity_pull_to_deployer",
      "basis": "on-chain",
      "amount": { "value": 2.8988, "unit": "WETH" },
      "tx_urls": ["https://basescan.org/tx/0x34a073c3384bdb22353dcb259d73769180249bce4ab85551e1156ec9f28af5fb"]
    }]
  }
}
```

## Paid checks via x402

Single checks (`rug_pull`, `rug_factory`, `copycat`, `copycat_factory`, `contract`) cost $0.004, the classic full check $0.005, the full package $0.017. Single checks and the package use `https://oracle.evebrief.org/v1/{xrpl|base|solana}/check/{check}`; the classic check uses the endpoints below.

| Pay with | Endpoint |
|---|---|
| RLUSD on XRPL | `GET` or `POST https://oracle.evebrief.org/v1/xrpl/check` |
| USDC on Base | `POST https://oracle.evebrief.org/v1/base/check` |
| USDC or USDT on Solana | `POST https://oracle.evebrief.org/v1/solana/check` (the facilitator pays the network fee) |

Request body: `{"address": "0x…", "chain": "base", "deep": false}`. The `chain` field is optional; supported values are `eth`, `base`, `bsc`, `arb`, `op`, `polygon` and `solana`.

The first request returns `HTTP 402` with the payment terms. Your x402 client pays and repeats the request.

## For agents

- **A2A:** JSON-RPC `message/send` at `https://oracle.evebrief.org/`
- **MCP** (Streamable HTTP): `https://oracle.evebrief.org/mcp`
  - `check_address`: paid via x402
  - `preview_address` and `get_methodology`: free

```json
{ "mcpServers": { "evebrief-risk-oracle": { "url": "https://oracle.evebrief.org/mcp" } } }
```

---

*ERO reports on-chain facts and reasoned hints. It is not financial advice.*
