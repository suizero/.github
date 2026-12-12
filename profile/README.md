<div align="center">

<img src="./assets/logo.png" alt="SUIZERO logo" width="150" />

<h1>SUIZERO</h1>

<p><strong>Explore Sui. Test against real state. Ship with proof.</strong></p>

<p>Explorer, security tooling, and mainnet-fork testing for the Sui blockchain.</p>

<p>
  <a href="https://suizero.xyz"><img src="https://img.shields.io/badge/website-suizero.xyz-2563EB?style=flat-square&amp;labelColor=0B1220" alt="Website: suizero.xyz" /></a>
  <a href="https://www.npmjs.com/package/suiforge"><img src="https://img.shields.io/npm/v/suiforge?style=flat-square&amp;labelColor=0B1220&amp;color=2563EB&amp;label=npm%20suiforge" alt="npm: suiforge" /></a>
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

## Flagship products

<table>
<tr>
<td width="50%" valign="top">
<div align="center">
<img src="./assets/logo.png" alt="SuiZero Explorer logo" width="120" />
<h3>SuiZero Explorer</h3>
<p><strong>Every Sui transaction, explained in plain language.</strong></p>
</div>
<p>Raw chain data should read like a story, not a hex dump. The Explorer decodes programmable transaction blocks command-by-command — transfers, Move calls with named arguments, object and balance changes, gas broken down honestly — and explains what actually happened.</p>
<ul>
<li><strong>Decoded PTBs</strong> — every command, object change, and balance delta in plain language</li>
<li><strong>Explore</strong> — transactions, packages with verified source, objects, NFTs, the complete validator set, and live network analytics</li>
<li><strong>Analyze</strong> — DeFi dashboard across the Sui ecosystem, and a Move security auditor with 48 rules for source or any deployed package</li>
<li><strong>Learn</strong> — SuiZero Academy with 100+ guides and hands-on mainnet labs, plus a directory of 60+ verified Web3 bug-bounty programs</li>
</ul>
<p align="center"><strong><a href="https://suizero.xyz">Open suizero.xyz →</a></strong></p>
</td>
<td width="50%" valign="top">
<div align="center">
<img src="./assets/suiforge-mark.png" alt="SuiForge logo" width="120" />
<h3>SuiForge</h3>
<p><strong>Fork. Execute. Simulate. Verify.</strong></p>
</div>
<p>The Sui mainnet &amp; testnet fork testing framework. A security finding counts when it is demonstrated, not asserted — SuiForge executes transactions against a locally forked Sui mainnet (or testnet) state at a pinned checkpoint, with real deployed pools, vaults, caps, and balances.</p>
<ul>
<li><strong>Pinned fork</strong> — mainnet or testnet state at an exact checkpoint, never &ldquo;latest&rdquo;</li>
<li><strong>Real execution</strong> — Mysten Move VM, persistent multi-transaction writes</li>
<li><strong>Cheatcodes</strong> — impersonation, funding, Clock warp, snapshot/revert, Move publish-on-fork</li>
<li><strong>Honest proof</strong> — taint journal plus GREEN / YELLOW / RED provenance stamp and a report draft stating what the run proves, and what it does not</li>
</ul>
<p align="center"><code>npm install -D suiforge</code></p>
<p align="center"><strong><a href="https://github.com/suizero/SuiForge">GitHub</a></strong> · <strong><a href="https://www.npmjs.com/package/suiforge">npm</a></strong> · Node.js 20+ · MIT</p>
</td>
</tr>
</table>

> Exact state, exact execution — not exact network, time, randomness, or economics.
> That fidelity contract is printed in SuiForge's CLI banner and in every exported report.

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
