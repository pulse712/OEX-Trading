# Call History: TQR / OEX FSM Logic Sequencing

## Call Context

The project owners explained that the Freelancer posting attracted multiple bidders and that Sean was among their top five candidates. The purpose of the call was to determine which candidate could rapidly resolve the remaining logic problem in their proprietary trading system. The call included screen sharing, intermittent audio/video failures, and review of a project email titled **FLTQROEXFEEECSC solution**.

### Acronyms

- **TQR** — Theory of Quantitative Relativity.
- **OEX** — Order of Execution.
- **FEE** — False Entries and Exits.
- **CS** — Cycle State Solution.

The algorithm has three components:

1. Market situation
2. Market strategy
3. Order execution

## Performance and Operating Context

- The strategy runs on a TradingView-based platform across roughly 200–300 securities simultaneously.
- The owners stated that the system has been run consistently and traded with real money using manual and semi-automated execution with a kill switch.
- A performance summary dated approximately June 11 showed:
  - Gross profit: **$328,000**
  - Net profit: **$136,000**
  - Target net profit after correcting the execution logic: approximately **$260,000**
- Their stated expectation is that the system should give up no more than approximately 20% of gross profit to overhead, false signals, or losses.
- Nominal drawdown is stated as less than 2%, with up to 5% depending on volatility.
- The owners state that 94% of daily P&L is non-correlated to market direction and describe the algorithm as having a nonlinear component built on linear inputs.

## Problem Statement

The owners repeatedly distinguished the central problem from slippage or ordinary execution mistakes:

> “The issue is filtering out the false entries and exits.”

They attribute the issue to ambiguity in order-execution FSM logic, including:

- Overlapping or insufficiently defined state transitions.
- Incomplete guard conditions.
- State-verification ambiguity.
- Incorrect handling of stateless/calibration windows.
- Mid-cycle sequencing errors.
- A false exit causing a subsequent false entry.

The goal is to eliminate or materially attenuate the loss ratio caused by false entries and exits before a full automation launch.

## FSM and Trade-Management Model Discussed

The owners described a simplified position-management state model:

1. The machine is initially off.
2. When turned on and the market is open, it begins in a first stateless/calibration area.
3. It remains stateless until all required binary outputs in the market-strategy component are calibrated.
4. After calibration, it waits for an **Authorized Entry (AE)**.
5. An authorized entry opens a three-unit position.
6. The system differentiates consolidation from retracement or reversal:
   - **Retracement exits:** reduce position from 3 to 2, then from 2 to 1.
   - **Reversal exits:** flatten from 3 to 0, 2 to 0, or 1 to 0.

The owners said the existing system produces the intended entry and managed-exit patterns, but does not do so consistently. In particular, it can enter without valid calibration or exit while the correlation conditions remain favorable.

## Data and Logic Characteristics Claimed

- The strategy uses binary zero/one outputs in the market-strategy component.
- Outputs are organized across Tier 1 through Tier 5 and measure linear and nonlinear correlations across time-frame intervals.
- The system is intended to use only information available to the left of the current/last time interval and not look forward.
- The owners cited a theoretical target efficiency of 94.45%, described as roughly one losing trade in ten.
- Expected losing trades should remain within an “acceleration spread,” with losses clustering near the zero P&L line.
- Losses materially beyond that zero-line cluster were described as evidence of a systemic sequencing problem.

## Examples Presented During the Screen Share

The owners described several chart and report examples:

- A false entry occurred before calibration had completed. They characterized this as a statelessness/order-execution issue.
- A seemingly valid entry was followed by a false exit even though the displayed correlation remained blue/favorable.
- The false exit then created a false entry.
- Compliance analysis labels included false-entry markers and stateless/OMC classifications.
- A TradeStation report showed approximately $5,400 gross profit with about $2,000 returned/lost, which they considered far below the expected 80–100% efficiency range.

## Current Implementation

- The total strategy was described as approximately 5,200 lines.
- The order-execution section was described as approximately 200 lines.
- The owners estimate that correct logic sequencing may require roughly 400–600 lines in the order-execution section.
- They believe market-situation and market-strategy components are organized, while the outstanding problem is in order execution.
- They stated that a truth table, rule sets, a logic model, and “added guards” already exist or are partly implemented in the updated code.

The requested work is not to invent another theory or replace the strategy. It is specifically to eliminate ambiguity in state changes and implement/refine the supplied guards in order execution.

## Candidate Evaluation

The owners reviewed Sean’s bid during the call. The part that caught their attention was the proposed approach of:

- Testing current state diagrams against trade logs.
- Identifying bottlenecks caused by transition overlap.
- Refining guard conditions.
- Isolating each state.
- Documenting exact triggers for every state change and testing edge cases.

They clarified that slippage and missed calls are not the key issue; deterministic filtering of false entries and false exits is.

They also stated that prior attempts by an AI-focused consultant, a mathematics PhD, and a Techstars-affiliated person had not completed the required logic refinement.

## Communication and Confidentiality

The call had substantial connection issues, including lag, garbled audio, screen-sharing uncertainty, and trouble with video. The owners also raised concerns about whether the platform call was recorded and said they could not provide extensive proprietary detail through a recorded system.

They expressed concern that Sean’s response cadence sounded read or AI-assisted, and said a more functional communication system would be needed for detailed work.

The owners required a signed IP agreement before disclosing confidential project materials. They indicated that, after signing, they would provide the code and materials needed to work on the logic.

## Closing Position and Next Steps

The owners’ final position was:

> “I have the solution. I don't need anybody coming up with any more solutions.”

They want a person who can:

- Eliminate ambiguity in FSM state changes.
- Apply the added guards already provided in the updated code.
- Correct the order-execution logic that produces false entry/exit anomalies.
- Work independently without extensive priming or “babysitting.”

Ed stated he would send the IP agreement. After it was signed, the parties would determine a better communication method and proceed with a more detailed review.

## Source Notes

This file consolidates the provided call transcript, first-part and third-part meeting scripts, and their embedded meeting-minute summaries. The call ended or was interrupted multiple times because of connectivity problems; no final contract was signed during the call.
