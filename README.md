# Behavior-to-Market Alignment for LLM Trading Agents

This repository contains milestone-stage work for an individual Final Year Project on the relationship between the internal research behaviour of LLM trading agents and their downstream financial decisions and market outcomes.

## Start here

| If you want to... | Open |
|---|---|
| Understand the project status and contribution | [`docs/PROJECT_STATUS.md`](docs/PROJECT_STATUS.md) |
| Reproduce the Colab calibration | [`notebooks/TradingAgents_Research_Pipeline_V4_Clean.ipynb`](notebooks/TradingAgents_Research_Pipeline_V4_Clean.ipynb) |
| Check the protocol and information boundary | [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md) |
| Interpret the reported metrics | [`docs/METRICS.md`](docs/METRICS.md) |
| Inspect retained pilot evidence | [`results/legacy_aapl_pilot/`](results/legacy_aapl_pilot/) |

## Research question

The project asks whether observable agent behaviours - including evidence use, disagreement, unsupported claims, decision completeness, consistency and cost - are associated with better subsequent market decisions. The intended final evaluation will connect these process measures to point-in-time market outcomes such as forward returns, directional accuracy, drawdown and performance relative to simple baselines.

## Current repository contents

### Executed V4 calibration notebook

`notebooks/TradingAgents_Research_Pipeline_V4_Clean.ipynb` contains the Colab pipeline used for the completed Stage A scoring calibration. The calibration design used:

- two frozen AAPL snapshots;
- five experimental arms;
- two repetitions per arm and snapshot;
- one anonymous manager configuration;
- three repeated LLM-judge assessments with order controls.

This gives 2 snapshots x 5 arms x 2 repetitions = 20 calibration runs. The unfinished 90-run Stage B main-study cells were removed from the clean notebook because that experiment did not complete.

The original Colab result archive was not retained. The executed notebook preserves the experimental configuration and embedded execution output, but it does not contain the raw JSON/JSONL files from all 20 runs. Therefore, this repository does not make unverified claims about the exact number of model calls or total token consumption for that calibration.

### Legacy local AAPL pilot

`results/legacy_aapl_pilot` contains a smaller locally retained pilot with eight run manifests and metrics files, plus aggregate CSV tables and plots. It is included as auditable preliminary evidence and is not presented as the complete 20-run V4 calibration.

## Experimental arms

- `role_stance`: explicit Bull/Bear identities with full reports.
- `stance_anonymous`: opposing tasks without Bull/Bear labels.
- `evidence_first_role`: explicit role identities using a locked evidence representation.
- `evidence_first_anonymous`: anonymous opposing tasks using locked evidence.
- `independent`: neutral researchers used as a natural-disagreement baseline.

The legacy local pilot predates the full 2 x 2 design and uses the earlier `evidence_first` label.

## Repository structure

```text
notebooks/
  TradingAgents_Research_Pipeline_V4_Clean.ipynb
results/
  legacy_aapl_pilot/
    experiment_config.json
    analysis/
    runs/
```

Raw API credentials, `.env` files, downloaded market caches, raw model-call transcripts, duplicate ZIP archives and unfinished experiment outputs are excluded.

## Reproducing the calibration

1. Open the clean notebook in Google Colab.
2. Run the dependency installation and restart the runtime when prompted.
3. Supply the required API key through the notebook's secure prompt. Do not write credentials into the notebook.
4. Generate and audit at least two valid point-in-time snapshots.
5. Run Stage A with `RUN_CALIBRATION = True`.
6. Run the packaging cell and download `tradingagents_pipeline_v4_results.zip` before the Colab runtime is deleted.

The notebook records the package version, model identifiers, prompt configuration, arm definitions, repeat counts and analysis functions needed to reconstruct the calibration protocol. Exact results may vary when external data sources or model APIs change.

## Next stage

The remaining research task is to implement the explicit behaviour-to-market link. Each dated decision will be paired with pre-specified forward market outcomes. The analysis will test relationships such as:

- research quality versus forward return and directional accuracy;
- decision consistency versus outcome stability;
- unsupported-claim rate versus forecast error or drawdown;
- confidence versus empirical calibration;
- process quality versus performance after transaction costs and relative to simple baselines.

This will use fixed historical information sets, timestamp audits, repeated trials and simple market baselines. Portfolio performance will remain secondary to validity, attribution and failure analysis.

The repository is intentionally structured as a milestone archive rather than a claim of a finished benchmark. The next contribution should add a point-in-time decision-to-outcome table and a prespecified analysis script before any market-alignment claim is made.

## Limitations

- The retained local pilot covers one AAPL snapshot and eight runs.
- The 20-run Colab calibration archive is missing; only the executed notebook remains.
- The current material primarily evaluates agent behaviour rather than completing the final behaviour-to-market analysis.
- External model APIs and financial data providers may not reproduce identical outputs over time.

## Responsible use

This repository is for academic research. It does not provide investment advice. Model outputs may contain errors, unsupported claims or temporally contaminated information and must not be used as a basis for real trading without independent verification.

## Third-party software

The experiments build on the TradingAgents project and related published research. Third-party code and services remain subject to their respective licences and terms. This repository contains the student's experimental notebook, configurations and retained results rather than a redistribution of the full upstream TradingAgents repository.
