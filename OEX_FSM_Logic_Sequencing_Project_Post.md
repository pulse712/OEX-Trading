# OEX FSM Logic Sequencing Expert Needed

I need an expert who can dive straight into my finite-state-machine (FSM) rules and tighten every transition that fires automated orders.

Signals originate in TradingView, flow through our existing TS-EL strategy layer, and finally route to our TS execution servers. What is missing is rock-solid OEX logic sequencing that calls entries and exits at precisely the right state change.

## Scope

Your mission is to:

- Examine the current state diagrams.
- Rewrite or refine the conditions that trigger both entry and exit signals.
- Deliver a deterministic, test-backed model that my coders can wire up without second-guessing.

You should already know how to structure order-execution logic for program trading, be comfortable thinking in discrete states rather than linear indicators, and have a proven feel for high-frequency timing issues typical of OEX instruments.

Because we already have in-house coders and an operator, I am not asking for implementation. They will translate your logic into Pine Script and EasyLanguage. I need the optimized rule set, supporting rationale, and verification evidence so we can move it directly toward production.

I will supply the current diagrams, trade logs, and performance metrics under NDA once we agree to proceed.

## Required Deliverables

- A fully documented FSM map with precise guard conditions for every state transition, covering both entry and exit paths.
- Edge-case and timing test scenarios demonstrating that each transition behaves correctly on OEX historical data.
- A short hand-off brief identifying remaining assumptions and configurable thresholds.

## Timeline

Urgency is real: I would like to begin reviews within 48 hours and lock the final logic no later than next week.

If you thrive on sharpening trading algorithms under tight deadlines, let’s talk.
