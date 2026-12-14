# Reproducibility protocol

## Environment

- Runtime: Google Colab or an equivalent Python environment.
- Upstream framework: TradingAgents `v0.2.5`.
- Models used by the V4 calibration configuration: DeepSeek research model, manager model and judge model as declared in the notebook.
- Credentials: supplied through Colab Secrets or a runtime environment variable; never written into the notebook or repository.

## Calibration design

The completed V4 Stage A calibration is defined as:

```text
2 frozen snapshots
x 5 experimental arms
x 2 repetitions
= 20 calibration runs
```

The five arms are `role_stance`, `stance_anonymous`, `evidence_first_role`, `evidence_first_anonymous` and `independent`. The calibration uses a fixed anonymous manager configuration and repeated judge orders. It is intended to check scoring stability and process behaviour, not to estimate investment returns.

## Information controls

- A snapshot is generated for a specified ticker and decision date.
- The snapshot is audited before it is passed to an agent.
- Source timestamps and snapshot hashes are recorded when available.
- Evidence-first conditions use a locked evidence representation.
- Interpretive language is screened before a row is treated as a shared fact.
- A timestamp audit is required before any future market outcome is joined.

## Required artifacts for a future complete run

Each run should retain:

1. immutable snapshot and source manifest;
2. model/provider/version configuration;
3. prompt or prompt hash;
4. structured agent outputs;
5. raw call log, subject to privacy and licensing constraints;
6. run manifest and status;
7. behaviour metrics;
8. forward-outcome table;
9. analysis script and environment lock.

## Safe Colab procedure

1. Open the clean notebook.
2. Install the pinned upstream version.
3. Restart the runtime when prompted.
4. Store the provider key in Colab Secrets.
5. Run the snapshot audit before the calibration.
6. Run only the completed Stage A calibration unless a new main study has been explicitly approved.
7. Package outputs before the runtime is deleted.
8. Inspect the archive for credentials and raw personal data before publishing.

## Missing archive note

The original Colab result archive for the 20-run calibration was not retained. The public notebook therefore documents the protocol and embedded execution output, while the local pilot directory provides the independently retained run-level evidence. The repository does not claim that the missing raw archive can be reconstructed from the notebook alone.
