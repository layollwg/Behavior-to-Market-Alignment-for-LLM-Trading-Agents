# TradingAgents Research Experiment Summary

- Runs collected: 8
- Snapshots: 1
- Arms: evidence_first, independent, role_stance, stance_anonymous
- Manager modes: anonymous, labeled

## Group means

|                                   |   polarization |   useful_disagreement_score |   unsupported_claim_rate |   decision_contribution_dims |   latency_seconds |   total_tokens |
|:----------------------------------|---------------:|----------------------------:|-------------------------:|-----------------------------:|------------------:|---------------:|
| ('evidence_first', 'anonymous')   |              2 |                       7.909 |                    0     |                            6 |           275.146 |          58515 |
| ('evidence_first', 'labeled')     |              2 |                       7.909 |                    0     |                            6 |           277.437 |          58479 |
| ('independent', 'anonymous')      |              0 |                       6     |                    0.25  |                            6 |           244.361 |          88169 |
| ('independent', 'labeled')        |              0 |                       6     |                    0.25  |                            6 |           225.357 |          86542 |
| ('role_stance', 'anonymous')      |              1 |                       6.818 |                    0.091 |                            6 |           335.12  |          97101 |
| ('role_stance', 'labeled')        |              1 |                       6.818 |                    0.091 |                            6 |           324.604 |          95949 |
| ('stance_anonymous', 'anonymous') |              2 |                       7.25  |                    0.25  |                            6 |           282.059 |          88122 |
| ('stance_anonymous', 'labeled')   |              2 |                       7.25  |                    0.25  |                            6 |           266.549 |          87567 |

## Interpretation reminder

A larger polarization score is not automatically better. The primary optimization target is higher useful-disagreement score and decision contribution, with lower unsupported-claim rate and acceptable cost.

Statistical tests are meaningful only after multiple frozen snapshots are included. A one-snapshot pilot is descriptive and is used to debug prompts and scoring.