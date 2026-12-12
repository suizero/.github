<div align="center">

<img src="./assets/logo.png" alt="SUIZERO logo" width="150" />

<h1>SUIZERO</h1>

<p><strong>Explore Sui. Test against real state. Ship with proof.</strong></p>

<p>Explorer, security tooling, and mainnet-fork testing for the Sui blockchain.</p>

<p>
  <a href="https://suizero.xyz"><img src="https://img.shields.io/badge/website-suizero.xyz-2563EB?style=flat-square&amp;labelColor=0B1220" alt="Website: suizero.xyz" /></a>
  <a href="https://www.npmjs.com/package/suiforge"><img src="https://img.shields.io/npm/v/suiforge?style=flat-square&amp;labelColor=0B1220&amp;color=2563EB&amp;label=npm%20suiforge" alt="npm: suiforge version" /></a>
  <a href="https://github.com/suizero/SuiForge/releases"><img src="https://img.shields.io/github/v/release/suizero/SuiForge?style=flat-square&amp;labelColor=0B1220&amp;color=2563EB&amp;label=SuiForge" alt="SuiForge latest release" /></a>
  <a href="https://github.com/suizero/SuiForge/blob/main/LICENSE"><img src="https://img.shields.io/github/license/suizero/SuiForge?style=flat-square&amp;labelColor=0B1220&amp;color=2563EB" alt="SuiForge license" /></a>
</p>

<p>
  <a href="https://suizero.xyz">Explorer</a> ·
  <a href="https://github.com/suizero/SuiForge">SuiForge</a> ·
  <a href="https://github.com/suizero/scanner">Scanner</a> ·
  <a href="https://www.npmjs.com/package/suiforge">npm</a> ·
  <a href="https://x.com/kaveyjoe">X</a>
</p>

</div>

---

SUIZERO builds tools for exploring, testing, and reviewing software on the Sui blockchain. Founded by smart contract auditor and bug bounty hunter [Bibek Kandel](https://github.com/kaveyjoe), SUIZERO is guided by a simple standard: **a claim is only as good as its proof.** Exact evidence, reproducible results, and clear disclosure of what a tool establishes — and what it does not.

## What we build

| Product | What it does | Get it |
| --- | --- | --- |
| **[SuiZero Explorer](https://suizero.xyz)** | Sui blockchain explorer — every transaction explained in plain language | [suizero.xyz](https://suizero.xyz) |
| **[SuiForge](https://github.com/suizero/SuiForge)** | Mainnet & testnet fork testing framework. Fork. Execute. Simulate. Verify. | `npm install -D suiforge` |
| **[Scanner](https://github.com/suizero/scanner)** | Static analysis for Sui Move smart contracts, written in Rust | [GitHub](https://github.com/suizero/scanner) |

## SuiZero Explorer

Raw chain data should read like a story, not a hex dump. [suizero.xyz](https://suizero.xyz) decodes programmable transaction blocks command-by-command — transfers, Move calls with named arguments, object and balance changes, gas broken down honestly — and explains what actually happened.

- **Explore** — transactions, packages with verified source, objects, NFTs, the complete validator set, and live network analytics
- **Analyze** — DeFi dashboard across the Sui ecosystem, and a Move security auditor with 48 rules for source or any deployed package
- **Learn** — SuiZero Academy with 100+ guides and hands-on mainnet labs, plus a directory of 60+ verified Web3 bug-bounty programs

**[Explore Sui at suizero.xyz →](https://suizero.xyz)**

## SuiForge

**The Sui mainnet & testnet fork testing framework. Fork. Execute. Simulate. Verify.**

A security finding counts when it is demonstrated, not asserted. SuiForge executes transactions against a locally forked Sui mainnet (or testnet) state at a pinned checkpoint — real deployed pools, vaults, caps, and balances, with real Move execution and persistent multi-transaction writes. Impersonation, funding cheatcodes, Clock warp, and Move publish-on-fork included; every run carries a provenance stamp that distinguishes real forked state from manufactured setup.

> Exact state, exact execution — not exact network, time, randomness, or economics.

```bash
npm install -D suiforge
```

Node.js 20+ · MIT licensed · [Documentation](https://github.com/suizero/SuiForge#readme) · [npm](https://www.npmjs.com/package/suiforge)

## Scanner

A Rust-based static-analysis tool for reviewing Sui Move code — capability custody, authorization patterns, object lifecycle, and economic invariants that shared objects and capabilities make easy to get wrong. Findings are review leads for a human auditor to verify, not proof that code is secure or vulnerable.

**[github.com/suizero/scanner →](https://github.com/suizero/scanner)**

---

## How we work

- **Proof over promises.** Findings and test results should be reproducible by whoever receives them — checkpoint-pinned, rerunnable, exact.
- **Honest provenance.** Real forked state, manufactured setup, impersonation, and simulation are labeled as what they are, never blended.
- **Honest limits.** Every tool states what it does not establish. A result that oversells itself helps no one.

## Open source

SuiForge and Scanner are open source and developed in the open. Issues, questions, and contributions are welcome in each repository. For security-sensitive findings, please disclose responsibly rather than opening a public issue.

## About

SUIZERO is founded by **Bibek Kandel** ([@kaveyjoe](https://github.com/kaveyjoe)), a smart contract auditor, bug bounty hunter, and security researcher. Follow along on [X](https://x.com/kaveyjoe).

---

<div align="center">
<sub>
Built on <a href="https://sui.io">Sui</a> ·
<a href="https://suizero.xyz">suizero.xyz</a> ·
<a href="https://github.com/suizero/SuiForge">SuiForge</a> ·
<a href="https://github.com/suizero/scanner">Scanner</a> ·
<a href="https://x.com/kaveyjoe">@kaveyjoe</a><br/>
© 2026 SUIZERO
</sub>
</div>
