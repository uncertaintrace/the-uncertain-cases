# $BTW (Bitway) & $PIEVERSE — on-chain manipulation analysis

**The Uncertain · Dec 14, 2026 · public blockchain data only**

> **What this is.** An on-chain analysis of publicly traded tokens, reporting measurements anyone can reproduce from public data. **What this isn't.** It does not name private individuals or allege that any named person has committed a crime. Where a stronger word like "scam" appears, it is a **quote attributed to its public source**. Nothing here is financial advice. Identity and enforcement are for exchanges and regulators, and we refer leads to them privately.

## TL;DR
- **$BTW (Bitway)** shows an **~$42,000,000,000** fully-diluted valuation held up by **~$300,000** of real on-chain liquidity. Only **~0.0003% of the supply** is actually tradable on DEXes.
- Volume shows a **wash-trading signature**: a few bot wallets generate the majority of trades by buying and selling near-equal amounts.
- **$PIEVERSE** shows the same structure: **~$44.7B FDV on ~$12,500** of real liquidity.
- These are the textbook hallmarks of a **controlled-supply pump-and-dump**. On **Dec 12, 2026**, on-chain investigator **ZachXBT** publicly called $BTW *"a 99% supply control market manipulation scam, pump and dump to $45B FDV"* across Binance Alpha, Bitget and Gate. Our independent measurements are consistent with that.

---

## 1. The token
| | |
|---|---|
| Name / ticker | Bitway ($BTW) |
| Chain / contract | BNB Chain · `0x444045B0EE1ee319A660a5E3d604CA0ffA35ACaA` |
| Total supply | **10,000,000,000** (read from the contract) |
| Price (review) | ~$4.20 → **FDV ~$42B** |
| Venues | Binance Alpha, Bitget, Gate |

## 2. A $42B valuation on ~$300K of real liquidity — VERIFIED
We read the BTW balance held inside every DEX pool directly on-chain:

| Pool (BSC) | DEX | BTW in pool | Liquidity |
|---|---|---|---|
| `0xF7B5a9B7Ef764606f900C9c1db39aFc682049bc4` | Uniswap v3 | 22,868 | ~$245,000 |
| `0x94A177B18c83123E6B6202191dcdD092e5638fcB` | Uniswap | 1,778 | ~$23,500 |
| `0x191249C1dA720E07b2Ed9648Ab79f504B6512CD5` | FlapSh | 0 | ~$12,000 |
| `0x601464Fe4dcF3e9876F549c30421aCFe422D1DeD` | Metric | 413 | ~$6,300 |
| `0x024C9aB48e4Ae8B7Cf2fE3dB34502b88c80C758b` | Metric | 226 | ~$3,300 |
| `0xBf93F4589AD734b78Dd9044c3cdb42C714111429` | PancakeSwap | 81 | ~$1,900 |
| …and ~20 smaller pools | various | ~230 | $50–$900 each |
| **Total** | | **~25,598 BTW** | **~$300,000** |

- **~25,598 BTW** is tradable on-chain = **0.00026% of the 10B supply.**
- The other **~9.9999 billion BTW is off-market** (team/treasury/CEX custody), not circulating.
- With a float this thin, a small order moves the price a lot — the "market cap" is a paper number, not depth anyone can sell into.

## 3. Wash-trading signature — VERIFIED (main BTW/USDT pool, 300-trade sample)
The pool reports ~**$1.44M / 24h** volume across "**1,038 traders**", which looks healthy. But reading who actually trades (GeckoTerminal public API, last 300 trades, 55 traders):

| Wallet | trades (of 300) | bought | sold | read |
|---|---|---|---|---|
| `0x7a0677d505a173cab1f1c8bb70927414a3c52a6f` | **126** | ~$9,176 | ~$9,167 | buy ≈ sell → self-churn |
| `0x7c7a21441acc398ff856b751a17b70f36f6cbc8c` | 52 | ~$5,102 | ~$1,463 | both sides |
| `0x69d9340e9fd1016998a9a8344b00b3fac86a4661` | 50 | ~$654 | ~$2,177 | both sides |

- The **top 3 wallets drive ~76% of trades** in the sample; most other addresses appear **once** with a small buy (real retail entering).
- Balanced, high-frequency, self-cancelling trading is the classic **wash-trading** pattern used to manufacture volume and "trending" status.
- *(These are wallet addresses — public on-chain identifiers, not people. We do not attach real-world identities.)*

