# Reproducibility and implementation handoff

[Project overview](../README.md) · [Contributor guide](../CONTRIBUTING.md) · [Research progress](research-progress.md)

This page separates materials available in the public repository from those still needed to reproduce the original research. It is an onboarding and reporting guide, not an installation recipe.

## What is available

| Artifact | Availability |
| --- | --- |
| Model design and observation/action interface | [Public description](model-architecture.md) |
| Mortal reference revision | [Source-pinned public comparison](mortal-comparison.md) |
| Miai engine reference and model licensing | [Public references](miai-distillation.md) |
| Learning curves and aggregate evaluation metrics | [Public results](research-progress.md) and linked experiment pages |
| Evaluation specifications and position-selection rules | Internal research materials |
| Training, simulation adapters, evaluator and replay viewer code | Internal research materials; no runnable entry point in this repository |
| Dependency lockfile, environment setup and launch scripts | Not included in the public repository |
| Training data, benchmark fixtures, raw run records and checkpoints | Internal research materials |

An independent researcher can review the design and results using the public materials. Reproducing exact results or resuming original training requires the appropriate implementation, data, checkpoints and configuration. The public summaries alone are insufficient.

## Before handing off an experiment

When implementation materials are made available to a collaborator, record the following alongside the code. Use real repository-relative paths and commands that have been checked in the relevant environment; do not substitute hypothetical examples for a tested entry point.

1. **Environment:** source revision, Python and dependency versions, simulator and opponent versions, hardware requirements, and setup instructions. Record a minimal CPU or GPU smoke test before cluster-specific launch commands.
2. **Artifacts:** exact initial checkpoint and lineage (random, imitation, or PPO-trained); data and benchmark version, source-disjoint splits, manifests/checksums, and how to obtain permitted artifacts.
3. **Execution:** configuration, seed, episode/reward definition, learner seats, optimizer and PPO settings where applicable, decision and environment budgets, exact launch command, and output locations.
4. **Validation:** legal-action mask and execution agreement, red tile and joint-action semantics, trajectory/history consistency, observable-input isolation, settlement and terminal bootstrap checks where applicable.
5. **Evaluation:** fixed-match opponent and version, game schedule and seat rotation, action-selection method, match count, benchmark version, denominators and uncertainty, plus compute and sample costs.
6. **Resumption:** latest validated checkpoint, completed vs. running vs. failed runs, remaining work and the smallest experiment needed next. Preserve earlier outputs and record changes against the previous run.

If using a cluster scheduler such as Slurm, record the actual submission command and job ID for submitted jobs; distinguish submission from start, completion and validation. Keep machine-specific access details in the appropriate internal research environment.

## Experiment record template

The following fields make an experiment understandable without access to its author's conversation history. Populate them with actual values in the research workspace, and publish only the parts cleared for release.

| Field | Value to record |
| --- | --- |
| Experiment / hypothesis | Question and expected outcome |
| Status / date | Proposed, implemented, submitted, running, completed, failed, or validated |
| Source / environment | Commit SHA; dependency and engine versions |
| Conditions | Control, treatment, constants, seeds |
| Initialization | Checkpoint identity, provenance, verification |
| Dataset & split | Version, source separation, manifest |
| Training | Reward, rollout scope, optimizer, stopping criterion, actual exposure |
| Validation | Checks performed and their observed results |
| Evaluation | Protocol, metrics, sample counts, baseline, uncertainty |
| Cost | Decisions, environment steps, games, wall/GPU time; distinguish data generation |
| Artifacts | Config, checkpoints, logs, metrics and reproducible launch command |
| Findings / limitations | Results, caveats, failed attempts, next step |

## Reading comparisons correctly

- **Teacher agreement** and **fixed-opponent match performance** measure different properties. See [imitation learning](imitation-learning.md).
- **Basic benchmark greedy accuracy** measures whether the highest-scoring legal action is accepted; **correct-action probability** measures the mean probability mass assigned to accepted actions. These describe a fixed provisional cohort, not overall playing strength.
- **Greedy self-play** profiles behavior when copies of the same policy compete. Strength comparisons use a specified external opponent and matched schedules; comparisons across different protocols should be qualified.
- An improvement in frozen-policy critic prediction does not establish an improvement in subsequent PPO. See the [Miai critic comparison](miai-distillation.md).
- For a proposed curriculum, report actual learner decisions and compute, not only episode or update counts. Separate training start data from the final evaluation cohort and keep other training choices fixed when identifying curriculum effects.

See the [research roadmap](research-progress.md#research-roadmap-efficient-reinforcement-learning-after-distillation) for proposed comparisons and the experiment-specific public pages for completed findings.
