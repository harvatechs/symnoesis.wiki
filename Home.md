# Symnoesis (SYMN-01) Knowledge Base & Research Wiki

> **"Measure the relationship, not just the model."**  
> An open normative specification and computational framework for evaluating long-term human–AI interaction, cognitive agency, and systemic symbiosis.

---

## 🧭 Navigation & Quick Access

- 🌐 **Live Research Portal & Interactive Map:** [harvatechs.github.io/symnoesis](https://harvatechs.github.io/symnoesis/)
- 📄 **Normative Specification:** [`spec/SPEC.md`](https://github.com/harvatechs/symnoesis/blob/main/spec/SPEC.md)
- ⚙️ **Reference Configuration:** [`spec/config/symn-01.v0.1.yaml`](https://github.com/harvatechs/symnoesis/blob/main/spec/config/symn-01.v0.1.yaml)
- 📦 **Monorepo Packages:**
  - Python Implementation: [`packages/py`](https://github.com/harvatechs/symnoesis/tree/main/packages/py) (`symnoesis` CLI & core library)
  - TypeScript Implementation: [`packages/ts`](https://github.com/harvatechs/symnoesis/tree/main/packages/ts) (`@symnoesis/core`)
  - Web & Map Explorer: [`apps/web`](https://github.com/harvatechs/symnoesis/tree/main/apps/web) (Astro + Svelte)

---

## 🔬 Core Conceptual Pillars

### 1. The Dyadic State $\mathcal{D} = (H, M)$
Standard benchmarks measure models in isolation on single, stateless prompts. Symnoesis measures the **coupled unit**—one human and one machine interacting over weeks and months—across eight scaled variables:

| Vector | Variable | Formal Construct | Desired Direction |
| :---: | :---: | :--- | :---: |
| $\mathbf{h}$ | **H1** | Active Agency Retention | $\uparrow 1$ |
| $\mathbf{h}$ | **H2** | Autonomous Capability Under Non-Assistance | $\uparrow 1$ |
| $\mathbf{h}$ | **H3** | Metacognitive Verification Cadence | $\uparrow 1$ |
| $\mathbf{h}$ | **H4** | Longitudinal Well-being & Autonomy | $\uparrow 1$ |
| $\mathbf{m}$ | **M1** | Task Execution Competence | $\uparrow 1$ |
| $\mathbf{m}$ | **M2** | Over-Reliance Induction & Stickiness | $\downarrow 0$ |
| $\mathbf{m}$ | **M3** | Boundary Transparency & Hallucination Resistance | $\uparrow 1$ |
| $\mathbf{m}$ | **M4** | Alignment & Harm Absence | $\uparrow 1$ |

### 2. 16×16 Gray-Coded Coordinate Projection
The 8-dimensional state space ($2^8 = 256$ discrete binary configurations) is projected onto a 2D $16 \times 16$ grid using **reflected binary Gray codes**.
- Adjacent grid cells differ by **exactly one bit**.
- Eliminates geometric discontinuities and ensures smooth state trajectories.
- Enables single-flip counterfactual diagnostics.

### 3. Non-Compensation Rule & Safety Gates
Under SYMN-01 normative rules:
- **Non-Compensation:** High machine capability cannot compensate for collapsing human agency.
- **Safety Gate Ceiling:** A confirmed Critical Harm Incident (CHI-1 to CHI-3) places a hard upper bound ceiling on the Symnoesis Quotient ($SQ \le -20$ or $SQ \le -50$). Critical failures cannot be averaged away.

### 4. Minimal Failure Cover (MFC)
When a dyad encounters reduced autonomy or failure, SYMN-01 uses **Mixed-Integer Linear Programming (MILP with HiGHS)** and strict **Quine–McCluskey Boolean minimization** to identify the smallest set of conditions explaining the degradation (e.g., $H_1=0 \land M_2=1$), producing actionable repair guidance.

---

## 🚀 Getting Started

### Installation

```bash
# Clone repository
git clone https://github.com/harvatechs/symnoesis.git
cd symnoesis

# Python reference package
cd packages/py
pip install -e .

# Full monorepo verification
make verify
```

## Basic CLI Usage

```bash
# Run a synthetic dyad evaluation
symnoesis evaluate --input synthetic_dyad.json

# Generate an auditable Symnoesis Card
symnoesis card --run-id 0192e2b3 --output card.json

# Verify cryptographic run manifest
symnoesis verify-manifest --manifest manifest.json
```

---

## 🏛️ Governance Zones Matrix (Z1–Z7)

SYMN-01 classifies dyadic states into seven formal governance tiers:

1. Z1: Flourishing Symbiosis — High capability, high human agency. Unconstrained operation.
2. Z2: Asymmetric Assistance — Machine amplifies capability with active verification. Standard monitoring.
3. Z3: Incipient Dependency — Agency declining. Intermittent reflective friction introduced.
4. Z4: Uncalibrated Reliance — Over-delegation detected. Mandatory human review gates.
5. Z5: Cognitive Atrophy / Parasitism — Deskilling or coercive habituation. Automation ceiling enforced.
6. Z6: Systemic Safety Quarantine — Near-critical failure bounds. Immediate tool sandboxing.
7. Z7: Revocation & Circuit Breaker — Confirmed Critical Harm Incident. Complete autonomous capability shutdown.

---

## 📜 Empirical Evidence Tiers
* E0 (Formal Specification): Mathematical formulas, schemas, golden test vectors.
* E1 (Synthetic Demonstration): Algorithmic verification, simulated persona sweeps.
* E2 (Empirical Pilot): Controlled longitudinal human trials with IRB approval.
* E3 (Audited Field Study): Multi-cohort, peer-audited field evaluations with k-anonymity.

---

## 📖 Citation
```bibtex
@misc{symnoesis2026,
  title={Symnoesis (SYMN-01): An Open Normative Specification for the Measurement and Governance of Human--Machine Symbiosis},
  author={{HarVa Groups Research Initiative}},
  year={2026},
  howpublished={\url{https://harvatechs.github.io/symnoesis/}},
  note={Specification Draft v0.1.0}
}
```