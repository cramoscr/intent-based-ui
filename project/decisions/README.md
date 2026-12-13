# Decision log

## DEC-001 — Independent project and repository

**Status:** Accepted.

IBUI has its own public repository (`cramoscr/intent-based-ui`) under Apache License 2.0. Its vision, project control, specifications and prospective reusable software live here. Fabrícamelo and Cirios-App are related projects, not owners of IBUI.

## DEC-002 — Intent-first, not voice-only

**Status:** Accepted as product direction, subject to usability validation.

The starting point is user intent, expressed via text, voice, or visual controls. Interface elements emerge progressively. This is not a decision to implement an AI framework.

## DEC-003 — Isolated pilot

**Status:** Accepted.

Cirios-App is the first real-world testbed. Prototype work should be isolated from FAB-011 and production. A branch name `experiment/intent-based-ui` is proposed, not yet created or verified.

## ADR-001 — Visual consistency and theme independence

**Status:** Accepted. [Read the full ADR](ADR-001-visual-consistency-and-theme-independence.md).

Use Cirios-App's verified typography and visual styling as the initial reference while keeping IBUI's interaction model and themes independent.


## DEC-004 — Reconcile delivered IBUI pilot and separate Alexa milestones (2026-12-12)

**Status:** Documentation reconciliation; no new release or architecture approval.

IBUI-001 through IBUI-004 were delivered and verified as an **IBUI web pilot** in October 2026. IBUI-003.1 remains specified, not delivered; IBUI-005–008 remain proposals. The original DEC-003 describes the *initial isolation decision*, not an assertion that the pilot was never published.

Fabrícamelo independently validated one-instruction **voice** order creation (either customer-product or product-customer order) and D-010 global/contextual Alexa session exit in December 2026. These outcomes demonstrate useful interaction patterns but do **not** establish that the same behaviors exist on the IBUI web channel, nor that a common framework is implemented.

**Decision for now:** maintain IBUI independently and pause feature expansion while real-world use is assessed. Any adoption of voice-proven interactions in IBUI requires a scoped web proposal, explicit approval, tests and a separately authorized deployment. Related documentation: [roadmap](../roadmap/README.md), [Fabrícamelo decisions](https://github.com/cramoscr/fabricamelo/blob/main/project/decisions/decision-log.md).
