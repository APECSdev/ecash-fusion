# eCash Fusion

eCash Improvement Proposals (EIPs) for the eCashFusion protocol — the
variable-amount CoinJoin for eCash (ECX), companion to
[eCash Shuffle](https://github.com/APECSdev/ecash-shuffle).

Arbitrary amounts in, arbitrary amounts out — privacy from combinatorics
instead of fixed denominations. eCashFusion dissolves the leftover change
that equal-amount shuffling cannot absorb, coordinated by a daemon anyone
can run over public Nostr relays.

| EIP | Title | Status |
| --- | --- | --- |
| [EIP-1337](eip-1337.md) | eCashFusion: variable-amount CoinJoin for eCash over Nostr | Draft |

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
  - Coordinator daemon (Rust, dockerized, anyone-can-run):
    [`daemons/fusion-coord/`][hym] in the Hush Your Money repository —
    the cryptographic core (Pedersen commitments, Chaum blind-signature
    tokens, BIP-340 pinned identity), the full round phase machine, and
    the deterministic blame machinery, with the cross-language parity
    suite and the official BIP-340 test vectors all green
  - Wallet-side verifier (TypeScript):
    [`packages/shared/src/fusion/`][sidecoin] in the sidecoin monorepo
    (the verifying side — wallets check announcements, commitments,
    tokens, and round artifacts against their own code)
- **Research pages:** <https://hushyourmoney.com/ecash-fusion> (the
  Hush Your Money technical reference)

Discussion: [open an issue](https://github.com/APECSdev/ecash-fusion/issues).
This is a draft. Rip it apart.

[hym]: https://github.com/APECSdev/hushyourmoney
[sidecoin]: https://github.com/APECSdev/sidecoin

## License

BSD-2-Clause — see [EIP-1337](eip-1337.md#copyright).
