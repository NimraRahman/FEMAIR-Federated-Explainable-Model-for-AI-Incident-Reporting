# FEMAIR Reproducibility and Validation Plan

## Research question and scope

FEMAIR explores a federated-learning prototype for security-behaviour classification, combined with a simplified secure-aggregation implementation, SHAP explanations and structured incident reporting.

Experiments currently use a synthetic security dataset and simulated clients. They demonstrate a prototype workflow, not generalisation to real compromised AI agents or a production privacy-preserving service.

## Existing artefacts

The repository contains two experiment implementations and output directories, federated metric and ablation CSVs, confusion matrices, performance plots, incident-report outputs, SHAP explanations and secure-aggregation verification logs. The requirements file lists NumPy, pandas, scikit-learn, Matplotlib, Seaborn, PyTorch and SHAP.

Both experiment descriptions record four simulated clients, 500 samples per client, 2,000 samples total, a 20% test split and seed 42.

### Experiment A
- Five federated rounds and three local epochs.
- Learning rate 0.01.
- MLP architecture 8 → 16 → 8 → 1.
- Centralized and federated references.
- Arithmetic checks report zero modular error, pairwise-mask residual and secret-sharing reconstruction error for the tested procedure.

### Experiment B
- Ten federated rounds and five local epochs.
- Learning rate 0.003.
- MLP architecture 8 → 32 → 16 → 1.
- Centralized and federated references.
- Corresponding aggregation arithmetic checks are reported.

## Baselines and ablation interpretation

Current outputs compare centralized learning, FedAvg and FedAvg with the implemented secure-aggregation procedure. Experiment A and B also provide a configuration comparison.

A and B change rounds, local epochs, learning rate and model capacity together. Their difference cannot isolate the effect of any single change. A controlled ablation must vary one factor at a time with data partitions, seeds, client allocation and remaining hyperparameters held fixed.

Matching FedAvg and secure-aggregation classification metrics indicate no observed model-metric difference in the recorded configurations. Arithmetic equality checks validate the tested aggregation calculation; they are not a formal cryptographic security proof.

## Current reproducibility gaps

1. **Synthetic data:** results do not establish real-world compromised-agent detection.
2. **Single seed:** both experiment descriptions record seed 42; this does not measure seed sensitivity.
3. **Simulated clients:** four clients do not establish real institutional/device heterogeneity.
4. **Confounded A/B comparison:** multiple training and architecture variables change together.
5. **Split detail:** preserve train/validation/test manifests, class balance, stratification and leakage checks with generated data.
6. **Non-IID behaviour:** document client allocation and evaluate heterogeneous client distributions.
7. **Privacy threat model:** collusion, server behaviour, dropout, malicious clients and reconstruction assumptions require explicit analysis.
8. **Overhead:** per-round bytes, masking/share overhead and wall-clock costs are not established by the current README outputs.
9. **Environment:** the requirements file is not a historical lockfile.

## Required next experiments

### Repeated-seed evaluation
Run pre-specified independent seeds for model initialisation, data generation and client partitioning. Separate these sources of randomness. Report per-seed accuracy, precision, recall, F1, ROC-AUC, PR-AUC and confusion counts, with class prevalence and confidence intervals.

### Fair baselines and controlled ablations
Use identical generated data and client partitions for centralized learning, FedAvg and secure FedAvg. Add a simple non-neural baseline if appropriate. Run one-factor ablations for client count, data volume, IID/non-IID partition, local epochs, rounds, learning rate, model capacity and feature subsets.

### Federated robustness
Test dropout at defined protocol stages, variable participation, skewed client sizes, non-IID distributions and communication failures. Evaluate malicious update attempts separately; secure aggregation alone does not prevent model poisoning.

### Privacy and protocol validation
Document server/client threat model, collusion threshold, mask lifecycle, secret-sharing threshold, dropout recovery and server-visible information. Test arithmetic correctness under supported dropout patterns and measure communication/computation overhead. Do not claim differential privacy without an implemented mechanism and valid accounting. Do not treat functional verification as a confidentiality proof against a malicious server.

### Explainability and reporting
Evaluate SHAP repeatability across seeds and samples; test explanation behaviour under feature perturbation and model randomisation; report false-positive and false-negative incident reports; distinguish feature attribution from causal claims.

## Run manifest

Record commit, experiment identifier, Python/package versions, OS/hardware, data-generation/model/client-partition seeds, data manifest/hash, label rule, client class distributions, hyperparameters, participation schedule, aggregation parameters, logs, output checksums and metrics.

## Reproduction status

**Documented:** two experiment scripts, saved outputs, seed-42 configurations, client/sample counts, baseline comparisons and arithmetic verification logs.

**Not established:** multi-seed stability, real-data external validity, non-IID robustness, dropout/collusion/malicious-client security, communication overhead and formal cryptographic guarantees.

See the [main README privacy and security section](Readme.md#privacy-and-security-considerations).
