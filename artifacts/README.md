# Reference Evaluation Artifacts

This directory stores sample JSON execution envelopes produced by `binnacle` across representative TideOS Eval Kit engines:

- `run_01_doctor_baseline.json`: `binnacle doctor` healthcheck across all 15 engines.
- `run_02_keel_trajectory_eval.json`: `binnacle run keel check --suite packs/softfactory.toml --root .` (Step 6 trajectory scoring and cost/latency trap detection).
- `run_03_tide_rill_retrieval_gate.json`: `binnacle run tide-rill gate examples/synthetic.json examples/thresholds-pass.json` (Step 5 retrieval and faithfulness floor gate).
- `run_04_tare_cost_latency_metrology.json`: `binnacle run tare table` (Step 14 Cost Per Successful Task and Pareto release reference).
- `run_05_tether_loop_invariants.json`: `binnacle run tether table` (Step 15 continuous failure harvesting and release replay invariants).

Binary paths are normalized to workspace-relative `Tools/<tool>/target/release/<tool>` paths so no machine-specific directories are committed.
