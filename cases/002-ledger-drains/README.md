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

## If you use a Ledger

- Update the affected app **and** move your funds to a brand-new address.
- This bug does not expose your seed phrase. Never type your seed phrase anywhere.
- DMs offering to "recover" your coins are scams.
