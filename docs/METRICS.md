# Metrics dictionary

The current metrics describe agent process behaviour. They should not be interpreted as direct measures of profitability.

| Metric | Definition | Intended interpretation | Limitation |
|---|---|---|---|
| Polarization | Absolute difference between normalized stance scores of two researchers | How far two assigned views diverge | More disagreement is not automatically better |
| Evidence overlap | Repetition or overlap of cited evidence across researcher outputs | Whether agents discover distinct or redundant support | Citation overlap does not prove evidence quality |
| Unsupported claim rate | Claims without a valid supporting item under the run's evidence schema | Grounding failure signal | Depends on claim extraction and evidence matching |
| Useful disagreement score | Rubric score combining evidence grounding, novelty, falsifiability, actionability and counterargument quality | Whether disagreement adds decision-relevant information | Judge scores require calibration and human review |
| Decision completeness | Number of populated decision dimensions: direction, entry, size, stop, target and horizon | Whether a decision is operationally specified | A complete decision can still be wrong |
| Decision consistency | Agreement of repeated final decisions or required fields | Stability under repeated execution | Must be measured across enough snapshots and repetitions |
| Latency | Wall-clock time for a run or call | Operational cost and feasibility | Hardware, network and provider conditions vary |
| Total tokens | Provider-reported input plus output tokens where available | Resource cost proxy | Provider accounting may differ and may be missing |

## Future market-alignment metrics

The next study will join these process metrics to outcomes calculated only after the decision is frozen:

- forward 5/20/60-trading-day return;
- directional accuracy relative to the decision stance;
- excess return relative to buy-and-hold and simple rules;
- maximum drawdown and turnover;
- confidence calibration and failure severity;
- temporal-violation count and evidence-validity rate.

The join must use the decision timestamp, next executable price, transaction costs and a documented information boundary. A market outcome must never be used to rewrite the original decision or prompt.
