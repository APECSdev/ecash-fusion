# eCash Fusion

eCash Improvement Proposals (EIPs) for the eCash Fusion protocol — the
variable-amount CoinJoin for eCash (ECX), companion to
[eCash Shuffle](https://github.com/APECSdev/ecash-shuffle).

Arbitrary amounts in, arbitrary amounts out — privacy from combinatorics
instead of fixed denominations. eCash Fusion dissolves the leftover change
that equal-amount shuffling cannot absorb, coordinated by a daemon anyone
can run over public Nostr relays.

| EIP | Title | Status |
| --- | --- | --- |
| [EIP-1337](eip-1337.md) | eCash Fusion: variable-amount CoinJoin for eCash over Nostr | Draft |

**Numbering.** 1337 is the placeholder for a proposal awaiting number
assignment by the EIP editor (the BIP process convention for unnumbered
proposals). **EIP-1 is reserved** for the future EIP process document
("EIP Purpose and Guidelines").

## Live resources

- **This repository is the canonical protocol home:** EIP-1337 carries the
  full specification, and `conformance/` carries the canonical
  cross-language parity vectors (the neutral oracle that keeps the
  reference daemon and the wallet verifier byte-identical on every
  cryptographic rule).
- **Non-technical overview:** <https://sidecoin.app/fusion>
- **Reference implementations:**
  - **eCash Fusion Coordinator** — a fully-decentralized and
    permissionless eCash Fusion coordinator daemon (Rust, dockerized,
    anyone-can-run): [`daemons/fusion-coord/`][hym] in the Hush Your
    Money repository — the cryptographic core (Pedersen commitments,
    Chaum blind-signature tokens, BIP-340 CoordId identity), the full
    round phase machine, the deterministic blame machinery, the Nostr
    wire (kinds
    21010–21017, the official NIP-44 v2 + NIP-59 transport pinned by
    the official reference vectors), `serve` mode (the live round loop
    through the signature phase and the chain broadcast), `player`
    mode (the live harness incl. REAL-INPUT rounds), and the BIP-143
    on-chain transaction layer — **36 tests green**, with signature
    parity pinned by TWO independent oracles: the official BIP-143
    native-P2WPKH vector and the wallets' own node-verified golden
    vector (the daemon reproduces the wallets' signed bytes and txid
    byte-for-byte)
  - Wallet-side verifier (TypeScript):
    [`packages/shared/src/fusion/`][sidecoin] in the sidecoin monorepo
    (the verifying side — wallets check announcements, commitments,
    tokens, and round artifacts against their own code)
- **Research pages:** <https://hushyourmoney.com/ecash-fusion> (the
  Hush Your Money technical reference)

## Observed live on eCash Signet

The protocol is running for real on the eCash Signet practice network
(ECX — the Bitcoin hard fork chain with BIP-300/301 drivechains, per
the public [drivechain.dev config](https://drivechain.dev/config):
faucet at `https://node.signet.drivechain.info`, explorer at
`https://explorer.signet.drivechain.info`). A live coordinator is
serving rounds (CoordId identity, network-tagged, five public relays —
at least three active at all times, per the pool rule), and the
end-to-end flow — faucet-funded inputs, blind-balance-checked
registrations, covert components, the published skeleton, player
BIP-143 signatures, coordinator verification, and the chain
broadcast — has completed with REAL funds, CONFIRMED:

| Transaction | Shape | Fee | Block |
 | --- | --- | --- | --- |
| [`2d8dc5d6…dc803`][rw] | **the real-world round**: 8 players, 10 unequal inputs (two players with 2 inputs each), 21 outputs in mixed denominations, excesses 30 → 33,000 sats | **45,225 sats** — exactly 10×136 + 20×62 component fees + the 8 summed blind-declared excesses | [1795][rw] |
| [`b959774e…878f`][split] | the funding redistribution: 6 keys in → 10 unequal player UTXOs out | 1,285 sats | [1794][split] |
| [`f6be0878…676`][first] | the first fully-real round: 3 players, 3 inputs, 7 outputs | 915 sats — exactly 3×136 + 6×62 + 3×45 | [1791][first] |

[rw]: https://explorer.signet.drivechain.info/tx/2d8dc5d6a830780d2aa7e67d5f55399fbfebc5229d57f35673387cdcc37dc803
[split]: https://explorer.signet.drivechain.info/tx/b959774eadd371c30b0fc2aa95376424cec0d66f67bab0a4b43abc203079878f
[first]: https://explorer.signet.drivechain.info/tx/f6be08783f31474376aae7edf4e79654a4b5828e21417626cc007be4a5d1d676

Three properties worth reading off those blocks:

- **The txid is known before any signature exists.** The consensus
  txid excludes witnesses, so every player computed the broadcast
  txid from the published skeleton alone — and the broadcast matched.
- **The fee is the blind arithmetic settled exactly.** Every
  Pedersen-blind balance check opened to the sat: inputs − outputs =
  component fees + the declared excesses, on-chain.
- **Outputs are a mix, never clones.** Real fusion output components
  are round denominations at varied granularities plus the organic
  remainder (…9574, …4497, …2366 — the odd sats ride the remainder);
  no two amounts in the 8-player round are equal.

Also observed live: relays forward the draft-band announcements to
live subscribers but store round events only transiently (pruned
within ~1.5 h) — the kind decision (the ephemeral 21xxx band + the
coordinator's 30 s fresh-id re-announce loop; auditability-from-relays is
explicitly not a requirement — participants capture their own signed
receipts, and the chain itself is the durable record).

## Security posture

The original CashFusion (the design parent) was audited by Kudelski
Security in 2020 — five findings, all low severity, no backdoors
([the public report](https://electroncash.org/fusionaudit.pdf)).
EIP-1337 carries the complete mapping for this port:

- **[Threat model](eip-1337.md#threat-model)** — the attacker-class
  table (chain observer, relay operator, rogue coordinator, malicious
  co-player, blame abuser, liveness attacker) and the three inherited
  limitations stated plainly (the combinatorial regime claim, the
  one-colluding-player limitation, high-latency window misses).
- **[Audit lineage](eip-1337.md#audit-lineage-kudelski-2020)** — every
  Kudelski finding tracked to this port: F-01's envelope construction
  inherited (safe under the audit's own key-freshness argument,
  key separation queued for wire-v2), F-02/F-03/F-04/F-05 resolved by
  the Nostr-client architecture, the O-01 assert discipline hardened
  in the shipped release build.
- **Funds safety never depends on the coordinator** — players sign every
  input; the coordinator is liveness-only. See
  [Security considerations](eip-1337.md#security-considerations).
- This Rust implementation is pinned by the cross-language parity
  vectors and the official BIP-340/BIP-143 vectors but is **not yet
  independently audited** — stated in the lineage section, kept honest
  in the changelog.

Discussion: [open an issue](https://github.com/APECSdev/ecash-fusion/issues).
This is a draft. Rip it apart.

[hym]: https://github.com/APECSdev/hushyourmoney
[sidecoin]: https://github.com/APECSdev/sidecoin

## License

BSD-2-Clause — see [EIP-1337](eip-1337.md#copyright).
