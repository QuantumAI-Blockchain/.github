# QuantumAi Blockchain

A post-quantum Layer 1 chain whose consensus pays validators for variational
quantum chemistry computation, whose runtime carries a Rust+candle generative
model as an on-chain object, and whose Layer 2 hosts a 46-contract
permissionless governance stack. Native asset is Qubitcoin (QBC).
Chain ID 3303.

The chain has been live continuously since mainnet-fork at block 208,680. We
are in a pre-public phase: validator candidacy is open at the runtime level,
but the active authority set is still the three founding validators authoring
under Aura. Public infrastructure rollout (bonded validator set, BABE
hardfork, public RPC, bridge release path) is in progress.

Website: [qbc.network](https://qbc.network). License: MIT.

## Status, 21 May 2026

Substrate runtime sits at `spec_version 120`, finalised in a single-block
sudo upgrade earlier today. The upgrade dropped four permissionless pallets
into the runtime:

| Pallet | Purpose | Threshold |
|---|---|---|
| `pallet-qbc-staking` | Bond, validate, nominate (up to 16), chill, unbond | 100 QBC bond minimum; 10,000 QBC to validate |
| `pallet-qbc-election` | Submit elected validator sets | Rejects sets smaller than `MinAuthoritySetSize = 10` |
| `pallet-qbc-offences` | Report equivocation and unresponsiveness | Cryptographic proof |
| `pallet-qbc-qvm-committee` | Signed state-root attestation with dispute window | 5,000 QBC bond; 55-minute dispute |

Anyone can call `qbcStaking.bondStake` and `validate`. The Aura-to-BABE
consensus swap (`spec_version 121`) becomes operationally safe once ten
distinct accounts are bonded, which is in turn gated on third-party
validator infrastructure provisioning.

Forty-six Solidity contracts are deployed on chain 3303 under permissionless
governance. The Phase 2 cutover handed every governor to `UpgradeGovernorV2`,
rotated kernels (where applicable) to `AttesterRegistry`, and transferred the
proxy administrator with a 48-hour minimum timelock. Ten Sephirot contracts
enforce cross-domain gating: Malkuth refuses to seal a reasoning cycle unless
Keter has an active goal and Gevurah has not vetoed.

Aether Mind has two published checkpoints. `aether-v5.2-lora` is a
Qwen2.5-7B LoRA fine-tune, the first completed training run.
`aether-mind-v6.2` is a 558.5M-parameter Rust+candle native generator with
Natively Sparse Attention over ten Sephirot heads, BF16 weights with F32
numerical-stability casts, distilled from a frozen Qwen2.5-0.5B teacher
under hybrid KL+CE loss. v6.2 sits at 8.43 nats per token held-out
cross-entropy. This is a pipeline release, not a quality release; the
7B-scale distillation is queued for rented A100s.

Not yet live: the BABE hardfork, the FROST DKG ceremony for the bridge
release path, the universal EOA-burn ceremony, and the public launch
announcement. Each is gated on the one before it.

## Architecture

```
       qbc.network                Next.js 16, React 19, Tailwind 4.
            |
       Layer 3: Aether Mind       Rust + candle generator, around 62K LOC.
            |                     Every training epoch finalises on chain
            |                     with weight Merkle root, gradient hash,
            |                     IPFS CID, and held-out loss.
            |
       Layer 2: QVM               Go EVM. 155 standard opcodes plus 10
            |                     quantum and 2 AI opcodes. Forty-six
            |                     contracts deployed.
            |
       Layer 1: Substrate         Eleven FRAME pallets including the four
                                  permissionless additions above.
                                  Dilithium5 signatures (NIST Level 5).
                                  8-qubit VQE mining via Qiskit.
                                  Three-and-a-third-second blocks.
                                  Phi-halving emission, 3.3B max supply.
```

The frontend renders state from all three layers via ethers.js v6 and a
WebSocket subscription to substrate events. The agent stack (eleven
autonomous Rust agents) runs on a separate host and is independent of
consensus.

## Repositories

The org currently holds twenty-five repositories. Some are private during
the pre-public phase; if a link below returns 404 for you, that is
expected.

### Protocol

| Repository | Description | Language |
|---|---|---|
| [substrate-node](https://github.com/QuantumAI-Blockchain/substrate-node) | Primary Layer 1. Eleven FRAME pallets, Kyber P2P, Poseidon2 ZK hashing | Rust |
| [qubitcoin-qvm](https://github.com/QuantumAI-Blockchain/qubitcoin-qvm) | Go production QVM. EVM compatible plus quantum opcodes | Go |
| [qubitcoin-aether](https://github.com/QuantumAI-Blockchain/qubitcoin-aether) | Aether Mind. Rust+candle native generator, twenty-plus crates | Rust |
| [solidity-contracts](https://github.com/QuantumAI-Blockchain/solidity-contracts) | Verified contract source. Tokens, bridges, QUSD, governance, Aether stack | Solidity |
| [stratum-server](https://github.com/QuantumAI-Blockchain/stratum-server) | Stratum v2 pool server for VQE quantum mining | Rust |
| [rust-p2p](https://github.com/QuantumAI-Blockchain/rust-p2p) | libp2p 0.56 daemon. Gossipsub, Kademlia, gRPC bridge | Rust |
| [aikgs-sidecar](https://github.com/QuantumAI-Blockchain/aikgs-sidecar) | AI Knowledge Graph gRPC service. Contributions, bounties | Rust |
| [dilithium-wasm](https://github.com/QuantumAI-Blockchain/dilithium-wasm) | Client-side Dilithium WASM for browser wallet key generation | Rust |

### Application

| Repository | Description | Language |
|---|---|---|
| [qubitcoin-frontend](https://github.com/QuantumAI-Blockchain/qubitcoin-frontend) | qbc.network. Explorer, Aether chat, wallet, /blog | TypeScript |
| [qubitcoin-node](https://github.com/QuantumAI-Blockchain/qubitcoin-node) | REST and JSON-RPC API compatibility layer (does not mine) | Python |
| [qubitcoin-qusd](https://github.com/QuantumAI-Blockchain/qubitcoin-qusd) | QUSD stablecoin. Fractional reserve with multi-chain peg keeper | Python |
| [qbc-agent-stack](https://github.com/QuantumAI-Blockchain/qbc-agent-stack) | Eleven autonomous agents (social, security, trading, deployment) | TypeScript |
| [qbc-exchange](https://github.com/QuantumAI-Blockchain/qbc-exchange) | Production matching engine, microsecond latency | Rust |
| [qbc-launchpad](https://github.com/QuantumAI-Blockchain/qbc-launchpad) | Token launch platform for QBC ecosystem | TypeScript |
| [qubitcoin-telegram-bot](https://github.com/QuantumAI-Blockchain/qubitcoin-telegram-bot) | @AetherTreeBot Telegram interface to Aether Mind | TypeScript |

### Content and documentation

| Repository | Description |
|---|---|
| [qbc-blog](https://github.com/QuantumAI-Blockchain/qbc-blog) | Content repository for [qbc.network/blog](https://qbc.network/blog). Markdown with strict frontmatter |
| [whitepaper](https://github.com/QuantumAI-Blockchain/whitepaper) | Technical whitepapers (blockchain, QVM, Aether Mind, economics) |
| [docs](https://github.com/QuantumAI-Blockchain/docs) | Developer documentation, SDK guides, API reference |
| [improvement-proposals](https://github.com/QuantumAI-Blockchain/improvement-proposals) | QIPs. Formal proposal process for protocol changes |
| [audit-protocol](https://github.com/QuantumAI-Blockchain/audit-protocol) | Security audit framework and formal verification approach |

### Operations

| Repository | Description |
|---|---|
| [monitoring](https://github.com/QuantumAI-Blockchain/monitoring) | Prometheus + Grafana + Loki stack |
| [qubitcoin-tests](https://github.com/QuantumAI-Blockchain/qubitcoin-tests) | End-to-end test suite |
| [Public](https://github.com/QuantumAI-Blockchain/Public) | Public assets (logos, images) |

## Protocol constants

| Constant | Value |
|---|---|
| Mainnet chain ID | 3303 |
| Testnet chain ID | 3304 |
| Block time | 3.3 seconds |
| Initial block reward | 15.27 QBC |
| Halving cadence | golden ratio (phi-halving, approximately 1.618 years) |
| Maximum supply | 3,300,000,000 QBC |
| Genesis premine | 33,000,000 QBC (allocated at block 0) |
| Token decimals | 8 (wQBC, wQUSD) |
| Substrate spec version | 120 (as of 2026-05-21) |
| Mining | 8-qubit VQE on substrate |
| Signatures | CRYSTALS-Dilithium5 (NIST Level 5, mode 5) |
| P2P encryption | ML-KEM-768 with AES-256-GCM session keys |
| EVM opcodes | 155 standard, 10 quantum, 2 AI |
| Contracts deployed | 46 (chain 3303, permissionless governance) |
| Aether Mind size | 558.5M parameters (v6.2), 8.43 nats/token held-out CE |

## Stack

| Layer | Technology |
|---|---|
| L1 substrate node | Rust (Substrate SDK 0.57, FRAME 45.1) |
| L1 API compatibility | Python 3.12 + FastAPI |
| L2 QVM | Go (production) plus Python (prototype) |
| Quantum engine | Qiskit (VQE, parameterised Hamiltonians) |
| Post-quantum crypto | pqcrypto (Dilithium5, ML-KEM-768) |
| Aether Mind | Rust + candle 0.10 (CPU, CUDA, Metal) |
| Frontend | React 19, Next.js 16, TailwindCSS 4, Three.js |
| Smart contracts | Solidity 0.8.x with OpenZeppelin |
| Database | CockroachDB v25.2.12 |
| Content storage | IPFS (Kubo) |
| Monitoring | Prometheus, Grafana, Loki |

## Reproducing the chain

Documentation for running an operator node lives in
[qubitcoin-node](https://github.com/QuantumAI-Blockchain/qubitcoin-node).
A new validator should not fresh-sync. The production genesis hash
(`0x4c599a...`) does not deterministically reproduce from current source;
new nodes must rsync the database from an existing validator. The
recovery runbook documents the procedure.

Substrate node build:

```bash
git clone https://github.com/QuantumAI-Blockchain/substrate-node.git
cd substrate-node
SKIP_WASM_BUILD=1 cargo build --release
```

For the public-edge JSON-RPC, point your wallet at `https://qbc.network/rpc`
(MetaMask compatible, chain ID 3303).

## Reading the chain

| Endpoint | Purpose |
|---|---|
| [qbc.network](https://qbc.network) | Site, dashboard, /aether chat, /explorer, /blog |
| [qbc.network/blog](https://qbc.network/blog) | Engineering notes and release reports |
| [api.qbc.network](https://api.qbc.network) | REST and JSON-RPC node endpoints |
| [qvm.qbc.network/jsonrpc](https://qvm.qbc.network/jsonrpc) | QVM EVM JSON-RPC |
| [huggingface.co/QuantumAI-Blockchain](https://huggingface.co/QuantumAI-Blockchain) | Aether Mind model checkpoints |

## Contact

Email: info@qbc.network. License: MIT across all code repositories. Whitepaper
and prose content under CC BY 4.0 unless a specific document overrides.
