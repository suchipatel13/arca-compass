# Compass: beyond the waiting room
Independent product concept · Suchi Patel · December 2026

## Evidence and hypothesis
Arca's [public mission](https://arcawealth.ai/) describes an AI-native financial firm in which agents coordinate work over multiple days and respond to incoming events. In a [June 26, 2026 interview](https://www.investmentnews.com/goria/technology/ai-centric-ria-arca-launches-with-anthropic-backing-and-64m-in-funding/267181), founder Rron Rexha emphasized retaining the human advisor relationship. Compass explores an advisor-led operational surface for a retirement account transition; it does not claim knowledge of Arca's internal roadmap.

Hypothesis: by surfacing the right decision at the right time, agents can reduce administrative minutes and dormant workflows without compromising accountability or client clarity.

## Users and jobs
- Advisor: see decisions requiring expertise, evidence and ownership; preserve the client relationship.
- Operations: track provider events, resolve missing or inconsistent evidence, and prevent silent advancement.
- Client: understand what's happening, who owns it and whether a response is needed. No direct AI chat.

## MVP and prioritization
| Priority | Capability | Rationale |
|---|---|---|
| P0 | Event-driven workflow and explicit waiting states | Base requirement for work over days or weeks |
| P0 | Advisor decision and client consent gates | Prevent unauthorized consequential transitions |
| P0 | Exception pause and human resolution | Prevent incorrect evidence from silently advancing |
| P0 | Audit history and evidence | Make decisions inspectable |
| P1 | Advisor-authored client status preview | Reduce uncertainty while preserving advisor ownership |
| Later | Real integrations, multi-case queue, role-based access, analytics | Validate actual operations first |
| Excluded | Recommendations, AI client chat, trading, real transfers | Risk and fit with public product direction |

## Acceptance criteria for prototype
- Initial case is paused at advisor review; rationale required.
- Returning for evidence opens an exception and prevents approval.
- Advisor approval alone cannot enable submission; client consent is required.
- Provider events cannot advance before the simulated request; receipt must follow acknowledgment.
- An open exception prevents advancement; resolution must include a verification note.
- A human reconciles the simulated receipt before completion.
- Audit events record actor, event category, sequence and evidence/rationale.
- Refresh restores state where localStorage is supported; reset restores seed.

## Measurement plan
Proposed pilot targets, not measured results:
| Metric | Definition | Initial target |
|---|---|---|
| Advisor admin time | Median active advisor minutes per eligible completed case | Reduce 30% vs baseline |
| Completion time | Median elapsed days from intake to reconciliation, segmented by provider | Reduce 15% |
| Overdue cases | Share of open cases overdue against follow-up SLA | Reduce 25% |
| Client clarity | Share of surveyed clients who correctly identify their next action | At least 90% |
| Safety | Consequential transitions lacking required human authorization | Zero; halt pilot on violation |

Measure against a comparable pre-pilot cohort. Exclude or segment unrelated delays and measure by case complexity and provider. Instrument case_opened, evidence_received, decision_recorded, consent_recorded, exception_opened/resolved, request_submitted, provider_acknowledged, receipt_received, and case_reconciled. Capture minimal case identifiers, timestamps, actor role, state transition and outcome; avoid storing sensitive documents in product analytics.

## Validation and rollout
1. Interview five advisors and three operations staff; shadow five de-identified workflows. Validate actual policy gates, source systems, ownership and pain.
2. Conduct five-task usability sessions. Record completion, time, errors, and whether participants can explain who owns the next decision.
3. Replay de-identified historical events in shadow mode; test duplication, stale events, permissions, consent revocation, and concurrent exceptions.
4. Review privacy/compliance and integration feasibility. Only then pilot supervised workflows with a rollback plan and stop criteria.

## Assumptions and limitations
The 401(k) example is fictional and intentionally simplified. No real investment decision, provider relationship, suitability rule, legal authorization or transfer process is asserted. Real advisor/compliance teams must define policy, alternate options evaluation, controls, escalation, revocation, approvals, access and retention. Source evidence would need authenticated provenance and durable append-only records. Real client updates must align with approved channels. Actual impact remains untested.

## Questions for Arca
What is the right amount of visibility for advisors? Where are current handoffs most costly? Which exceptions recur by provider? How are uncertain model outputs escalated? Which parts of this concept already exist, and what would make it redundant?
