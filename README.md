# Constraint Architecture — Embedding Human Judgment into AI Systems

A reference framework for designing AI systems where human oversight is structurally enforced, not just instructed.

Most teams treat safety and control as a post-design concern: guardrails added after the system is built, classifiers layered on top of outputs, human review steps bolted on for edge cases. This is constraint decoration, not constraint architecture. When the guardrail fails, there is no backstop.

This document builds a different starting point: constraints embedded in system design so that policy-violating actions become structurally impossible or structurally expensive, not just filtered at the output.

---

## Contents

**[constraint-architecture.md](constraint-architecture.md)** — The full framework, 8 sections:

1. The Problem: Guardrails Are Not Architecture
2. Gate Taxonomy — four gate types (hard, soft, audit, fallback) with design requirements
3. The Guardrail vs. Constraint Distinction — why the difference matters structurally
4. Human Judgment Layer Design — when to require human review, how to design for it, and how it degrades
5. Trust Boundaries — specifying what a system can do, for whom, under what conditions
6. Conflict Resolution — what happens when constraints collide
7. Audit Surface — logging requirements for inspectable, recoverable systems
8. Multi-Agent Constraint Architecture — how constraints propagate (and fail) across agent networks

**[notebooks/constraint_architecture_walkthrough.ipynb](notebooks/constraint_architecture_walkthrough.ipynb)** — An executable walkthrough of hard, soft, audit, and fallback gates using a minimal inbox-assistant demo.

---

## Core distinctions

**Guardrail vs. constraint:** A guardrail asks "did this output violate a rule?" A constraint asks "is this action within the system's defined scope?" The guardrail evaluates framing. The constraint evaluates whether the authorization condition is met. Novel framing can bypass a guardrail. It cannot bypass a structural gate.

**Gate types:**
- **Hard gate** — unconditional stop. No model confidence or contextual framing bypasses it.
- **Soft gate** — conditional checkpoint. Evaluates testable conditions before proceeding. Conditions must be expressible in code, not prose.
- **Audit gate** — pass-through with mandatory logging. Accepts that some things will go wrong; ensures they are recoverable.
- **Fallback gate** — defined behavior when a gate fires and authorization is not granted. A system without a fallback improvises.

**Trust boundary:** What the system can do, for whom, under what conditions, and with what consequence ceiling. Requires both positive enumeration (what is authorized) and negative enumeration (what is explicitly not). Positive-only specifications have the implicit-permission failure mode.

---

## Who this is for

Product and engineering teams designing AI systems with real-world deployment constraints. Safety researchers building principled frameworks for human oversight. Anyone asking: what does "human oversight is required" actually look like in code?

---

*Part of a broader body of work on AI evaluation, failure mode taxonomy, and adversarial red teaming. See [themattnash.com](https://themattnash.com).*
