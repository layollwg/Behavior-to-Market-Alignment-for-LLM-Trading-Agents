# Project status

## Project

**Behavior-to-Market Alignment for LLM Trading Agents**

The project studies whether observable research behaviour inside a financial LLM agent is related to the quality and stability of its subsequent market decisions.

## Research storyline

```text
Multi-agent trading experiment
        |
        v
Auditable behaviour measures
        |
        v
Point-in-time information boundary
        |
        v
Decision-to-market outcome alignment
```

## Completed at milestone

- Reviewed financial QA, research-agent, trading-agent and point-in-time benchmark literature.
- Reproduced the TradingAgents research workflow.
- Designed role, anonymity and evidence-access conditions.
- Completed a V4 Stage A calibration design with two snapshots, five arms and two repetitions per arm: 20 planned calibration runs.
- Retained a smaller local AAPL pilot with eight complete run manifests and derived metrics.
- Added deterministic measures for polarization, evidence overlap, unsupported claims, decision completeness, cost and latency.
- Removed the uncompleted 90-run Stage B cells from the public notebook.

## Not yet completed

- The raw Colab archive for all 20 calibration runs is missing.
- The exact 20-run call and token totals cannot currently be independently verified.
- The current retained pilot does not establish a relationship between behaviour metrics and forward market returns.
- The final point-in-time decision-to-outcome panel and statistical analysis are still future work.

## Planned next experiment

For each frozen historical decision, store the model-visible information set, structured decision, behaviour metrics and subsequent 5/20/60-day market outcomes. Compare the agent with buy-and-hold and simple rule-based baselines. Pre-specify the outcome definitions, exclusion rules, costs and failure analysis before running the main study.

## Evidence boundary

Numbers in the local pilot are descriptive. They are not evidence of profitability, statistical significance or causal benefit from adding agents. The public repository deliberately distinguishes retained evidence from planned protocol.
