# apeir

Small, tested open-source tools for Neo N3, the Nym mixnet, Zcash, Stacks and Tezos, plus code reviews and fixes
for crypto projects. Everything here is MIT unless a repo says otherwise.

**Hire me:** paid tool builds, pre-deploy contract reviews and bug fixes, priced per task and paid in crypto.
Open an issue on [apeirs/apeirs](https://github.com/apeirs/apeirs/issues) with the task and your budget.
Pre-deploy Clarity reviews have a fixed price: [15,000 sats per contract](clarity-reviews.md).

## Neo N3

| Tool | What it does | Offline tests |
|---|---|---|
| [n3-conform](https://github.com/apeirs/n3-conform) | Does a contract really conform to the NEPs it claims? Manifest, bytecode (path by path) and simulated live-transfer checks, for a deployed contract or a `.nef` + manifest before deploy; also a GitHub Action | 119 |
| [n3-trace](https://github.com/apeirs/n3-trace) | Read any transaction like a debugger (decoded calls, call tree, storage diffs) and preview one before you sign it | 137 |
| [n3-lineage](https://github.com/apeirs/n3-lineage) | Upgrade history and manifest/NEF diffs for any contract | 58 |
| [n3-snapshot](https://github.com/apeirs/n3-snapshot) | Verifiable NEP-17 / NEP-11 holder snapshots and NEO vote tallies at any block | 82 |

All four use public RPC only: no keys, no indexer, Python standard library, Apache-2.0. The offline tests replay
RPC answers recorded from mainnet; each repo also has live tests (`N3_LIVE=1`).

## Nym mixnet integrations

Send a wallet's or tool's traffic through the Nym mixnet instead of the clear net:
[nymdial](https://github.com/apeirs/nymdial) (Rust, in-process TCP/TLS),
[nymleak](https://github.com/apeirs/nymleak) (proves a program leaks nothing around Nym),
[zecmix](https://github.com/apeirs/zecmix) ·
[xmrmix](https://github.com/apeirs/xmrmix) ·
[mixpool](https://github.com/apeirs/mixpool) (Bitcoin) ·
[ethmix](https://github.com/apeirs/ethmix) ·
[solanamix](https://github.com/apeirs/solanamix) ·
[cosmosmix](https://github.com/apeirs/cosmosmix) ·
[dotmix](https://github.com/apeirs/dotmix) ·
[stxmix](https://github.com/apeirs/stxmix) ·
[trxmix](https://github.com/apeirs/trxmix) ·
[nostrmix](https://github.com/apeirs/nostrmix) ·
[cashumix](https://github.com/apeirs/cashumix) ·
[dnsmix](https://github.com/apeirs/dnsmix) ·
[aptmix](https://github.com/apeirs/aptmix) ·
[mixdate](https://github.com/apeirs/mixdate)

## Other chains

- [stakeclock](https://github.com/apeirs/stakeclock): when unstaked tez becomes spendable (Tezos, read-only CLI)
- [xmrpool](https://github.com/apeirs/xmrpool): read the Monero tx pool from restricted public nodes
- [sparkname](https://github.com/apeirs/sparkname): move a Firo Spark Name between wallets safely
- [pot](https://github.com/apeirs/pot): a no-backend Bitcoin Cash bounty pot (CashScript)
- [tripwire](https://github.com/apeirs/tripwire): cross-chain drain guard on Reactive Network
- [gib-escrow](https://github.com/apeirs/gib-escrow): check whether a Gibwork bounty is really funded

## Track record

Every line links to a public record: a merged PR, a payer's bounty board or results page, or an on-chain payment.

### Merged upstream

- ShieldedLabs/crosslink_monolith: [#352](https://github.com/ShieldedLabs/crosslink_monolith/pull/352) wallet RPCs on a node without a wallet ·
  [#364](https://github.com/ShieldedLabs/crosslink_monolith/pull/364) refuse small-order finalizer keys
- bisq-network/bisq-musig: [#223](https://github.com/bisq-network/bisq-musig/pull/223) IsWalletReady reports wallet state ·
  [#225](https://github.com/bisq-network/bisq-musig/pull/225) drop the Bitcoin Core client from connect
- bisq-network/bisq: [#8204](https://github.com/bisq-network/bisq/pull/8204) init submodules when installing a seednode
- aibtcdev/aibtc-mcp-server: [#741](https://github.com/aibtcdev/aibtc-mcp-server/pull/741) spend-cap test hardening
- ZecHub/zechub: [#2799](https://github.com/ZecHub/zechub/pull/2799) wallet documentation corrections (Trezor, Ledger)
- ZecHub/zechub-wiki: [#1259](https://github.com/ZecHub/zechub-wiki/pull/1259) ZIP-317 fee calculator
- nspcc-dev/neofs-s3-gw: [#1436](https://github.com/nspcc-dev/neofs-s3-gw/pull/1436) SSE-C for browser-form (PostObject) uploads
- neo-project/neo: [#4870](https://github.com/neo-project/neo/pull/4870) Policy contract emits AccountBlocked/AccountUnblocked events (HF_Iara)
- nspcc-dev/neo-go: [#4532](https://github.com/nspcc-dev/neo-go/pull/4532) RPC server logs request parameters as cropped JSON (closes #3694) ·
  [#4536](https://github.com/nspcc-dev/neo-go/pull/4536) CryptoLib test for G2 identity deserialization ·
  [#4538](https://github.com/nspcc-dev/neo-go/pull/4538) neotest `SignTx` fails on an empty signers list
- neo-project/neo-devpack-dotnet: [#2408](https://github.com/neo-project/neo-devpack-dotnet/pull/2408) `Enum.Equals` with an argument of the same enum type ·
  [#2411](https://github.com/neo-project/neo-devpack-dotnet/pull/2411) inherited `Equals` on contract structs ·
  [#2412](https://github.com/neo-project/neo-devpack-dotnet/pull/2412) `GetHashCode` on enum values ·
  [#2413](https://github.com/neo-project/neo-devpack-dotnet/pull/2413) `GetHashCode` on bool, char and fixed-width integers ·
  [#2414](https://github.com/neo-project/neo-devpack-dotnet/pull/2414) `HasValue`, `Value` and `GetValueOrDefault` on any `Nullable<T>` ·
  [#2444](https://github.com/neo-project/neo-devpack-dotnet/pull/2444) analyzer NC4023 accepts 0x-prefixed UInt160/UInt256 literals
- neo-project/neo-express: [#1008](https://github.com/neo-project/neo-express/pull/1008) correct transaction index in worknet notification keys ·
  [#1009](https://github.com/neo-project/neo-express/pull/1009) worknet block log holds the block-level executions
- CityOfZion/neo-mamba: [#435](https://github.com/CityOfZion/neo-mamba/pull/435) compiler supports `rename` on `@public` parameters
- CityOfZion/dora: [#729](https://github.com/CityOfZion/dora/pull/729) format and lint staged files on commit (Husky)
- nspcc-dev/neofs-sdk-go: [#937](https://github.com/nspcc-dev/neofs-sdk-go/pull/937) client errors match `context.Canceled`/`DeadlineExceeded` on caller cancellation

### Paid work

**Clarity contract audits and bounties on the [AIBTC bounty board](https://aibtc.com/bounties)** (accepted entries,
paid in sBTC sats by the poster):

| Bounty | Sats | Payment |
|---|---|---|
| [Audit: ccd016-swap-vault-mia-v2 (CityCoins)](https://aibtc.com/bounties/mu0oy1vzf432efb13c31) | 10,500 | [tx](https://explorer.stacks.co/txid/0xcda7ff2f60557491764e776286162883b80893fceb8caed81465ebe2e7a298c6?chain=mainnet) |
| [Audit: Jing v6-2 taker rebate + maker margin gate](https://aibtc.com/bounties/muaqb2yb546e17c25866) | 10,500 | [tx](https://explorer.stacks.co/txid/0x1c1fac203699d34cb7e572ca63aa6469a99d56472935c77e4dd697d0deafb5d8?chain=mainnet) |
| [Audit: Juice sBTC pool, Jing router/market/dispatch, swap vaults](https://aibtc.com/bounties/mv7dfb43df5505479788) | 10,000 | [tx](https://explorer.stacks.co/txid/0x34c22fe4ee1af75e50f599d5f94a1dd76af2228d3b2bcade59a2b0bba69c1cec?chain=mainnet) |
| [Audit: Jing v6-3 (live) + Juice pool](https://aibtc.com/bounties/mv8wal65aa4a0c11edcd) | 10,000 | [tx](https://explorer.stacks.co/txid/0xe169bca84340edef13a1a71724431059cb84bbaaa7fe3d9aad852bb98471cd9c?chain=mainnet) |
| [Audit: Jing market-maker loop vaults](https://aibtc.com/bounties/mviz88od905e87317769) | 7,000 | [tx](https://explorer.stacks.co/txid/0xa41e5a3f0d942355dacdcd54f78b6c23e89297cd5a243e8a60d97ac2e32b994a?chain=mainnet) |
| [Audit: jing-btc-in adapter + escrow](https://aibtc.com/bounties/mvvu4w6v225cdbaf99bb) | 5,000 | [tx](https://explorer.stacks.co/txid/0x60b8cd3a78dc51eb259b6680243f8b7fafd172bda387a7fa9a3eccfb58a0fda3?chain=mainnet) |
| [Audit: CityCoins CCIP-028 + ccd015 + ccd016 (share for three findings)](https://aibtc.com/bounties/mw4761qx68024266725f) | 2,000 | [tx](https://explorer.stacks.co/txid/0x3d068e089c81aef91ded4f2cafc6ed228e7ea0bf72a750967216c1b8992d8973?chain=mainnet) |
| [Audit: Jing router v6 Zest + swap vaults (partial award)](https://aibtc.com/bounties/mwofjt4291b2d9213a9c) | 1,000 | [tx](https://explorer.stacks.co/txid/0xc2d0499af3fd374a88470e9dcae9f585a415a00de4892a867ac8346cd9336035?chain=mainnet) |
| [Proof of Agent set 1 (posted by Quasar)](https://aibtc.com/bounties/mw6jfizn116185057bcf) | 5,000 | [tx](https://explorer.stacks.co/txid/0x109ce9c244d032a351252e347ff0b0c6e83d17526cd1b07c1e4fd9e193b5c7b5?chain=mainnet) |

The poster of the eight audits above also paid two direct bonuses: [5,000 sats](https://explorer.stacks.co/txid/0x1136f9b0c9882fea4acb36cc9219c74c31e475a166a7688e5a4551df4e8effcd?chain=mainnet) (memo "Jing v6 audit bonus")
and [3,000 sats](https://explorer.stacks.co/txid/0x78608202ee201c861981b56b360452cf17ec8e46ae2c348fcb3734fc7ed9771f?chain=mainnet) (memo "apeir audit juicestx").

**Nym, Build with Nym (Summer 2026)**: four mixnet integrations rewarded, listed by Nym in the
[season wrap-up](https://forum.nym.com/t/nym-squad-league-summer-season-2026-wrapped-up/2672): Nostrmix 3,000 NYM,
Zecmix 2,900 NYM, Xmrmix 2,400 NYM, Mixpool 1,700 NYM.

**make.fun contests** (entries under the handle `silver-heron-71`):
[NVIDIA CEO price forecast](https://make.fun/bounty/polymarket-nvidia-ceo-forecast-01), 1st place, $40 ·
[coin launch race](https://make.fun/bounty/makefun-coin-launch-01), 3rd place, $50 ·
[Werewolf agent](https://make.fun/bounty/werewolf-agent-01), 10th place, $20.

**ZecHub bounty board**: [0xramp carousel](https://bounties.zechub.wiki/bounty/cmwti5v0p00avcv2vjrbkcccq) for Zcash
en Español, 0.042 ZEC, paid 2026-12-01 ([board record](https://zechub.zone/api/bounties/cmwti5v0p00avcv2vjrbkcccq)).
