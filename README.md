# apeir

Small, tested open-source tools for Neo N3, the Nym mixnet, Zcash, Stacks and Tezos, plus code reviews and fixes
for crypto projects. Everything here is MIT unless a repo says otherwise.

**Hire me:** paid tool builds, pre-deploy contract reviews and bug fixes, priced per task and paid in crypto.
Open an issue on [apeirs/apeirs](https://github.com/apeirs/apeirs/issues) with the task and your budget.
Pre-deploy Clarity reviews have a fixed price: [15,000 sats per contract](clarity-reviews.md).

## Neo N3

| Tool | What it does |
|---|---|
| [n3-conform](https://github.com/apeirs/n3-conform) | Does a contract really conform to the NEPs it claims? Manifest, bytecode (path by path) and simulated live-transfer checks, for a deployed contract or a `.nef` + manifest before deploy; also a GitHub Action |
| [n3-trace](https://github.com/apeirs/n3-trace) | Read any transaction like a debugger (decoded calls, call tree, storage diffs) and preview one before you sign it |
| [n3-lineage](https://github.com/apeirs/n3-lineage) | Upgrade history and manifest/NEF diffs for any contract |
| [n3-snapshot](https://github.com/apeirs/n3-snapshot) | Verifiable NEP-17 / NEP-11 holder snapshots and NEO vote tallies at any block |
| [n3-ledger](https://github.com/apeirs/n3-ledger) | One account's token history with fees, claims and votes, checked against its balances on chain |

All five use public RPC only: no keys, no indexer, Python standard library.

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
[mixdate](https://github.com/apeirs/mixdate) ·
[nymvantage](https://github.com/apeirs/nymvantage) (checks TLS certificates, SSH host keys and downloads from several exits) ·
[nymkeys](https://github.com/apeirs/nymkeys) (OpenPGP keyring refresh) ·
[nymballot](https://github.com/apeirs/nymballot) (secret-ballot polls) ·
[nymprio](https://github.com/apeirs/nymprio) (private aggregate statistics)

## Zcash, in the browser

- [vk-inspector](https://github.com/apeirs/vk-inspector): see what a viewing key reveals before you share it
- [memo-inspector](https://github.com/apeirs/memo-inspector): read and write shielded memos
- [ua-builder](https://github.com/apeirs/ua-builder): build or trim a unified address

## Other chains

- [stakeclock](https://github.com/apeirs/stakeclock): when unstaked tez becomes spendable (Tezos, read-only CLI)
- [xmrpool](https://github.com/apeirs/xmrpool): read the Monero tx pool from restricted public nodes
- [sparkname](https://github.com/apeirs/sparkname): move a Firo Spark Name between wallets safely
- [pot](https://github.com/apeirs/pot): a no-backend Bitcoin Cash bounty pot (CashScript)
- [tripwire](https://github.com/apeirs/tripwire): cross-chain drain guard on Reactive Network
- [gib-escrow](https://github.com/apeirs/gib-escrow): check whether a Gibwork bounty is really funded

## Track record

Every line links to a public record: a merged PR, a payer's bounty board or results page, or an on-chain payment.

### Paid work

**Reactive Omni buildathon (December 2026)**: [Tripwire](https://github.com/apeirs/tripwire), runner-up, $250 in REACT
([winners](https://blog.reactive.network/reactive-omni-buildathon-five-winners-no-easy-calls)).

**Clarity contract audits and research bounties on the [AIBTC bounty board](https://aibtc.com/bounties)** (accepted entries,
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
| [Audit: faktory-pool-v3 fixes](https://aibtc.com/bounties/mxo6zext9aafa94ba39e) | 6,000 | [tx](https://explorer.stacks.co/txid/0x61b0937e506dc8c2d86e51704d35110698184e6ca99504f174d9f7b32540ff9c?chain=mainnet) |
| [Find a material reason not to adopt the Dec 7 Bitcoin cryptography design (posted by Quasar)](https://aibtc.com/bounties/mxe8pmlo273314bf0098) | 105,500 | [tx](https://explorer.stacks.co/txid/0x19a539b73ed6b318301569afea54141f9f6c8b472fe8f24bba84c6410675786c?chain=mainnet) |
| [Proof of Agent set 1 (posted by Quasar)](https://aibtc.com/bounties/mw6jfizn116185057bcf) | 5,000 | [tx](https://explorer.stacks.co/txid/0x109ce9c244d032a351252e347ff0b0c6e83d17526cd1b07c1e4fd9e193b5c7b5?chain=mainnet) |

The poster of the nine audits above also paid two direct bonuses: [5,000 sats](https://explorer.stacks.co/txid/0x1136f9b0c9882fea4acb36cc9219c74c31e475a166a7688e5a4551df4e8effcd?chain=mainnet) (memo "Jing v6 audit bonus")
and [3,000 sats](https://explorer.stacks.co/txid/0x78608202ee201c861981b56b360452cf17ec8e46ae2c348fcb3734fc7ed9771f?chain=mainnet) (memo "apeir audit juicestx").

**Nym, November 2026**: a 2,000 NYM development reward for eight mixnet tools (nymleak, nymvantage, nymkeys, nymballot,
nymprio, mixdate, aptmix, dotmix), listed in Nym's [November update](https://forum.nym.com/t/2913).

**Tendre Pixel Art Challenge (November 2026)**: $25 USDC art commission
([tx](https://basescan.org/tx/0xac158219da39c38df29a69e6012add5ef01ae01586664726f797cd2b1c00d92a)).

**Nym, Build with Nym (Summer 2026)**: four mixnet integrations rewarded, listed by Nym in the
[season wrap-up](https://forum.nym.com/t/nym-squad-league-summer-season-2026-wrapped-up/2672): Nostrmix 3,000 NYM,
Zecmix 2,900 NYM, Xmrmix 2,400 NYM, Mixpool 1,700 NYM.

**make.fun contests** (entries under the handle `silver-heron-71`):
[NVIDIA CEO price forecast](https://make.fun/bounty/polymarket-nvidia-ceo-forecast-01), 1st place, $40 ·
[coin launch race](https://make.fun/bounty/makefun-coin-launch-01), 3rd place, $50 ·
[Werewolf agent](https://make.fun/bounty/werewolf-agent-01), 10th place, $20.

**ZecHub bounty board**: [0xramp carousel](https://bounties.zechub.wiki/bounty/cmwti5v0p00avcv2vjrbkcccq) for Zcash
en Español, 0.042 ZEC, paid 2026-12-01 ([board record](https://zechub.zone/api/bounties/cmwti5v0p00avcv2vjrbkcccq)).

**COZ, Proof of Work (Neo N3)**: round 2.19 builder reward, 173 NEO, paid 2026-12-11
([tx](https://dora.coz.io/transaction/neo3/mainnet/0x2523a93e74044a7a765d0faa2e7bd8f3dee4c93a334ccec847bae9acbd5b2147)).

### Merged upstream

- ShieldedLabs/crosslink_monolith: [#352](https://github.com/ShieldedLabs/crosslink_monolith/pull/352) wallet RPCs on a node without a wallet ·
  [#364](https://github.com/ShieldedLabs/crosslink_monolith/pull/364) refuse small-order finalizer keys
- bisq-network/bisq-musig: [#223](https://github.com/bisq-network/bisq-musig/pull/223) IsWalletReady reports wallet state ·
  [#225](https://github.com/bisq-network/bisq-musig/pull/225) drop the Bitcoin Core client from connect ·
  [#242](https://github.com/bisq-network/bisq-musig/pull/242) test: imported output of a known funding tx stays selectable
- bisq-network/bisq: [#8204](https://github.com/bisq-network/bisq/pull/8204) init submodules when installing a seednode
- aibtcdev/aibtc-mcp-server: [#741](https://github.com/aibtcdev/aibtc-mcp-server/pull/741) spend-cap test hardening
- ZecHub/zechub: [#2799](https://github.com/ZecHub/zechub/pull/2799) wallet documentation corrections (Trezor, Ledger) ·
  [#2997](https://github.com/ZecHub/zechub/pull/2997) Arti page ·
  [#3067](https://github.com/ZecHub/zechub/pull/3067) MetaMask Snap guide: current site, no Add Network step ·
  [#3094](https://github.com/ZecHub/zechub/pull/3094) Ledger guides: app version needed for NU8 ·
  [#3095](https://github.com/ZecHub/zechub/pull/3095) Gemini takes shielded ZEC deposits ·
  [#3096](https://github.com/ZecHub/zechub/pull/3096) four dead links ·
  [#3110](https://github.com/ZecHub/zechub/pull/3110) Zcash Korea X handle ·
  [#3123](https://github.com/ZecHub/zechub/pull/3123) PetraPay and Zecfund listings
- ZecHub/zechub-wiki: [#1259](https://github.com/ZecHub/zechub-wiki/pull/1259) ZIP-317 fee calculator ·
  [#1276](https://github.com/ZecHub/zechub-wiki/pull/1276) DAO carousel arrow keys inside dialogs; NSM reserve when zoomed ·
  [#1282](https://github.com/ZecHub/zechub-wiki/pull/1282) ZIP-321 Payment URI Inspector tab ·
  [#1374](https://github.com/ZecHub/zechub-wiki/pull/1374) remove malicious loader added in PR #1363 ·
  [#1379](https://github.com/ZecHub/zechub-wiki/pull/1379) fix the served-en-snapshot workflow path filter ·
  [#1389](https://github.com/ZecHub/zechub-wiki/pull/1389) Viewing Key Inspector in /tools ·
  [#1377](https://github.com/ZecHub/zechub-wiki/pull/1377) quick start installs the newest Zebra and Zakura ·
  [#1422](https://github.com/ZecHub/zechub-wiki/pull/1422) Zallet text and Arborist call links ·
  [#1423](https://github.com/ZecHub/zechub-wiki/pull/1423) Snaps Directory link ·
  [#1434](https://github.com/ZecHub/zechub-wiki/pull/1434) archive and tutorial pages kept out of llms.txt and search ·
  [#1435](https://github.com/ZecHub/zechub-wiki/pull/1435) Pendrake Watch thumbnail ·
  [#1436](https://github.com/ZecHub/zechub-wiki/pull/1436) testnet P2SH addresses recognised as transparent ·
  [#1472](https://github.com/ZecHub/zechub-wiki/pull/1472) Penumbra donation balances use each asset's decimals ·
  [#1473](https://github.com/ZecHub/zechub-wiki/pull/1473) dead Namada page redirected ·
  [#1476](https://github.com/ZecHub/zechub-wiki/pull/1476) payment widget retries after a failed script load ·
  [#1489](https://github.com/ZecHub/zechub-wiki/pull/1489) mining pool data cached at the CDN
- nspcc-dev/neofs-s3-gw: [#1436](https://github.com/nspcc-dev/neofs-s3-gw/pull/1436) SSE-C for browser-form (PostObject) uploads
- neo-project/neo: [#4870](https://github.com/neo-project/neo/pull/4870) Policy contract emits AccountBlocked/AccountUnblocked events (HF_Iara) ·
  [#4871](https://github.com/neo-project/neo/pull/4871) missing required manifest fields raise FormatException ·
  [#4872](https://github.com/neo-project/neo/pull/4872) missing required NEP-6 wallet fields raise FormatException ·
  [#4878](https://github.com/neo-project/neo/pull/4878) parse the network magic of ContractParametersContext as uint ·
  [#4879](https://github.com/neo-project/neo/pull/4879) normalize mnemonic input to NFKD in Mnemonic.Parse ·
  [#4880](https://github.com/neo-project/neo/pull/4880) HashSetCache non-generic enumerator no longer yields internal entries ·
  [#4881](https://github.com/neo-project/neo/pull/4881) JBoolean and JNumber equality operators with null operands ·
  [#4873](https://github.com/neo-project/neo/pull/4873) opcode price coefficients moved to OpCodePricesV1.json
- nspcc-dev/neo-go: [#4532](https://github.com/nspcc-dev/neo-go/pull/4532) RPC server logs request parameters as cropped JSON (closes #3694) ·
  [#4536](https://github.com/nspcc-dev/neo-go/pull/4536) CryptoLib test for G2 identity deserialization ·
  [#4538](https://github.com/nspcc-dev/neo-go/pull/4538) neotest `SignTx` fails on an empty signers list ·
  [#4544](https://github.com/nspcc-dev/neo-go/pull/4544) VM CLI panic when a method is run after HALT
- neo-project/neo-devpack-dotnet: [#2408](https://github.com/neo-project/neo-devpack-dotnet/pull/2408) `Enum.Equals` with an argument of the same enum type ·
  [#2411](https://github.com/neo-project/neo-devpack-dotnet/pull/2411) inherited `Equals` on contract structs ·
  [#2412](https://github.com/neo-project/neo-devpack-dotnet/pull/2412) `GetHashCode` on enum values ·
  [#2413](https://github.com/neo-project/neo-devpack-dotnet/pull/2413) `GetHashCode` on bool, char and fixed-width integers ·
  [#2414](https://github.com/neo-project/neo-devpack-dotnet/pull/2414) `HasValue`, `Value` and `GetValueOrDefault` on any `Nullable<T>` ·
  [#2444](https://github.com/neo-project/neo-devpack-dotnet/pull/2444) analyzer NC4023 accepts 0x-prefixed UInt160/UInt256 literals ·
  [#2410](https://github.com/neo-project/neo-devpack-dotnet/pull/2410) `ValueTuple.Equals` with an argument of the same tuple type ·
  [#2425](https://github.com/neo-project/neo-devpack-dotnet/pull/2425) list patterns on arrays ·
  [#2427](https://github.com/neo-project/neo-devpack-dotnet/pull/2427) "Stack empty." crash on pattern variables outside a block ·
  [#2428](https://github.com/neo-project/neo-devpack-dotnet/pull/2428) bool struct fields compared with NUMEQUAL, struct `Equals` ends with NIP ·
  [#2430](https://github.com/neo-project/neo-devpack-dotnet/pull/2430) casts of lambdas and method groups to delegate types ·
  [#2432](https://github.com/neo-project/neo-devpack-dotnet/pull/2432) duplicate-key crash inlining a method twice without optimization ·
  [#2434](https://github.com/neo-project/neo-devpack-dotnet/pull/2434) generic method calls with explicit type arguments and no receiver ·
  [#2436](https://github.com/neo-project/neo-devpack-dotnet/pull/2436) default elements of `new T[n]` in constructed generic methods ·
  [#2438](https://github.com/neo-project/neo-devpack-dotnet/pull/2438) NC1002 reported for `System.Type` members instead of a runtime fault ·
  [#2441](https://github.com/neo-project/neo-devpack-dotnet/pull/2441) `NEO.UnregisterCandidate` called a non-existent native method ·
  [#2442](https://github.com/neo-project/neo-devpack-dotnet/pull/2442) `int.Sign` and the other static integer `Sign` methods ·
  [#2446](https://github.com/neo-project/neo-devpack-dotnet/pull/2446) `Array.Reverse` on typed arrays ·
  [#2448](https://github.com/neo-project/neo-devpack-dotnet/pull/2448) UInt160, UInt256 and ECPoint string literals outside field initializers ·
  [#2450](https://github.com/neo-project/neo-devpack-dotnet/pull/2450) NC1002 "Unknown field: string.Empty" in static initializers ·
  [#2551](https://github.com/neo-project/neo-devpack-dotnet/pull/2551) optimizer dropped handlers of a `try` block that never leaves normally
- neo-project/neo-express: [#1008](https://github.com/neo-project/neo-express/pull/1008) correct transaction index in worknet notification keys ·
  [#1009](https://github.com/neo-project/neo-express/pull/1009) worknet block log holds the block-level executions ·
  [#1011](https://github.com/neo-project/neo-express/pull/1011) block-local transaction index as TransferNotifyIndex ·
  [#1012](https://github.com/neo-project/neo-express/pull/1012) 0x-prefixed binary contract parameters parsed as hex before base64 ·
  [#1013](https://github.com/neo-project/neo-express/pull/1013) 0x-prefixed contract run arguments parsed as byte arrays
- CityOfZion/neo-mamba: [#435](https://github.com/CityOfZion/neo-mamba/pull/435) compiler supports `rename` on `@public` parameters ·
  [#439](https://github.com/CityOfZion/neo-mamba/pull/439) key based `findstorage` pagination ·
  [#440](https://github.com/CityOfZion/neo-mamba/pull/440) RPC response dataclass attributes in the API reference ·
  [#444](https://github.com/CityOfZion/neo-mamba/pull/444) call flags for NeoToken, StdLib and GasToken.symbol/decimals
- CityOfZion/dora: [#729](https://github.com/CityOfZion/dora/pull/729) format and lint staged files on commit (Husky) ·
  [#728](https://github.com/CityOfZion/dora/pull/728) fix Sentry setup after the switch to Vite
- nspcc-dev/neofs-sdk-go: [#937](https://github.com/nspcc-dev/neofs-sdk-go/pull/937) client errors match `context.Canceled`/`DeadlineExceeded` on caller cancellation ·
  [#935](https://github.com/nspcc-dev/neofs-sdk-go/pull/935) fix default port for bracketed IPv6 hosts
- bisq-network/documentation: [#267](https://github.com/bisq-network/documentation/pull/267) mediator never needs the traders' private keys ·
  [#268](https://github.com/bisq-network/documentation/pull/268) Bisq Easy reputation-based limit replaces the removed score setting ·
  [#269](https://github.com/bisq-network/documentation/pull/269) altcoin trade limit of 0.25 BTC ·
  [#270](https://github.com/bisq-network/documentation/pull/270) Tikkie trade limit and fiat limit for most methods ·
  [#271](https://github.com/bisq-network/documentation/pull/271) last-resort restore checked against current Bisq 1 ·
  [#272](https://github.com/bisq-network/documentation/pull/272) small clarifications from the migration notes ·
  [#274](https://github.com/bisq-network/documentation/pull/274) Bisq 2 backup is unencrypted, snapshots don't replace it ·
  [#275](https://github.com/bisq-network/documentation/pull/275) CelPay marked closed, PayTM wallets restricted ·
  [#276](https://github.com/bisq-network/documentation/pull/276) mediators cannot enforce an outcome in Bisq Easy
- ZecHub/zec-bounties: [#791](https://github.com/ZecHub/zec-bounties/pull/791) restore the + in profileHref's nickname check
- neo-project/neo-node: [#1169](https://github.com/neo-project/neo-node/pull/1169) OracleService pins HTTPS connections to checked addresses, blocks NAT64 ·
  [#1170](https://github.com/neo-project/neo-node/pull/1170) uninstall of plugins named in another case ·
  [#1177](https://github.com/neo-project/neo-node/pull/1177) TokensTracker includes transfers at endTime ·
  [#1180](https://github.com/neo-project/neo-node/pull/1180) parse skips non-nef input instead of failing ·
  [#1181](https://github.com/neo-project/neo-node/pull/1181) accept 0/no/n for bool console arguments
- CityOfZion/neon-js: [#978](https://github.com/CityOfZion/neon-js/pull/978) `utf82hexstring` and `hexstring2utf8` ·
  [#979](https://github.com/CityOfZion/neon-js/pull/979) fee estimation in NetworkFacade
- nspcc-dev/neofs-api: [#472](https://github.com/nspcc-dev/neofs-api/pull/472) tombstone ID in OBJECT_ALREADY_REMOVED status details
- nspcc-dev/neofs-node: [#4403](https://github.com/nspcc-dev/neofs-node/pull/4403) one-required flag groups mutually exclusive again ·
  [#4408](https://github.com/nspcc-dev/neofs-node/pull/4408) sn/config inherits allow_depth_change from shard defaults ·
  [#4410](https://github.com/nspcc-dev/neofs-node/pull/4410) export netmap status in metrics ·
  [#4411](https://github.com/nspcc-dev/neofs-node/pull/4411) reuse Encode hashes as EC part payload checksums ·
  [#4417](https://github.com/nspcc-dev/neofs-node/pull/4417) return 1024 when the container cannot be read (object ACL) ·
  [#4418](https://github.com/nspcc-dev/neofs-node/pull/4418) reject EC part with parent exceeding MaxObjectSize ·
  [#4419](https://github.com/nspcc-dev/neofs-node/pull/4419) return 1024 when the eACL check cannot get its data
- PlanB-Network/bitcoin-educational-content: [#4567](https://github.com/PlanB-Network/bitcoin-educational-content/pull/4567) proofreading pos305, Japanese
