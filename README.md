# Nexus Relational Topology (NRTP)

**Status:** Working draft v0.1  
**Maintainer:** Aetheris Consulting  
**Purpose:** A structured method for investigating how a focal problem, event, claim, workflow, or system relates to its surrounding structure.

Nexus starts from a surface question and traces plausible relations toward structural origins, dependencies, assumptions, boundaries, constraints, and downstream effects. It can also begin from known structure and trace forward to possible effects or gaps. Re-abstraction may yield reusable patterns, while preserving the original evidence and local exceptions.

> **Nexus finds and maps candidate structure. D2L tracks evidence state.**

Nexus produces investigation maps, hypotheses, competing explanations, and evidence requests. These outputs are not automatically causal findings or authoritative conclusions.

## Core rules

- Define the focal question and investigation boundary before expanding the map.
- Preserve provenance for nodes, edges, and re-abstracted patterns.
- Type relationships. Association, dependency, constraint, mechanism hypothesis, and causation are different claims.
- Treat unsupported edges as candidates, not facts.
- Preserve contradictions, alternative explanations, and unknowns.
- Allow cycles when they represent feedback; do not force every system into a DAG.
- Use D2L to track evidence state. A relation map does not by itself establish whether a claim is justified for a particular use.
- Do not let simulation, pattern similarity, or a visually persuasive graph stand in for validation.

## Repository map

- [Protocol specification](docs/protocol.md) — investigation method, graph elements, relation types, and guardrails.
- [Workflow](docs/workflow.md) — bounded tracing, branching, evidence, and endpoints.
- [Testing framework](docs/testing.md) — protocol adherence tests and scoring.
- [Glossary](docs/glossary.md) — controlled terms.
- [Templates](templates/) — reusable Nexus trace and investigation track records.

## Quick start

1. State the focal question, purpose, scope, time horizon, authority, and consequence level.
2. Capture known evidence and initialize relevant D2L states.
3. Define the boundary: what is in scope, out of scope, and unknown.
4. Create sourced nodes and typed, evidence-linked edges.
5. Trace backward toward candidate structural origins and forward toward possible downstream effects.
6. Record assumptions, feedback, contradictions, alternatives, and missing evidence.
7. Branch into separate tracks only when they test materially different assumptions or methods.
8. Identify discriminating evidence and route for review as required.
9. Close with a bounded conclusion or preserve the unknown. Do not infer causality from topology alone.

## Relationship to D2L

Nexus and D2L are complementary protocols. Nexus investigates structure; D2L records the epistemic status of evidence and claims. Sensitive data handling, policy review, human authority, and knowledge commit remain separate controls.

See the [Darkness-2-Light repository](https://github.com/aetheris-consulting/Darkness-2-Light).

## Design lineage

This repository consolidates working Aetheris concepts. Source material includes the [Aetheris DOC-OAIS-WEOF Master Specification v0.3](https://docs.google.com/document/d/1y5ATsIEscpxVzrTCTguZC3s4_EUdmyQE/edit), the [Nexus-D2L Scientific Discovery Testing Framework v0.1](https://docs.google.com/document/d/1u_1NGrUjn6o8UZf8IuOwZteQRECkdpUH/edit), the [Scientific Logic Hindcasting System v0.2](https://docs.google.com/document/d/1yVr0XkSRafR__VAX8zmJHi50ZXeqhQOy/edit), and the [Aetheris Integrated Intelligence Master v0.2 draft](https://chatgpt.com/library?file_id=libfile_e6d4844c0738819189476467c4cc1e5c&account_id=personal). These references establish lineage; they do not automatically validate each proposal in this draft.

## Maturity and contributions

This is an early working draft. It needs testing against concrete systems, adversarial cases, domain review, and versioned change notes. The protocol must distinguish structural relation from causal explanation and keep re-abstraction traceable to the source context.

No license has been selected. Until one is added, reuse rights are not granted by this repository.