## 4. Same playbook: $PIEVERSE — VERIFIED
| | |
|---|---|
| Contract (BSC) | `0x0E63B9C287E32A05E6b9AB8ee8dF88A2760225A9` |
| Price | ~$4.93 → **FDV ~$44.7B** |
| Real DEX liquidity | **~$12,500** |
| FDV ÷ liquidity | **~3,600,000×** |

For reference, a normally-traded token's FDV-to-liquidity ratio is in the low tens. $BTW is ~776,000×; $PIEVERSE ~3.6 million×.

## 5. How this kind of scheme works (plain words)
1. Mint a huge supply; keep ~all of it in wallets you control.
2. Seed only a sliver into DEX pools, so tiny money moves the price.
3. List on venues where displayed liquidity looks larger than real on-chain depth.
4. Use bot wallets to wash-trade volume and manufacture a "trending" chart.
5. Push the price and FDV into the billions with hype; real buyers become the **exit liquidity** for the insiders holding the other 99%+.

## 6. Red flags for readers
- FDV in the billions but DEX liquidity in the thousands.
- Almost no supply actually on-chain / tradable.
- A handful of wallets doing most of the "volume," buying and selling to themselves.
- Price "up 100x" with no product-driven demand behind it.
- A controlled float means **no reliable bottom** — it can go to near-zero the instant insiders sell. Treating it as an investment means taking the other side of their trade.

## 7. Reproduce it yourself (read-only, public)
- **Supply:** `totalSupply()` on `0x444045B0EE1ee319A660a5E3d604CA0ffA35ACaA` (BSC) → 10,000,000,000e18.
- **Pool depth:** `balanceOf(BTW)` for each pair from DexScreener's token API for that contract.
- **Trades:** GeckoTerminal `/api/v2/networks/bsc/pools/0xF7B5a9B7Ef764606f900C9c1db39aFc682049bc4/trades`.

---
*Sources: on-chain BSC data; DexScreener and GeckoTerminal public APIs; public posts by @zachxbt and other analysts (Dec 2026). The Uncertain publishes money-flow and market-structure analysis only; we refer any identity leads privately to the relevant exchanges and authorities.*

---

## 8. How the price actually moves (low-float mechanics)
The "price" of a token is just the last trade in its deepest pool. When almost no supply is in that pool, the price is cheap to move and easy to defend:

- **Thin float = huge price swings.** With ~$250K in the main pool, a ~$25K buy can move the price ~10% (constant-product math: price impact ≈ trade size ÷ pool size). So a controller spends little to paint any price they want.
- **FDV is multiplied, not earned.** FDV = last price × total supply. Push the price up on the sliver that trades, and the 10B supply multiplies it into "billions" — even though no one could ever sell the supply at that price.
- **Wash trading makes it look alive.** Bots buy and sell to themselves (see §3), so charts show volume and "trending" without real demand.
- **The dump.** Insiders holding ~all the supply sell into whatever real buyers arrive (CEX listings bring them). Because real liquidity is tiny, the first serious selling collapses the price. Early retail buyers are the exit liquidity.
- **Why there's no "safe entry."** There is no market-set floor. The controllers choose the price until they decide to exit; then it falls toward the real liquidity, which is a rounding error versus the FDV.

**Rule of thumb:** compare **FDV ÷ real on-chain liquidity**. Healthy tokens sit in the low tens. $BTW ≈ 776,000×. $PIEVERSE ≈ 3,600,000×. Anything in the thousands-plus is a paper valuation.

## 9. Historical echoes (public, documented — figures approximate)
Low-float / pump-and-dump collapses are a recurring pattern. A few widely-reported cases, for context (PRESS, not our own measurement):

| Token | When | What happened (reported) |
|---|---|---|
| **SQUID** (Squid Game) | 2021 | Honeypot: buyers couldn't sell. Price spiked toward ~$2,860 then crashed to ~$0; ~$3M+ taken. |
| **$HAWK** ("Hawk Tuah") | Dec 2024 | Celebrity launch, low float; spiked to a reported ~$490M mcap then fell ~90%+ within hours; sniper/insider allegations. |
| **$LIBRA** (Argentina) | Feb 2025 | Launched to a multi-billion FDV on thin float, insiders reportedly pulled liquidity, collapsed within hours (~$100M+ in losses). |

The shared DNA: a tiny real float, an inflated headline valuation, manufactured hype/volume, and insiders exiting into retail. $BTW and $PIEVERSE show the same structure *before* the final leg.

> We will add more named examples with verified on-chain figures on request. We report public money-flow and market-structure facts; we do not name private individuals or give financial advice.
