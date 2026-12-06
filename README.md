# Beyond Bitcoin: Cryptography Must Also Be Decentralized

**CipherAgora · v0.3 · Independent research initiative**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

> Bitcoin is not the end. Decentralization is the principle.
>
> Cryptographic algorithms should coexist, compete, evolve, and remain replaceable.

This project explores the philosophy and architecture of cryptographic decentralization across decentralized monetary systems, rather than prescribing a particular currency or blockchain. It is an independent research initiative, not a new cryptocurrency, an official protocol proposal, an investment recommendation, or an implemented security guarantee.

## 1. Beyond Bitcoin

Bitcoin is a pioneer of decentralized money, but it is not necessarily its final form. It has a first-mover advantage, an extensive network, deeply established consensus, and a substantial historical legacy. None of these guarantees that it will remain the leader forever.

If a new cryptocurrency emerges that is more secure, more decentralized, and more capable of adapting to changes in cryptography, the market may make a different choice. This possibility is consistent with the spirit of Friedrich Hayek's ideas about free competition and dispersed knowledge.

**If we believe in decentralization, we should not place unquestioning faith in any algorithm or any cryptocurrency, including Bitcoin.**

Decentralization should extend beyond monetary issuance and network consensus to the cryptographic foundations of the system. No decentralized cryptocurrency should depend permanently on any single irreplaceable cryptographic algorithm. Multiple independently reviewed cryptographic families should be able to coexist; users and miners should have meaningful freedom of choice among consensus-approved mechanisms. The protocol should support continuing introduction, rapid interoperability, replacement when needed, and optional retirement, without compromising legitimate ownership or independent validation.

Open competition can help discover better mechanisms, but market popularity is not proof of mathematical security. These are research principles, not a claim that any particular new cryptocurrency is safer, or that a transition can occur without prior authorization and adopted rules.

What we truly seek to preserve is the existence of decentralized money, not merely BTC.

Bitcoin may evolve, or it may be surpassed. Technology can advance and currencies can compete, but the principle of decentralization deserves to endure.

**Bitcoin is not the end. Decentralization is the principle.**

## 2. Core principles

- **Nodes:** Independently validate all consensus-valid signature mechanisms and, where applicable, proof-of-work algorithms under common rules.
- **Users:** Freely choose or combine reviewed, activated signature mechanisms; miners, where applicable, choose among approved work mechanisms.
- **Market:** Discover more secure and efficient cryptographic mechanisms through open competition and independent scrutiny.
- **Protocol:** Enable long-term coexistence, continuous introduction, rapid interoperability, on-demand replacement, and optional retirement.

**Decentralization must extend to the cryptographic foundations of decentralized money.** Diversity is meaningful only when independent mathematical assumptions, shared dependencies and resource costs are evaluated. A protocol must not permanently depend on one irreplaceable algorithm. This does not mean every algorithm is safe or that anyone can unilaterally change consensus rules. Activation and restrictive changes require adopted rules; switching already committed funds requires valid authorization. Retirement is optional, not an inevitable stage of evolution.

## 3. Research directions

- Cryptographic diversity and crypto-agility: independently reviewed signature families, hybrid authorization and secure migration.
- Post-quantum resilience and preparation for possible AI-assisted classical cryptanalysis, without presuming a practical break has occurred.
- Algorithm-neutral interfaces, interoperable address conventions and versioned verification rules.
- For proof-of-work systems, independently reviewed mining mechanisms, security incentives and consistent consensus.
- Open monetary competition, dispersed knowledge, independent verification and legitimate asset ownership.

Markets facilitate discovery. Mathematics provides verification. Decentralized consensus determines adoption.

**Cross-chain engineering evidence (December 2026).** Bitcoin Cash provides a useful independent example: an experimental SPHINCS+ script spend under existing rules, a proposed generic native signature registry, and a proposed commitment-based legacy migration mechanism. These are distinct stages, not evidence that BCH is already fully quantum-resistant. [BCH case study](docs/bch-case-study.md).

**Optional cryptographic-threat contingency.** A block-height-based gradient moves a small percentage of each original address's baseline into an Hourglass pool and freezes an independently configured percentage of its remaining throttled balance. Free funds remain unrestricted by the special cap; a terminal freeze is optional. [Progressive Hourglass research](research/progressive-hourglass/README.md).

## 4. Related research

[Bitcoin Cryptographic Decentralization](https://github.com/CipherAgora/bitcoin-cryptographic-decentralization) is a separate, Bitcoin-specific investigation of these principles. This repository takes a broader view: future decentralized currencies may adopt different mechanisms and architectures. No single project is presumed to be the inevitable successor.

**Algorithms may change. Freedom should endure.**

— CipherAgora
