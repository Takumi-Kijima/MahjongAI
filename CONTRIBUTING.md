# Contributing to MahjongAI

[Project overview](README.md) · [Research roadmap](docs/research-progress.md) · [Reproducibility and implementation handoff](docs/reproducibility.md)

## First steps

1. Read the [model architecture](docs/model-architecture.md) for the information available to the policy, concrete legal actions, and actor–critic design.
2. Read [research progress](docs/research-progress.md) for completed experiments, limitations, and open questions. Follow the experiment-specific pages for the newest results.
3. Choose a question or contribution below. Check existing issues and pull requests, if available, before opening a new one.

This public repository is currently documentation and figures only. To inspect the files locally:

```bash
git clone https://github.com/Takumi-Kijima/MahjongAI.git
cd MahjongAI
```

Open `README.md` and the linked pages in `docs/`. No installation is necessary to read or improve the documentation. There is no verified public training command yet.

## Where to contribute

| Area | Useful starting contribution | Reference |
| --- | --- | --- |
| Model and simulator interface | Review action legality, red-tile semantics, tedashi/tsumogiri separation, joint actions and masking; identify unclear interface assumptions. | [Architecture](docs/model-architecture.md), [Mortal comparison](docs/mortal-comparison.md) |
| Imitation learning | Review the grouped versus concrete distillation objectives and identify comparisons that control for teacher and state distribution. | [PD2](docs/imitation-learning.md), [Miai](docs/miai-distillation.md) |
| Evaluation | Review metric definitions, split independence, comparison protocols and uncertainty reporting. | [Research progress](docs/research-progress.md), [Knowledge results](docs/knowledge-pd2-results.md) |
| Curriculum and RL | Propose a controlled experiment that isolates the starting-state distribution from other training choices. | [Curriculum results](docs/curriculum-learning.md), [Roadmap](docs/research-progress.md#research-roadmap-efficient-reinforcement-learning-after-distillation) |
| Reproducibility | Identify missing artifacts or clarify which documented claims can and cannot be reproduced with the public materials. | [Handoff](docs/reproducibility.md) |

Documentation corrections, analysis of published aggregate results, and methodological feedback can begin with no private access. Implementation-level contributions and reproduction of original experiments require access to the corresponding research materials; discuss access with the maintainer before planning a runnable contribution.

## Proposing and reporting a change

For a documentation change, submit a focused pull request with the source of the correction, the revised text, and any limitations. Keep reported numbers, sample sizes, units, protocols and uncertainty together.

For a technical contribution or experiment, describe:

- The research question and intended comparison.
- The existing model, environment and evaluation protocol it extends.
- What changes and what stays fixed.
- Inputs and artifacts required, including any unavailable dependencies.
- The minimal validation that will establish correctness before longer runs.
- Where code, configuration, results and known failures will be recorded.

Keep completed observations separate from hypotheses and planned experiments. Avoid claiming a run succeeded unless its submitted and completed status, output, and validation were checked. Do not depend on a particular chat history to describe project decisions or how to resume a task.

## Working with research materials

Keep private checkpoints, data, cluster-specific paths, credentials and unpublished experiment details out of public issues and commits. Do not redistribute third-party weights or data without checking their applicable terms. The [Miai distillation page](docs/miai-distillation.md) identifies the license applicable to Miai original and derivative weights.

This public repository does not currently contain a project license file; public visibility should not be taken as a grant of permission to redistribute the implementation or other materials. Clarify licensing and artifact availability with the maintainer when necessary.
