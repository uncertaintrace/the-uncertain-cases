# Case #001: Hylo exploit

**Status:** open · **Hack date:** Dec 11, 2026, 22:16 UTC · **Loss:** ~9.86M hyUSD from Hylo's Earn Pool (Solana)

📄 **[Full report (PDF)](Case-001-Hylo-Exploit.pdf)**

![Money map](images/report-2-money-map.png)

## Key findings

- **Solana attack wallet:** `7FLVBYpdyw8oXjzRSjAGKwfzumE5GjY6y9WM5xqMFoXE`. It sent 13 successful transactions between 22:16:29 and 22:16:41 UTC, each using a Kamino flash loan and Hylo's exchange program.
- **Ethereum wallet:** `0x076e8513e62c7779f0d6a97b59e6ae10d418b4a3`. It paid for the attack (~$875,654 bridged to Solana via Relay) and received the profit (4,169 ETH).
- **The link between them:** Relay request ID `0xaebc698b7ad0dbc8b9cf4a80e6a85ad5caae28365e3ca3d21c204a16402368be` appears in the Ethereum deposit calldata and in the memo of the Solana transfer that first funded the attack wallet.
- **Attacker's on-chain memo** (22:57:19 UTC): `"gg no re see you on x.com"`

## Where the funds are (as of Dec 12, 2026, ~14:30 UTC)

| Wallet | Holds |
|---|---|
| `0x076e8513e62c7779f0d6a97b59e6ae10d418b4a3` | 2,741 ETH + 67,220 DAI |
| `0x22280A2c4E20d3C70b934Dc37f38E5359cB2e138` | ~1,860,449 sUSDS |

⚠️ Look-alike scam addresses are spamming these wallets. Check every character before you copy an address.
