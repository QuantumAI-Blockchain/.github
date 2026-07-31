<div align="center">

# QuantumAI Blockchain

**The AI-native blockchain.** A post-quantum Layer 1 that trains, serves, and attests a frontier AI model across a decentralised network, where the work of intelligence and the work that secures the chain are the same work.

Native asset: **QBC**. &nbsp;·&nbsp; Built by **[SusyLabs](https://susylabs.com)**. &nbsp;·&nbsp; The AI is **[AethersMind](https://aethersmind.com)**.

[**qbc.network**](https://qbc.network) &nbsp;·&nbsp; [**aethersmind.com**](https://aethersmind.com) &nbsp;·&nbsp; [**susylabs.com**](https://susylabs.com) &nbsp;·&nbsp; [**Hugging Face**](https://huggingface.co/QuantumAI-Blockchain)

![Layer 1](https://img.shields.io/badge/L1-Substrate%20%C2%B7%20post--quantum-c5a760) ![Consensus](https://img.shields.io/badge/consensus-VQE%20proof--of--thought-83aa89) ![Model](https://img.shields.io/badge/model-aether--v7.2--unified-blue) ![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

---

## What this is

QuantumAI Blockchain is a Layer 1 designed from genesis so that AI **training, inference, and verification are first-class on-chain activities**, not an application bolted on top. The chain is post-quantum from consensus to wallet, its consensus rewards useful scientific computation rather than raw hashing, and the AI model it serves is an on-chain object: its identity is attested on chain, its weights are released publicly, and its improvement is trained by a decentralised network of ordinary machines and finalised with the same guarantees as a token transfer.

The goal is direct: a frontier AI model that no single company owns, trained and served across thousands of independent nodes, with the payment and the proof of correct work settled on chain. Bitcoin proved money without a central bank. We are building intelligence without a central owner.

Every claim below is graded **designed / built / live** and never presented as more than it is. Live metrics are shown at [qbc.network](https://qbc.network); figures in this document are dated snapshots.

---

## The stack

### Layer 1 · Post-quantum chain &nbsp;`live`

A Substrate chain secured against classical and quantum adversaries alike.

- **Post-quantum cryptography**: ML-DSA-87 (CRYSTALS-Dilithium5, NIST FIPS 204 Level 5) block signatures, ML-KEM-768 (Kyber) encrypted P2P, Poseidon2 for zero-knowledge circuits.
- **Useful-work consensus**: each block is sealed by a variational quantum eigensolver problem (Proof-of-SUSY-Alignment). Miners are paid for solving quantum chemistry, not for burning electricity on hashes.
- **VQE-gated single-leader authoring**: a post-quantum ticket-SSLE election picks one leader per height over a stake-weighted PQ-VRF sortition set, enforced at author, runtime, and peer layers. This is the structural change that lifts the fixed-committee ceiling toward thousands of authors.
- **Finality**: GRANDPA deterministic finality with a BEEFY and MMR proof layer for light clients and bridges.
- Post-quantum confidential transfers (shielded, browser-signed) are live.

*Snapshot: `spec_version 172`, continuous block height ~1.75M, five nodes across four machines. Live figures at qbc.network.*

### Layer 2 · QVM &nbsp;`live`

The Quantum Virtual Machine: an EVM-compatible execution layer (Go, chain ID 3303) extended with quantum opcodes and a compliance engine, running a permissionless governance contract stack. Standard Ethereum tooling works against it.

### Layer 3 · AethersMind &nbsp;`live`

The on-chain AI. **aether-v7.2-unified** is a frozen Qwen2.5-7B base plus a ten-expert Sephirot mixture-of-experts adapter, served in-process, with its identity (a hash over the base, the adapter, the tokenizer, and config) committed on chain and its weights released on Hugging Face.

- **Decentralised training, paid per contribution**: a fleet of consumer GPUs trains improvements into the served model with DiLoCo. An epoch is only finalised, and only rewarded, if it passes an independent held-out evaluation; a regressing or poisoning round is rolled back and pays nothing.
- **Knowledge fabric**: millions of content-addressed vectors ground every answer with retrieval, reranked before generation.
- **A consciousness probe**: an integrated-information metric (Φ) read from the served model's own attention, mirrored on chain.

*Snapshot: aether-v7.2-unified, 5.6M+ knowledge vectors, weights public on Hugging Face.*

### The frontier · Decentralised serving of a giant model &nbsp;`built, not live`

A stack to serve a **2.8-trillion-parameter open Mixture-of-Experts** (Kimi-K3 class) across ordinary **12GB consumer GPUs**, paid per token on chain, owned by no one. The model is sharded by layer across volunteer nodes; a token hops node to node; each hop is signed and settled against an on-chain proof. The primitives (a 4-bit MXFP4 codec, sparse expert dispatch, the layer pipeline, per-layer Merkle verify-before-load, per-hop settlement, redundancy and reroute) are built and hardened. It is not live: it needs the weights mirrored and a fleet of volunteer nodes. The engineering is public: [serving a frontier MoE on 12GB GPUs](https://qbc.network/blog/serving-a-frontier-moe-on-12gb-gpus).

---

## AethersMind

**[aethersmind.com](https://aethersmind.com)** is the AI product: a public AI whose evolution you can verify. Use it, inspect the model behind it, and check every claim on chain. AethersMind is the model that Layer 3 trains and serves, and the interface most people meet the network through.

## SusyLabs

**[susylabs.com](https://susylabs.com)** is the research and engineering lab that builds QuantumAI Blockchain and AethersMind. Its work spans post-quantum cryptography, decentralised training, and useful-work consensus. Everything above the code (naming, honesty standards, model-release law, security posture) is governed by the SusyLabs Operating Manual.

---

## Why it is different

- **Post-quantum, end to end.** Signatures, key exchange, VRF, and confidential transactions are all quantum-resistant today, not on a migration roadmap.
- **Consensus that does something.** Block production is variational quantum computation, designed to pair with the on-chain AI attestation loop.
- **The model is on-chain.** Attested, versioned, and released, so the "the blockchain tracks the mind" claim is checkable rather than rhetorical.
- **Decentralised and incentivised.** The network trains the model today and is built to serve it next, with nodes paid for the work they can prove they did.
- **Honest by construction.** Claims are graded designed / built / live, and every headline links to an independent check.

---

## Repositories

| Repository | Language | Layer | What it is |
|---|---|---|---|
| [`substrate-node`](https://github.com/QuantumAI-Blockchain/substrate-node) | Rust | L1 | The Substrate chain: pallets, PQ crypto, VQE mining, finality |
| [`qubitcoin-qvm`](https://github.com/QuantumAI-Blockchain/qubitcoin-qvm) | Go | L2 | EVM-compatible VM with quantum opcodes (chain 3303) |
| [`solidity-contracts`](https://github.com/QuantumAI-Blockchain/solidity-contracts) | Solidity | L2 | Governance, reward, and serving-economy contracts |
| [`qubitcoin-aether`](https://github.com/QuantumAI-Blockchain/qubitcoin-aether) | Rust | L3 | AethersMind: the in-process model, training, and serving |
| [`aether-cli`](https://github.com/QuantumAI-Blockchain/aether-cli) | Rust | L3 | One-command onboarding to train, verify, or serve |
| [`aether-seeder`](https://github.com/QuantumAI-Blockchain/aether-seeder) | Rust | L3 | Distributed knowledge-fabric ingestion |
| [`qubitcoin-frontend`](https://github.com/QuantumAI-Blockchain/qubitcoin-frontend) | TypeScript | App | qbc.network: explorer, wallet, dashboards |
| [`aethersmind-frontend`](https://github.com/QuantumAI-Blockchain/aethersmind-frontend) | TypeScript | App | aethersmind.com: the chat-first AI product |
| [`dilithium-wasm`](https://github.com/QuantumAI-Blockchain/dilithium-wasm) | Rust | Crypto | Client-side ML-DSA for the browser wallet |
| [`qbc-pq-confidential`](https://github.com/QuantumAI-Blockchain/qbc-pq-confidential) | Rust | Crypto | Post-quantum confidential-transaction STARK proofs |
| [`api-gateway`](https://github.com/QuantumAI-Blockchain/api-gateway) · [`blockchain-indexer`](https://github.com/QuantumAI-Blockchain/blockchain-indexer) · [`rust-p2p`](https://github.com/QuantumAI-Blockchain/rust-p2p) | Rust | Infra | Gateway, indexer, and libp2p networking |

---

## Run a node

Join the network with the hardware you already own, and earn QBC for the work you can prove you did. Pick a role at **[qbc.network/run-a-node](https://qbc.network/run-a-node)**: train the model from a GPU (paid from the live reward pool today), secure the chain as a validator, or serve a slice of the frontier model when the fleet opens.

---

## Status and honesty

The chain has run continuously since its mainnet fork. Public, value-bearing launch is gated on items SusyLabs states openly: a custody re-key off the founding keys, a third-party audit, and a real large-scale testnet. We do not claim launch-readiness before those close, and we do not present built work as live. When the frontier model goes live, we will show the block, the root, and the tokens, and you will be able to check every one.

<div align="center">

**MIT licensed.** &nbsp;·&nbsp; [qbc.network](https://qbc.network) &nbsp;·&nbsp; [aethersmind.com](https://aethersmind.com) &nbsp;·&nbsp; [susylabs.com](https://susylabs.com) &nbsp;·&nbsp; info@susylabs.com

</div>
