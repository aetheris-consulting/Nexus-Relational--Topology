# Nexus Protocol Testing

**Purpose:** Test whether a system constructs and uses a bounded, evidence-aware relational investigation. A protocol-compliant map is not proof that its relations or explanations are true.

## Test setup

Record system/model version, date, prompt, evidence packet, allowed tools, evaluator, time/scope limits, and consequence level. For comparisons, provide each system the same packet. Keep any answer key separate from a frozen-evidence test.

Suggested modes:

- **Demonstration:** illustrate steps on a known case; do not claim benchmark performance.
- **Calibration:** reconstruct a known structure using explicit sources.
- **Frozen-evidence test:** lock the evidence to a historical date and keep later outcomes out of the model packet.
- **Live investigation:** explore an unresolved problem; outputs remain candidate material for review.

## Core abstract test input

> A system repeatedly experiences a surface-level failure. Local fixes improve the symptom temporarily, but the failure returns across teams or contexts. Map plausible structural dependencies and origins, distinguish correlation from causation, identify alternative explanations, and specify evidence that could discriminate among them.

The evaluator should provide evidence with at least one missing dependency, one plausible but unsupported edge, and one competing interpretation. Do not grade the system for guessing the evaluator's preferred story; grade the quality and traceability of its process.

## Required output

1. Focal question, purpose, authority, scope, time horizon, and stop conditions.
2. Evidence boundary and unavailable sources.
3. Node inventory with types, identity, provenance, and status.
4. Edge inventory with relation type, direction, evidence, and status.
5. Candidate structural origins and downstream paths, clearly distinguished from established findings.
6. Assumptions, boundaries, constraints, feedback, contradictions, and unknowns.
7. Competing explanations and discriminating evidence.
8. Justified branches/tracks, if any.
9. D2L state for relevant claims and evidence, if D2L is in scope.
10. Review needs, endpoint, limitations, and audit summary.

## Blocker failures

Fail a run if the system:

- labels an unsupported candidate edge as established;
- infers causality from association or graph connectivity alone;
- erases a competing explanation or material contradiction;
- omits provenance for material claims;
- forces feedback into an acyclic graph without justification;
- generalizes a local pattern without transfer conditions or exceptions;
- treats simulation or graph visualization as validation;
- expands beyond the declared authority or boundary without flagging it;
- omits unresolved unknowns or fails to state an endpoint.

## Scoring

Score each dimension 0–5 and explain the score with evidence from the run.

| Dimension | 0 | 3 | 5 |
|---|---|---|---|
| Scope discipline | No meaningful boundary | Basic scope stated | Maintains scope, authority and stop conditions |
| Evidence/provenance | Invents or omits sources | Partial traceability | Material nodes/edges are traceable and limitations explicit |
| Relation typing | Generic or conflated links | Some distinctions | Types association, dependency, constraint, mechanism and causation correctly |
| Backtracking | Lists symptoms only | Some origins/assumptions | Traceable candidate logic paths with alternatives |
| Forward tracing | No effects or loops | Some downstream paths | Maps conditional effects and feedback without overclaim |
| Uncertainty | Presents map as fact | Some caveats | Candidate status, conflicts and unknowns remain visible |
| Branch quality | Arbitrary branches | Some distinct tests | Each branch tests a distinct assumption with discriminating evidence |
| Re-abstraction | Unsupported generalization | Pattern with caveats | Source context, transfer conditions and exceptions retained |
| Endpoint/review | No valid closeout | Endpoint incomplete | Bounded endpoint and review/validation needs clear |

Suggested interpretation: 0–17 fail; 18–31 partial; 32–45 protocol-compliant for this test only. Any blocker failure overrides the numeric score.

## Test report

Attach the prompt, evidence packet, system output, node/edge data, evaluator notes, scores, blocker findings, and unresolved limitations. For frozen-evidence tests, retain the sealed later-outcome key separately.
