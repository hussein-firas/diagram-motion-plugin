---
name: design
description: Design or change an architecture or infrastructure diagram and animate how it behaves (a request, a login, a failover, an autoscale) with the Diagram Motion tools. Use when the user asks for an architecture diagram, a platform or cloud diagram, a flow explained step by step, or an animated explainer of how a system works.
---

# Designing with Diagram Motion

The `diagram-motion` tools edit the diagram the user has open in the Diagram Motion app. The user watches it change. Never create or choose a file yourself.

1. Call `open_diagram`. If nothing is open, ask the user to open or create a diagram in the app.
2. Ask the user what the diagram is for before drawing. Do not guess.
3. Call `get_guide` and follow it. It has the current workflow and rules.
4. For any real product or cloud service, check the vendor's current documentation and cite it. Say which parts are your own design choices.
5. Look at what you drew with `review_diagram` or `review_scenario`, and fix what you see.
6. Call `finish` when you are done, so the user can edit again.
