# conformance — the eCash Fusion cross-language parity oracle

Two implementations of every cryptographic rule exist by owner order:
the **Rust coordinator daemon**
([Hush Your Money, `daemons/fusion-coord/`](https://github.com/APECSdev/hushyourmoney))
and the **TypeScript wallet verifier**
([sidecoin, `packages/shared/src/fusion/`](https://github.com/APECSdev/sidecoin)).
The wallets are the verifying side — they check announcements,
commitments, tokens, and round artifacts against their own code. The
committed golden vectors in this directory are the neutral oracle
keeping the two byte-identical.

**THIS directory is the canonical home** (owner order 2026-12-04). The
synced copies live in the consumers:

- Rust suite: `daemons/fusion-coord/tests/vectors.json` (Hush Your Money)
- TS suite: `packages/shared/src/fusion/vectors.json` (sidecoin)

All three are byte-identical at the time of this writing (sha256
`87b3ea2dac7cc43905324cfd805be55cc33f0f88b3261a5d0f2d443b405cec4f`).

## What the vectors pin

The Pedersen H generator · 10 deterministic commitments (signed amounts
included) · a homomorphic sum with opening · the CashFusion amount
encodings · the full deterministic issuance chain (fixed blinders →
challenge/response/token) · verify-only tokens positive AND negative.
The blind-signature challenge format
(`eCashFusion blind token v1:blinded=…;round=…;m=…` — a frozen wire
constant; the prose naming changed to “eCash Fusion”, the pinned strings
did not) is pinned by the
issuance chain entries.

## The sync rule

**No crypto-rule change on either side without regenerating the vectors
and landing BOTH suites in the same change.** Procedure:

```
# 1. Edit the TS module (the verifier side is the generating side), then
#    regenerate INSIDE the sidecoin monorepo (the tool imports the
#    production TS functions directly):
cd packages/shared && node scripts/regen-fusion-vectors.mjs
# 2. Copy the regenerated file to the canonical home (here) and to the
#    Rust consumer:
cp <sidecoin>/packages/shared/src/fusion/vectors.json \
   <this-repo>/conformance/vectors.json
cp <sidecoin>/packages/shared/src/fusion/vectors.json \
   <hushyourmoney>/daemons/fusion-coord/tests/vectors.json
# 3. Both suites green in the same change:
#    sidecoin: pnpm --filter @sidecoin/shared test
#    hushyourmoney: cd daemons/fusion-coord && cargo test
```

`regen-fusion-vectors.mjs` in this directory is the **canonical
reference copy** of the committed tool. It executes inside the sidecoin
monorepo at `packages/shared/scripts/` — beside the production TS
verifier modules it imports (`../src/fusion/pedersen.ts`,
`../src/fusion/blind-signature.ts`); the sidecoin copy must stay
byte-identical to this one. All vector secrets derive from sha256 of
fixed public labels — throwaway keys, no funds.

Every entry is produced by the production TS module functions (never
reimplemented by hand), and the tool self-checks every verify-only
token before writing.

## The second parity surface: the on-chain transaction layer

The **BIP-143 transaction layer** (the consensus serialization, the v0
P2WPKH sighash, RFC-6979 low-S ECDSA, the witness assembly, the txid)
is pinned by a separate pair of oracles rather than by vectors.json —
it is signature code, and the oracles are published signed artifacts:

1. **The official BIP-143 native-P2WPKH vector** (the BIP document's
   own example: sighash, sub-hashes, and the published signature under
   the published key — the reference daemon reproduces the signature
   byte-for-byte).
2. **The wallets' node-verified golden vector** — the sidecoin tx
   builder's golden hex
   ([`tx-p2wpkh.test.ts`](https://github.com/APECSdev/sidecoin),
   locked to the abandon-mnemonic fixture, validated through
   `bitcoin-cli decoderawtransaction` + `testmempoolaccept`): the
   reference daemon reproduces the wallets' signed bytes AND txid
   byte-for-byte, so a fusion transaction signed by the daemon is
   byte-identical to one the wallets' own builder would produce.

Both live in the daemon's suite
(`daemons/fusion-coord/tests/bip143_tests.rs`), and the parity is
**live-confirmed**: the daemon-signed transactions confirmed on eCash
Signet at blocks 1790–1795. The same sync rule applies — any change
to the transaction layer on either side regenerates/re-runs both
oracles in the same change.
