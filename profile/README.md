<div align="center">

# QuantumAI Blockchain (qbc.network)

**A general-purpose Layer 1 blockchain with its own currency, post-quantum coin signatures and the QVM, an EVM-compatible virtual machine that runs Solidity.**

[qbc.network](https://qbc.network/) · [Whitepaper](https://qbc.network/docs/whitepaper) · [Explorer](https://qbc.network/explorer) · [QVM](https://qbc.network/qvm) · [Docs](https://qbc.network/docs) · [Roadmap](https://qbc.network/roadmap)

![Coin spends](https://img.shields.io/badge/coin%20spends-ML--DSA--87%20(FIPS%20204)-c5a760)
![Finality](https://img.shields.io/badge/finality-GRANDPA-83aa89)
![QVM](https://img.shields.io/badge/QVM-chain%20ID%203303-6c8ebf)
![Status](https://img.shields.io/badge/claims-graded%20LIVE%20%2F%20BUILT%20%2F%20DESIGNED%20%2F%20PLANNED-555555)

Built and operated by [SusyLabs](https://susylabs.com/) · Gold Coast, Australia

</div>

---

QuantumAI Blockchain, qbc.network for short, is a general-purpose blockchain: a Substrate-based Layer 1 with a UTXO ledger and its own currency, QBC, and a second layer, the QVM, that runs Solidity contracts. Mined blocks carry a proof of quantum-circuit optimisation work, coins are spent with post-quantum signatures, and GRANDPA finalises the chain.

The QVM follows the EVM at the osaka fork and runs unmodified Solidity, so it is built for the same kinds of contracts as Ethereum: tokens, NFTs, multi-tokens, governance, exchanges, escrow and applications. It then adds opcodes the EVM does not have, for quantum simulation, post-quantum signature checks and reading AI state.

> **Where it stands today:** the chain is live. It is a governed, permissioned network: validators are approved, and SusyLabs operates all of them. The QVM is live for SusyLabs' internal use only, so outside users cannot deploy contracts yet. No third-party security audit has been done.

## How it fits together

```mermaid
flowchart LR
  S["Coin spends<br/>signed with ML-DSA-87"] --> L1["Layer 1<br/>UTXO ledger"]
  M["Mined blocks<br/>VQE proof"] --> L1
  L1 --> G["GRANDPA<br/>finality"]
  G --> B["BEEFY proofs<br/>for light clients"]
  L1 <-->|"QBC, one to one"| Q["QVM<br/>Solidity contracts"]
  Q -->|"state root,<br/>about once a minute"| L1
```

The QVM and the bridge are for SusyLabs' own use today.

## What the chain does

| Function | How it works | Status |
|---|---|---|
| **Moves value** | UTXO ledger with a native currency, QBC. Every coin spend is signed with ML-DSA-87 (NIST FIPS 204) and checked in the runtime | **LIVE** |
| **Runs smart contracts** | The QVM: general-purpose and EVM-compatible, chain ID 3303 | **LIVE**, internal use only |
| **Proves work** | Each mined block carries a variational quantum eigensolver (VQE) proof that the runtime recomputes and checks against an energy gate | **LIVE** |
| **Finalises blocks** | GRANDPA finality by approved validators | **LIVE** |
| **Proves finality to others** | BEEFY and Merkle Mountain Range commitments that light clients and bridges can verify | **LIVE** |
| **Bridges its layers** | QBC moves one to one between the Layer 1 and the QVM, locked in escrow on one side and minted on the other | **LIVE**, operator use only |
| **Registers keys** | On-chain post-quantum key registry and account registration | **LIVE** |
| **Records evidence about AI** | Model checkpoint registry, trust registry and evidence records. [AethersMind](https://aethersmind.com/) is the first model on it | **LIVE** |
| **Hides amounts** | Post-quantum confidential transfers, version 2. Earlier versions are retired | **BUILT**, not live |

**LIVE** means running today. **BUILT** means implemented and tested, not yet in use. **DESIGNED** means specified, in research or development. **PLANNED** means proposed.

## Technical specification

| | Layer 1 | QVM (Layer 2) |
|---|---|---|
| **Purpose** | Ledger, consensus, finality, settlement | Smart contracts and applications |
| **Implementation** | Rust, Substrate runtime | Go, EVM at the osaka fork |
| **State model** | UTXO | Accounts, Merkle-Patricia trie |
| **Signatures** | ML-DSA-87 for coin spends | EIP-155 transactions |
| **Finality** | GRANDPA, with BEEFY and MMR proofs | State root anchored to the Layer 1 about once a minute |
| **Block parameters** | 3.3 second slot target | 30,000,000 block gas limit |
| **Interfaces** | Public RPC and explorer | Ethereum JSON-RPC |
| **Native asset** | QBC, 8 decimals | QBC, bridged one to one |

The [whitepaper](https://qbc.network/docs/whitepaper) is the full specification. Where it and the running code disagree, the code is authoritative.

## The QVM

The QVM is the smart-contract layer. It is written in Go and follows the EVM at the osaka fork.

- **Familiar tools.** It runs unmodified Solidity contracts and works with MetaMask, ethers.js and Foundry over Ethereum JSON-RPC.
- **21 extra opcodes.** 17 for simulated quantum state, VQE, post-quantum signature checks and risk hooks, and 4 for reading AethersMind state.
- **Token standards.** QBC-20, QBC-721 and QBC-1155, compatible with ERC-20, ERC-721 and ERC-1155.
- **Anchored to the Layer 1.** Its state root is submitted to the Layer 1 about once a minute.
- **QBC only.** The only token on the live QVM is QBC, minted by the bridge against coins locked on the Layer 1.

The quantum opcodes simulate quantum state on classical hardware, and that state is not part of the state root. The QVM has not been benchmarked under sustained load.

## Consensus and mining

- **VQE proof.** A miner optimises an 8-qubit circuit against a Hamiltonian derived for that block. The runtime recomputes the result exactly and rejects the block if it fails.
- **What it is not.** The work runs on classical hardware, and the result is an upper bound, not a ground state. The safety of the ledger rests on the validators and GRANDPA finality.
- **Block authoring.** Approved validators author blocks today. VQE-gated single-leader authoring is **DESIGNED**, and its post-quantum leader election is **BUILT**.
- **Outside miners.** **PLANNED**. The miner check is live and admits approved miners only.

## QBC, the currency

| Parameter | Value |
|---|---|
| Maximum supply | 3,300,000,000 QBC |
| Genesis premine | 33,000,000 QBC (1%) |
| Starting reward | 15.27 QBC per mined block |
| Emission | The reward falls by the golden ratio each era of 15,474,020 mined blocks, down to 0.1 QBC |
| Layer 1 fees | Half burned, half to the miner |

## Governance and operations

| Area | Position today |
|---|---|
| **Validators** | Approved, not open to anyone. All are operated by SusyLabs |
| **Runtime upgrades** | Enacted by SusyLabs under a documented key policy |
| **Consensus changes** | Rehearsed first, and never run without a person present |
| **Custody keys** | Never generated by an AI agent, by policy |
| **Releases** | Runtime spec 189 is live, with reproducible node builds |
| **Next** | Spec 190 and multi-party governance are **PLANNED** |

## Security and assurance

| Area | Position today |
|---|---|
| **Coin spends** | Post-quantum: ML-DSA-87 (NIST FIPS 204), bound to the network genesis |
| **Account transactions, block production and finality keys** | Classical. Post-quantum keys are **PLANNED** for spec 190 |
| **Bridge** | Attester committee operated by SusyLabs. Layer 1 releases are capped by escrow and a 24-hour outflow window |
| **Internal review** | Repeated internal red-team passes, including a full bridge review in October 2026 |
| **Third-party audit** | Not done. It is a gate before any value-bearing launch |
| **Independent cryptographer review** | Not done |
| **Vulnerability disclosure** | [Published policy](https://susylabs.com/security) with scope and safe harbour |

## Research

Three public preprints support the design. None is peer reviewed yet, and each states its own limits.

| Paper | Archive |
|---|---|
| [Post-Quantum Confidential Transactions with In-Runtime STARK Verification](https://susylabs.com/papers/pq-confidential-stark) | [10.5281/zenodo.25493428](https://doi.org/10.5281/zenodo.25493428) |
| [Variational Quantum Eigensolver Puzzles as Verifiable Useful-Work](https://susylabs.com/papers/vqe-useful-work-consensus) | [10.5281/zenodo.25502678](https://doi.org/10.5281/zenodo.25502678) |
| [Statistical Zero-Knowledge for Masked-Trace STARKs: A Proof Roadmap](https://susylabs.com/papers/masked-trace-stark-zk-roadmap) | [10.5281/zenodo.25493445](https://doi.org/10.5281/zenodo.25493445) |

## Current limitations

- No outside validator operator. At least three outside operators is a [roadmap](https://susylabs.com/roadmap) criterion.
- No public testnet, and the QVM is not open to outside contracts.
- Nothing on the network verifies AI inference today. AI records are commitments and signed attestations, not proof that a model ran.

## Code and access

- Most source repositories are private while the network is pre-public, and open progressively towards public launch.
- **Papers and reproducible code:** [SusyLabs Research](https://github.com/SusyLabs-Research).
- **Model releases:** [Hugging Face](https://huggingface.co/QuantumAI-Blockchain).
- **Running a node:** [qbc.network/run-a-node](https://qbc.network/run-a-node) explains what joining involves today.

## Contact

- General: info@susylabs.com
- Security reports: security@susylabs.com ([policy](https://susylabs.com/security)). Please do not open a public issue

## Disclosures

This page is technical information, not an offer of securities or tokens and not financial advice. QBC has no market, no guaranteed value and may have little or no value. Statuses reflect whitepaper version 5.3.1 and the SusyLabs network page as read on 29 December 2026.

<sub>© 2026 SusyLabs Pty Ltd · Gold Coast, Australia</sub>
