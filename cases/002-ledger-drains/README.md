# Case #002: Ledger signing-flaw drains (Bitcoin + Kaspa)

**Status:** open · **Dates:** Dec 11–12, 2026 · **Chains:** Bitcoin (Taproot), Kaspa

📄 **[Full report (PDF)](Case-002-Ledger-Drains.pdf)**

Older versions of some Ledger apps produced slightly biased signature nonces. After many signatures from one address, its private key can be calculated. Ledger confirmed the flaw on Dec 11, 2026.

## Kaspa: ~$36.6M moved into a claimed "rescue" vault

![Kaspa money map](images/kaspa-map.png)

- 1,592,982,993 KAS from 72 addresses went into collector `kaspa:qze4ntamjhpsy4lw7esu0yja63g2dcq97sr8dkzf7fezld9lyuuu6uqr2347p` on Dec 12. Each address got an on-chain note from "unlost.money" saying the funds were moved to "temporary safekeeping".
- At 07:57:47 UTC, 1,591,075,403 KAS moved to vault `kaspa:qr760ctc2ygmpart0lae90v9hwhzu0klf7dp9x4tgp78mvd89k4c2gsxlf5fj` (tx `4e0176fbbbbd8abeaea40cc138a76800934ecdceaea4e75f777d115f4bd2aa1f`). As of Dec 12 it has not moved.
- Whether this is a rescue depends on the coins going back to their owners. We are watching the vault.

## Bitcoin: NFT drainer network

![Bitcoin money map](images/bitcoin-map.png)

- 11 drainer wallets, verified on-chain, swept **38,933 outputs from 378 victim Taproot addresses**. Most were small outputs carrying Ordinals inscriptions and Runes.
- Drainer 01 `bc1q39j5v0x0v3cw9ffwur96y0q2zszu56wzlwzg57` funded selling wallet `bc1ppq6mtdmv88mkce5k6f284sqf62e80hjfllnzkfxcdxj6zszp03cqg7zev9` (tx `901b3667b02b399bde85a760920eeffbe7e06ba5cfbc17bb966a4af3c169781e`). In about 7 hours, that wallet made 119 marketplace trades with 105 counterparties.
- The selling wallet then sent **0.35 BTC back to drainer 01** (tx `aa73b4e54707c20e42e4f29ad41cc25ad79b851205b3a4dce1081bb262e7cf5f`), so both wallets are run by the same operator.

![Proof](images/proof.png)

## Update: Dec 14, 2026

**Drainer 01 cashed out to an exchange.** On Dec 13, drainer 01 sent **0.51245 BTC** (tx `2a5248eb31433e408d31c95c000ce05decae55c05d27a7719f90c2eb61be8a5c`) through a chain of 5 one-time addresses in about 90 minutes. It landed at `1GS1J6AdueCgr3wBit8Y5V1bj8xNMEE6d9` (tx `6567f7b5cde1336c29054ded8e05cbcbc17f02fec8451b2996749475f41547a9`), which was then swept into a large exchange wallet. WalletExplorer clusters both addresses as **Huobi/HTX**, so this looks like an **HTX deposit address** (inferred).

**Drainer 02 is still selling.** 169 more marketplace trades. Its sale money (`bc1p20exmjwdm3ts8x53gcws6qpn7ttk99nrcg87mzt7yjnw9cxd03vsn20huu`) sent 0.5 BTC and 0.06 BTC to two unlabeled services, and 0.399 BTC to `bc1qeh6gdsq08l2lq554lq76dxzzctkuagmc68n6zj` (unspent).

**The "rescue" has returned nothing to owners yet.** unlost.money's Kaspa vault still holds 1,591,076,409 KAS. Its Bitcoin custody `bc1q73epnz7qwq644v6vpk47u46dpwke7l24fexu70` holds 1.106 BTC swept from ~31 Taproot wallets on Dec 11. Neither has any outgoing transactions. They say verification is in progress.

**First return, from a mining pool.** The attacker spent many inscriptions as miner fees. The coinbase of block 979702 sent 0.034913 BTC to unlost.money's custody (tx `826b87067ddd9df230482a7bd5cd684346b921a7df8772e359570cca4d41a897`), reported as SpiderPool returning 670 inscriptions.

**Unexplained.** Drainer 02 sent 21 inscriptions to unlost.money's custody in a tx tagged "SATFLOW" (tx `6678e6e4c5fa7f0ac38b6c2c7b875e128ddb050a54174db7f78ea225cfa80a16`).

**How much plain BTC was taken?** The 11 drainers took **0.3765 BTC** of plain bitcoin directly; the rest of the value is NFTs, runes and sale proceeds. Larger public estimates (~11.5 BTC) probably measure something different. We could not find addresses for them.

## If you use a Ledger

- Update the affected app **and** move your funds to a brand-new address.
- This bug does not expose your seed phrase. Never type your seed phrase anywhere.
- DMs offering to "recover" your coins are scams.
