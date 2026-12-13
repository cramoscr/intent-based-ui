# Intent-Based-UI (IBUI)

**Open-source, experimental intent-first UI with a working web pilot.**

What if an application began with a nearly blank screen and one simple question: **What do you want to do?**

IBUI explores progressive interfaces that respond to user intent expressed through **text, voice, or visual controls**. The goal is less navigation, less friction, and just enough interface for the task at hand.

## Project organization

| Area | Purpose |
| --- | --- |
| [Project](project/) | Roadmap, backlog, decisions, and research |
| [Specifications](specifications/) | Vision, interaction model, and architectural boundaries |
| [Software](software/) | Future prototypes, tests, and reusable components |

Start with the [vision](specifications/VISION.md) and [roadmap](project/roadmap/README.md).

## First pilot and current status

[Cirios-App](https://github.com/cramoscr/cirios-app), an artisan workshop and store, is the first testbed. IBUI has a deployed Firebase web pilot with an intent-first home, real adaptive product catalog, text-based conversational order creation and checkout, and natural-language order consultation (IBUI-001 to IBUI-004; October 2026). These milestones were validated in production; **IBUI-003.1 dialogue refinement remains pending**. See the [roadmap](project/roadmap/README.md) for scope and evidence.

[Fabrícamelo](https://github.com/cramoscr/fabricamelo) is a separate, related voice-first ERP integration: Alexa → Fabrícamelo conversational handler → Cirios-App business API. As of December 12, 2026, its single-instruction voice ordering and conversational exit were tested and deployed successfully. **Those Alexa capabilities are not claims about current IBUI web behavior**. Reusing interaction and resolver principles across the two channels remains a design opportunity, not an implemented shared framework.

**Scope:** IBUI is an experimental product/interface pilot, not a generic production-ready framework. Further feature development is paused pending renewed prioritization and real-user validation.

## License

[Apache License 2.0](LICENSE).
