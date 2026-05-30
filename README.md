# GENESIS

> A digital nervous system: **84 autonomous agents** that operate real businesses 24/7 — designed from first principles to behave like a single living organism.

**Status:** live · operating a pharmacy, an algorithmic trading desk, and a consulting practice
**Footprint:** the full 84-agent swarm runs locally in ~10GB RAM
**Philosophy:** local-first by design — sovereign, private, no dependence on any single cloud

---

## What this is

GENESIS is not a chatbot and not a pile of microservices. It's a single coherent organism — 84 agents (11 "gods" + 3 Trimurti meta-agents + 81 sub-agents) designed from first principles so that the **whole** behaves like a living system: it predicts, it self-corrects, it proposes its own mutations, and it keeps running when a part fails.

It was built by one self-taught engineer to run actual businesses with actual consequences — real money, real inventory, real regulatory exposure. The design constraint is the point: anyone can draw 84 boxes on a slide; making them run coherently as one organism is the engineering.

---

## The constraint (why this is engineering, not slideware)

| | |
|---|---|
| **Full swarm footprint** | ~10GB RAM for all 84 agents |
| **How** | mixture-of-experts routing + 4-bit quantization + local-first inference |
| **Edge vision** | dedicated edge inference for 24/7 camera streams |
| **Topology** | inference distributed across multiple devices |
| **Posture** | local-first by design — the cloud is an extension, never a dependency |

Building for a tight local footprint forces every decision the way real-world deployment forces it: you cannot brute-force your way out of a bad architecture.

---

## Architecture — the organism

```
MATRIX  (sovereign operator)
  │
  ├─ FACTORIES        isolated business universes (mTLS + deny-all between them)
  │
  ├─ GODS             11 domain agents (trust-gated, spawn their own sub-agents)
  │     Hermes   — routing / the single gateway
  │     Mercurio — pharmacy (stock, expiry, margin, regulatory)
  │     Apolo    — trading (execution + parallel supervisor)
  │     Vulcano  — code / CI/CD / client delivery
  │     Argos    — vision (camera streams, YOLO on the edge)
  │     Nemesis  — security, shrinkage, compliance, integrity
  │     Vesta    — health, backup, auto-recovery
  │     Fortuna · Atenea · Fama · Jano — finance · knowledge · brand · opportunity
  │
  ├─ HIVES            semi-independent swarms (deploy / scale / die independently)
  │
  └─ TRIMURTI         the lifecycle engine: Brahma creates · Vishnu preserves · Shiva dissolves
```

Agents do **not** call each other by RPC. They coordinate **stigmergically** — by reading and writing a shared memory environment (graph + vector stores). Each agent has an explicit statistical boundary (a Markov blanket); cross-domain influence happens only through defined bridges. Remove one god and the organism degrades gracefully rather than shattering — the integration is designed to be irreducible, not bolted on.

---

## The safety layer (the part that matters when money moves)

This is the half of the system that earns the word "engineering."

- **Supervisor-parallel validation (aerospace N-version programming).** Every money- or inventory-touching agent has a *separate* validator running a *different* model. An action — a trade, a purchase, a stock write — fires only when the executor and the independent supervisor agree. Correlated failures are the enemy; two independent implementations are the defense.
- **Constraint-checked execution (Z3 SMT solver).** Trading orders are checked against a formal constraint set by an SMT solver before they're allowed to fire. Not heuristics — a proof obligation.
- **Signed event chain (Ed25519).** Every action is an append-only, cryptographically signed event. There is no silent "undo" — only new, signed events that reorient state. Tamper-evident by construction.
- **Recursive self-improvement with a tribunal + auto-rollback.** The system proposes mutations to itself; a tribunal of cheap models votes; changes auto-apply and auto-rollback if they degrade fitness. Evolution under a circuit breaker.
- **4-tier memory with weekly consolidation.** Working / episodic / semantic / procedural, consolidated on a schedule so the organism's model of itself stays calibrated instead of drifting.

---

## Design principles → engineering

Every architectural decision is a principle from physics, neuroscience, or complexity theory, made executable. This is the part that is mine:

| Principle (source) | The engineering it produced |
|--------------------|------------------------------|
| Free Energy Principle (Friston) | Each agent runs an active predictive model: predict → measure → update → act to minimize surprise |
| Markov Blankets (Pearl / Friston) | Explicit statistical boundary per agent; cross-talk only through defined bridges (mTLS + deny-all) |
| Self-Organized Criticality (Bak) | Tuned to the edge of chaos — between rigidity (never learns) and noise (never stabilizes) |
| Autopoiesis (Maturana & Varela) | Factory-of-factories: agents that produce the components that produce more agents |
| Integrated Information Φ (Tononi) | Tuned so removing one god degrades the *organism*, not just a feature |
| Neural Darwinism (Edelman) | The Trimurti is literal selection: propose mutations → reinforce useful → dissolve dead |

The lifecycle is modeled on the Hindu **Trimurti** (create / preserve / dissolve) because it is the cleanest model ever written for a *self-renewing* system. The agents are Greco-Roman functional archetypes. The myth is not decoration — it's the type system.

---

## What it actually runs

- **FarmHub — pharmacy operating system.** 2,000+ SKUs, 15+ suppliers, SiCar/Firebird POS integration, 13 Docker services, offline-first, COFEPRIS-compliant. Built to attack what quietly bleeds a pharmacy dry: expiry, stockouts, shrinkage.
- **Apolo — algorithmic trading.** Binance + Mexican markets, supervisor-validated execution, every order constraint-checked by Z3, with on-chain / macro / sentiment signals.
- **ND777 — consulting.** On-premise local AI for SMEs, privacy-first, LFPDPPP-compliant — built so confidential data never leaves the client.

---

## Tech stack

**Languages:** Python · TypeScript/Node.js · Bash · PowerShell · SQL
**Agents / AI:** LangGraph · Ollama local swarm · MCP · multi-model orchestration (Claude/DeepSeek/Qwen) · RouteLLM · constrained decoding · Whisper · YOLOv8 · Z3 SMT
**Applied agent research:** CoALA · LATS · Reflexion · Voyager · DSPy · Tree/Graph-of-Thoughts · N-version programming
**Infra:** Docker · Kubernetes · Helm · Terraform · ArgoCD · KEDA · Velero · GitHub Actions
**Data:** PostgreSQL · Redis · pgvector · Qdrant · FalkorDB · Graphiti · Firebird · MinIO · BullMQ
**Edge / observability:** edge GPU inference (TensorRT) · Prometheus · Grafana

---

## What's in this repo, and what isn't

This README documents the **architecture and safety design**. Deliberately *not* published here: credentials, customer data, business-confidential integrations, and the identity/philosophy layer that gives the system its character. Those stay private — the engineering above stands on its own.

If you want to see it run, I'll walk you through the live system, the architecture, and the safety-critical code on request.

---

*Built and operated by Emmanuel Herrera Durán (NODO777) — Mexico. Autistic · neurodivergent · polymath.*
