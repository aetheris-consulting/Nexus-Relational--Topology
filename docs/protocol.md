# Nexus Relational Topology Protocol

**Version:** 0.1  
**Status:** Working draft

## 1. Purpose

Nexus Relational Topology Protocol (NRTP) investigates a focal problem through its relational structure. It traces from a surface observation or question toward candidate structural origins, and from known structure toward possible downstream effects, alternate paths, and gaps.

Nexus is a relational investigation method, not a causal oracle. Its output is a sourced map of candidate relations and unresolved questions that can guide validation.

## 2. Investigation object

A Nexus trace begins with:

- focal entity, event, claim, process, workflow, or problem;
- purpose and desired decision support;
- scope boundary and time horizon;
- authority and consequence level;
- evidence already available and unavailable;
- initial D2L state for claims/evidence, when D2L is used.

Record which system, scale, and perspective the trace represents. A map of an organization, scientific field, agent workflow, or ecological system may require different node and edge vocabularies.

## 3. Core primitives

### Node

A referenced entity, event, observation, claim, method, workflow, constraint, authority, unknown, or other in-scope object. Each node needs an identity, type, description, provenance, and current status.

### Edge

A typed relation between nodes. Each edge needs source, target, relation type, direction or temporal scope, provenance, and status. An unsupported edge stays candidate or unresolved.

### Nexus point

A relation, dependency, assumption, boundary, or interaction that materially organizes the investigation. It is a useful focal point for further tracing, not necessarily the root cause.

### Boundary

A declared limit on which entities, time periods, functions, scales, or evidence sources belong in the current investigation.

### Logic path

A traceable chain through assumptions, methods, evidence, and claims. Backtracking a logic path asks where its premises and abstractions came from, what they preserve, and what they may hide.

### Re-abstraction

A proposal to express a local structure as a more general pattern. Preserve source links, transfer conditions, and exceptions. A pattern match is not proof that two systems share the same mechanism.

## 4. Relation types

A useful starting vocabulary:

| Type | Meaning | Caution |
|---|---|---|
| observed_association | Two items vary or occur together in observed evidence | Does not establish influence or causation |
| dependency | One node requires, uses, or relies on another | Specify direction and context |
| mechanism_hypothesis | Candidate process that could connect nodes | Requires discriminating evidence |
| causal_claim | Claim that a change in one node produces change in another under stated conditions | Requires suitable causal support |
| constraint | Limit on feasible states or actions | Distinguish hard boundary from preference |
| authority | Defined permission, responsibility, or decision right | Record source and scope |
| boundary | Relation that marks an inclusion/exclusion or interface | Record whose boundary and for what task |
| feedback | A path where effects return to influence a prior node or process | May create cycles; time-index when needed |
| provenance | Derivation or source relationship | Do not confuse origin with validation |
| contradiction | Evidence or claims that cannot all hold as stated | Preserve both sides and resolution status |

Domain-specific relation types may be added with definitions and mapping rules.

## 5. Traversal

Use both directions where appropriate:

1. **Clarify:** restate the focal question, terms, purpose, scope, and relevant decision.
2. **Descend:** trace candidate dependencies, assumptions, method origins, constraints, and evidence paths behind the surface issue.
3. **Find nexus points:** identify relations that would materially change the map if confirmed or rejected.
4. **Re-abstract:** propose a reusable pattern only when similarities are explicit and source context remains attached.
5. **Ascend:** trace candidate downstream effects, feedback loops, alternative pathways, and consequences.
6. **Compare:** preserve competing explanations and identify evidence that would distinguish them.
7. **Close or recurse:** stop, request evidence, fork a justified track, return to an earlier assumption, or preserve the unknown.

These are investigation operations, not mandatory one-way stages. New evidence may cause traversal to recurse or branch.

## 6. Graph and time rules

- Cycles are allowed when feedback exists.
- Do not force a graph into a DAG for convenience.
- When temporal sequence matters, use time-indexed events, intervals, or an explicit temporal model.
- Distinguish structural dependency, correlation, mechanism hypothesis, and causal claim.
- Avoid inferring a mechanism merely because a path connects two nodes.
- Mark negative, missing, or inaccessible evidence explicitly.
- Use scale labels where micro, meso, and macro relations should not be conflated.
- A topology is an abstraction of a scoped system, not the entire system.

## 7. Nexus outputs

A completed trace may include:

- scoped node/edge map;
- candidate structural origins and propagation paths;
- assumptions and logic paths;
- constraints, authorities, and boundaries;
- feedback loops;
- competing interpretations and contradictions;
- unresolved frontiers and unknowns;
- evidence requests and discriminating tests;
- provenance and re-abstraction notes;
- an explicit endpoint and review requirement.

## 8. Guardrails

- Do not call a candidate origin a root cause without validation.
- Do not treat edge count, graph centrality, or visual density as truth or importance without a defined measure and evidence.
- Do not generalize across domains solely from a similar shape.
- Do not hide uncertainty in a polished diagram.
- Keep local exceptions when re-abstracting.
- Use D2L to track evidence status; do not infer trust status from topology alone.
- Keep privacy, safety, consent, classification, policy, and commit authority in their respective governance controls.
- Simulation can generate candidate paths but cannot self-validate them.

## 9. Open design questions

- What is the minimum interoperable node and relation schema?
- How should uncertainty, temporal status, and evidence strength be represented on edges?
- When do multiple candidate paths warrant parallel tracks?
- How should relation confidence avoid false precision?
- What criteria make re-abstraction useful without flattening domain differences?
