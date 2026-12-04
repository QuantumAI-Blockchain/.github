<div align="center">

# SusyLabs

**Independent, model-agnostic AI trust and verification infrastructure, built on post-quantum cryptography (ML-DSA-87, NIST FIPS 204).**

SusyLabs Pty Ltd · Gold Coast, Australia

[susylabs.com](https://susylabs.com/) · [qbc.network](https://qbc.network/) · [aethersmind.com](https://aethersmind.com/) · [Orchestrator](https://susylabs.com/orchestrator) · [Hugging Face](https://huggingface.co/QuantumAI-Blockchain)

![Coin spends](https://img.shields.io/badge/coin%20spends-ML--DSA--87%20(FIPS%20204)-c5a760)
![Finality](https://img.shields.io/badge/finality-GRANDPA-83aa89)
![QVM](https://img.shields.io/badge/QVM-chain%20ID%203303-6c8ebf)
![Status](https://img.shields.io/badge/claims-graded%20LIVE%20%2F%20BUILT%20%2F%20DESIGNED%20%2F%20PLANNED-555555)

</div>

---

SusyLabs is an Australian technology and intellectual property company. We build **model-agnostic infrastructure that lets any AI system establish identity, provenance, verification and settlement, whoever built the model.** Beside that infrastructure we run an applied AI engineering service, **Orchestrator**, which is being piloted inside our own trade business, **Tensor Plumbing**.

This GitHub organisation is the home of SusyLabs' engineering: the **QBC network** (QuantumAI Blockchain), the **AethersMind** reference AI, and the **Orchestrator** agent framework.

> **Where this stands today:** a live, governed network (approved validators) records and finalises provenance commitments for **one reference AI**. Verification of other providers' AI is the roadmap. All validators are currently operated by SusyLabs. QBC coin spends are signed with ML-DSA-87 (NIST FIPS 204); block production and finality keys are classical today, and moving them to post-quantum keys is designed.

### How to read this page

Every claim is graded, and none is presented as more than it is.

| Label | Meaning |
|---|---|
| **LIVE** | Running in public today |
| **BUILT** | Implemented and tested, not yet in public use or not yet enforced |
| **DESIGNED** | Specified, in research or development |
| **PLANNED** | Proposed work, not started or not yet specified |

Live figures are at [qbc.network](https://qbc.network/). Numbers on this page are dated snapshots.

---

## The problem

AI systems ask to be trusted. Few can be checked. As AI acts with more autonomy, five questions keep coming back, and today each is usually answered by the company that built or ran the model:

1. **Identity**: Which model, and which version of it, is this?
2. **Execution verification**: Did that model actually produce this output?
3. **Provenance**: Where did a model, checkpoint or output come from, and what changed along the way?
4. **Accountability**: When something is disputed, is there a record neither side controls?
5. **Settlement**: How are the people who contribute compute, data or checking work paid, by rules everyone can inspect?

## How the pieces fit

The company builds the infrastructure. The network runs it. Our own AI demonstrates it. Other AI systems are who it is for.

| # | Layer | Role |
|---|---|---|
| 01 | **SusyLabs Pty Ltd**: the company | Researches, engineers and commercialises the infrastructure |
| 02 | **QBC network** (QuantumAI Blockchain): the network | Consensus, cryptographic commitments, provenance, model coordination and settlement |
| 03 | **Aether / AethersMind**: the reference implementation | Our own AI, run on the infrastructure as an internal reference and public demonstration. Never a dependency for other AI systems |
| 04 | **External AI ecosystem**: potential users | e.g. Claude, OpenAI models, Gemini, Llama, local models. *Examples only: no relationship exists with any of them, and none uses the infrastructure today* |

---

## QBC network · a governed Layer 1 for AI identity, provenance and settlement

[qbc.network](https://qbc.network/) · chain ID 3303

The network records and finalises cryptographic commitments about AI models: which model, which checkpoint, and what was committed when. It is designed to serve any model; today it serves one.

| Component | Status | Limitation |
|---|---|---|
| Governed Layer 1 (approved validators), six nodes *(snapshot 13 Nov 2026)* | **LIVE** | All nodes operated by SusyLabs, on three machines |
| GRANDPA finality | **LIVE** | Four voters; two keys on one machine |
| ML-DSA-87 (NIST FIPS 204) signatures on QBC coin spends | **LIVE** | No third-party audit. Block production and finality keys are classical today; moving them to post-quantum keys is designed |
| VQE-gated single-leader authoring (a VQE-gated proof in each block) | **LIVE** | The circuit cannot reach the ground state; safety rests on validators and finality |
| Post-quantum leader election | **BUILT** | Not assigning slots; fallback authoring in use |
| Post-quantum confidential transfers | **LIVE** | Internal review only |
| QVM: EVM-compatible contract layer, 135 contracts *(snapshot 13 Nov 2026)*, anchored to the L1 | **LIVE** | Single sequencer; single trusted anchor submitter |
| Model checkpoint registry | **LIVE** | One model, one lineage; only validators may submit |
| Per-block commitments to AethersMind's state | **LIVE** | Self-attested: signed by company keys from an unauthenticated feed |
| Proof-of-Thought commitments | **BUILT** | Not yet enforced |

Explore it: Explorer · QVM · browser wallet · dashboard · docs, all at [qbc.network](https://qbc.network/).

## AethersMind · the reference AI

[aethersmind.com](https://aethersmind.com/)

A working AI whose model identity and training record are committed to a public network, and the one AI the QBC network records today, which makes it the working example of what the network does.

- **Served model:** `aether-v7.2-unified`: one tracked model, its hash recorded on chain.
- **Grounding:** answers are grounded in a retrieval fabric whose roots are committed on chain.
- **Training:** multi-worker training (Aether-Net) has run on company machines and updated a small adapter; it is paused while the base model is replaced. No outside contributor yet.
- **Releases:** [Hugging Face](https://huggingface.co/QuantumAI-Blockchain).
- **Agents on the reference AI:** **PLANNED**.

## The three pillars · today and next

| Pillar | Today | Next (planned) |
|---|---|---|
| **Verifiable execution**: can a third party check what an AI did? | **LIVE:** signed attestations (evidence level L2) for one reference AI, signed by SusyLabs-operated keys. Proof-of-Thought built, not enforced. Nothing verifies inference today. | Receipts for any model at L1 and L2, starting with an external-model demonstrator with no AethersMind code in its path |
| **Verifiable evolution**: can anyone trace how a model changed? | **LIVE:** checkpoint registry for one lineage, validator-only submission. Release process (evaluate, card, weights, attest, announce) run twice, by hand. | Open model identity registry: any account registers a namespace; checkpoints carry a parent pointer, evaluation hash and model-card hash |
| **Verifiable economics**: can the people doing the work be paid by inspectable rules? | **LIVE:** epoch settlement at trivial scale, to company addresses. No outside contributor has been paid. | Settlement keyed by model and registrant, fees for receipts and registration, validators not operated by SusyLabs |

### Proposed architecture

*Conceptual integration, not a feature claimed as live.*

```
01 AI model / inference provider        LIVE: AethersMind        PLANNED: other models
        │  model output
02 Cryptographic inference verification PLANNED (e.g. a zkML prover; third-party provers exist as prototypes)
        │  proof of execution
03 QBC verification and consensus       LIVE: consensus + model identity (one model)   PLANNED: proof verification
        │  independent network verification
04 Permanent verification record        LIVE: commitments        PLANNED: full verification record
        │  a record anyone can check
05 QBC settlement and incentives        LIVE: small scale, company addresses only      PLANNED: open settlement
```

Roadmap: milestones **M1 to M6**, all planned, with acceptance criteria and risks: [susylabs.com/roadmap](https://susylabs.com/roadmap).

---

## Products in development

| Product | Status |
|---|---|
| **Attesva**: graded evidence about what an AI did, anchored on the QBC network | **DESIGNED**, in build. No users, pilots or sign-ups |
| **QV wallet**: desktop custody and governance console for validators and institutions | **BUILT**. Test releases for internal use only |

## Orchestrator · applied AI engineering, piloted at Tensor Plumbing

[susylabs.com/orchestrator](https://susylabs.com/orchestrator) · Status: **BUILT**

Orchestrator is SusyLabs' applied AI service: agents engineered around a business's own operation and shipped to the client's own GitHub repository from commit one, owned by the client indefinitely. It sits beside the verification infrastructure, not inside it.

- **Framework:** Rust + Tokio, single static binary, MCP-ready tools, memory, evaluation and observability built in.
- **Models:** Anthropic, OpenAI or local models via Ollama, swapped by changing one line of TOML.
- **Commercials:** cost-price, no lock-in, no required retainer.

### The pilot: Tensor Plumbing

[Tensor Plumbing](https://tensorplumbing.com/) is SusyLabs' own licensed plumbing and gas business on the Gold Coast. It is where Orchestrator is proven before it is sold: **four agents are built and running in shadow mode inside Tensor Plumbing's ServiceM8 account.** No paying client has been served yet.

| Agent | What it does |
|---|---|
| **After-hours receptionist** | Missed call → qualifies the caller, books the job into ServiceM8, texts a confirmation |
| **Quote drafter** | Notes and site photos → a drafted quote against the price book, on the right job, ready to check and send |
| **Invoice chaser** | Finished and unpaid → scheduled, polite follow-ups |
| **Review and win-back** | Job complete → review request, then later reactivation |

More: [Orchestrator for ServiceM8](https://susylabs.com/orchestrator/servicem8). *ServiceM8 is a third-party product; SusyLabs is not affiliated with, endorsed by or a partner of ServiceM8.*

---

## Code and access

- Most source repositories are private while the network is pre-public, and open progressively towards public launch.
- Published today: the live products at [qbc.network](https://qbc.network/) and [aethersmind.com](https://aethersmind.com/), model releases on [Hugging Face](https://huggingface.co/QuantumAI-Blockchain), and engineering write-ups on the [SusyLabs blog](https://susylabs.com/blog).
- **SDKs:** a Python SDK exists and is being rebuilt; it is out of date and covers the reference AI only.
- **Run a node:** what joining involves today: [qbc.network/run-a-node](https://qbc.network/run-a-node).

## Work with us

**Availability.** Nothing in the infrastructure is offered to users yet: there are no customers, pilots or design partners. Attesva will not be offered to anyone until it is complete.

**Orchestrator.** If your business runs on repeat admin, book a 30-minute call via [susylabs.com/orchestrator](https://susylabs.com/orchestrator).

📮 [info@susylabs.com](mailto:info@susylabs.com) · [Investors](https://susylabs.com/investors) · [Security](https://susylabs.com/security)

## Status and honesty

The base is real and it is small. Public, value-bearing launch is gated on items we state openly: a custody re-key off the founding keys, a third-party audit and a real large-scale testnet. We do not claim launch-readiness before those close, and we do not present built work as live. There are no customers yet for the infrastructure, and we will say so until there are.

<sub>© 2026 SusyLabs Pty Ltd · Gold Coast, Australia · QBC has no market, no guaranteed value and may have little or no value. Named AI providers are examples only; no relationship exists with any of them.</sub>
