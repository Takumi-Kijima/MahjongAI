# MahjongAI

MahjongAI studies how agents learn to play four-player Riichi Mahjong and how to measure that learning. The project compares imitation learning, reinforcement learning from scratch, and curriculum learning in a game with hidden information, chance, and placement-based incentives. A shared CNN–Transformer model scores concrete legal actions and provides a value estimate for reinforcement learning.

## Start here

**This is the public research documentation repository, not yet a runnable implementation.** It contains the architecture, experiment summaries, figures and research roadmap. The training and evaluation code, datasets and model checkpoints are not included in this repository.

| If you want to... | Start with |
| --- | --- |
| Understand the agent and action representation | [Model architecture](docs/model-architecture.md), [comparison with Mortal](docs/mortal-comparison.md) |
| Review results and identify open questions | [Research progress and roadmap](docs/research-progress.md) |
| Understand supervised training | [Mortal PD2](docs/imitation-learning.md), [Knowledge-Augmented comparison](docs/knowledge-pd2-results.md), [Miai distillation](docs/miai-distillation.md) |
| Understand reinforcement learning experiments | [Curriculum learning](docs/curriculum-learning.md), [actor–critic and baseline results](docs/research-progress.md) |
| Make a contribution or continue the research | [Contributor guide](CONTRIBUTING.md), [reproducibility and implementation handoff](docs/reproducibility.md) |

**Research status · December 18, 2026.** The Basic Skill Benchmark pilot, standard and curriculum training runs, actor–critic diagnostics, and fixed-opponent and self-play evaluations produced results. The Knowledge-Augmented Model has been compared with the Baseline in a paired five-seed PD2-1K experiment. Miai B/H distillation at 1K and 10K and the corresponding 1,000-game evaluations are complete. The paired 10,000-game Miai student evaluation and frozen-policy critic architecture comparison are complete. The paired PPO critic warm-up study remains underway. The Advanced Strategic Decision Benchmark is under active development, with completed pilot evaluations and ongoing refinement and validation.

[Research results and learning curves](docs/research-progress.md)

## Model Architecture

A shared CNN processes the three numbered suits, and a Transformer combines tile, history, and game-context tokens. The unified policy scores concrete legal actions, including discard mode, red-tile choices, meld combinations, and joint riichi-and-discard candidates. A scalar value head reads the same state representation for PPO. The model has 1,416,066 parameters.

The **Knowledge-Augmented Model** provides rule-derived inputs such as shanten, available improvement tiles, wait scores, and furiten. It uses the same Transformer, concrete-action policy, and value head. The variant has 1,535,746 parameters.

[Architecture, input features, and network diagram](docs/model-architecture.md)

## Technical Design and Comparison with Mortal

Mortal v4 masks a fixed 46-slot Q-vector and decodes the chosen action label. MahjongAI scores a state-dependent list of legal candidates. Mortal's stable vocabulary simplifies batching and delegates some variants to a rules-based decoder. MahjongAI can score those variants individually when they are legal. Their relative compute and sample efficiency remain open empirical questions.

[Source-pinned comparison, examples, and action diagram](docs/mortal-comparison.md)

## Imitation Learning

PD2 distills Mortal-S42 by comparing teacher probability to the total student probability within each corresponding action group. PD2-1K and PD2-10K reached 87.17% and 93.97% validation group agreement, respectively. In 1,000 greedy matches per student against three Mortal-S42 opponents, their average ranks were 2.668 and 2.610. Teacher agreement and match performance measure different outcomes.

[Training and validation curves, split sizes, and greedy and stochastic results](docs/imitation-learning.md)

[Five-seed Knowledge comparison, source-disjoint learning curves, and Mortal-S42 results](docs/knowledge-pd2-results.md)

[Miai B/H distillation, extended match evaluation, and ongoing critic warm-up study](docs/miai-distillation.md)

## Basic Skill Benchmark

**Pilot evaluation complete.** A fixed benchmark tracks basic decision quality across saved policies. Greedy accuracy measures how often the highest-scoring legal action matches an accepted answer. Correct-action probability measures the average policy probability assigned to all accepted actions. The pilot tracked both metrics for imitation learning, standard reinforcement learning, and curriculum learning.

**Ongoing research.** The benchmark is provisional. Some curriculum evaluation cases share source matches with training starts. The same direction of change was observed in checks that excluded those source matches. Benchmark scores describe performance on this cohort.

## Advanced Strategic Decision Benchmark

**Active development; pilot evaluations complete.** This benchmark evaluates strategic and placement-sensitive decisions under uncertainty, complementing the Basic Skill Benchmark and full-game performance evaluations. Controlled scenario families have been constructed and tested with multiple Mahjong agents. Pilot evaluations have already identified specific strategic decision-making weaknesses in strong Mahjong agents, highlighting limitations that aggregate full-game performance alone may not reveal. The current work focuses on refining the scenario selection, validating decision references, and preparing the benchmark for research release. The final dataset and benchmark results have not yet been publicly released.

## Reinforcement Learning from Scratch

**Baseline training and evaluations complete.** Standard PPO runs trained a learner policy without imitation initialization. The baseline reached 797 updates before work shifted to curriculum learning. The latest completed fixed-opponent evaluation used update 745 and averaged rank 3.673 over 1,000 matches against three Mortal-S42 opponents. Earlier imitation-trained policies provide separate reference points.

## Curriculum Learning

**Pilot training and evaluations complete.** The win-to-win-and-call trajectory used three learning seats and one fixed opponent. Its continuation raised both pooled Basic Skill Benchmark metrics. The multi-skill-to-call-focused trajectory used four-seat self-play and a higher continuation learning rate. Its continuation lowered both metrics and finished slightly worse in the matched 100-game Mortal-S42 evaluation.

**Ongoing research.** Comparisons use cumulative learner decisions. Differences in the training protocols limit conclusions about the effect of curriculum design.

[Curriculum stages, decision budgets, and match results](docs/curriculum-learning.md)

## Actor–Critic Evaluation

**Pilot diagnostics complete.** The actor was evaluated on legal-action choices. Critic estimates were compared with immediate settlement scores on a held-out evaluation cohort. The critic showed a positive association with settlement scores and substantial prediction error. Its training target is the expected return under the policy, so this diagnostic measures agreement with a different quantity.

## Self-play and Mortal-S42 Evaluation

**Evaluation runs complete.** Greedy self-play with the same policy in all four seats profiles how the agent plays. Fixed-opponent evaluation rotates one learner through all four seats against three Mortal-S42 agents. Reports summarize rank, final score, hand wins, deal-ins, and other behavior. The matched 100-game curriculum comparison and the 1,000-game standard and imitation evaluations use separate protocols and are reported separately.

## Mahjong Replay Viewer

**Viewer and offline exports verified.** The RiichiEnv-based viewer supports step-by-step inspection of draws, discards, calls, riichi, hands, score changes, and final standings. It can navigate by match, hand, and seat perspective. Offline galleries were verified for complete 100-game evaluation sets.

## Public Materials

This repository contains the research overview, aggregate results, and pooled learning curves. Benchmark specifications, position-selection rules, curriculum schedules, training implementations, model weights, datasets, and internal experiment records remain with the research materials. See the [reproducibility and implementation handoff](docs/reproducibility.md) for the current availability of artifacts and what is needed to reproduce an experiment. Do not assume a reported experiment can be run from a public clone alone.
