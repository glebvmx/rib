<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# Routing information base and deterministic route selection

Two protocols may propose the same prefix. Route selection needs a stable answer even if their updates arrive in different orders.

**Planning stage.** This repository describes a proposed library for [Qedran](https://github.com/glebvmx/rattler). It has no executable, checked protocol proofs or release.

[Design](DESIGN.md) · [Roadmap](ROADMAP.md) · [Proof goals](PROOFS.md) · [RFC scope](docs/RFC.md) · [Next task](HANDOFF.md)

## First acceptance case

Offer 192.0.2.0/24 twice with different producers and preferences 100 and 200. Reverse insertion order. Withdraw the preferred candidate twice. The remaining candidate must survive. A covering /16 is a distinct entry.

## Qedran

**Designed for AI. Verified by mathematics.**

AnTT checks individual properties against explicit models and assumptions. The language's positioning makes no claim of full compiler correctness or verification of this design.

[Apache-2.0](LICENSE) · [Brand guide](https://github.com/glebvmx/rattler/blob/main/BRAND.md)
