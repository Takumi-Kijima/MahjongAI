# MahjongAI

MahjongAI studies how agents learn to play four-player Riichi Mahjong and how to measure that learning. The project compares imitation learning, reinforcement learning from scratch, and curriculum learning in a game with hidden information, chance, and placement-based incentives. A shared CNN–Transformer model scores concrete legal actions and provides a value estimate for reinforcement learning.

**Research status · December 12, 2026.** The Basic Skill Benchmark pilot, standard and curriculum training runs, actor–critic diagnostics, and fixed-opponent and self-play evaluations produced results. The Advanced Strategic Decision Benchmark is planned, and controlled comparisons of learning efficiency remain open.

[Aggregate results and learning curves](docs/research-progress.md)

## Basic Skill Benchmark

**Pilot evaluation complete.** A fixed benchmark tracks basic decision quality across saved policies. Greedy accuracy measures how often the highest-scoring legal action matches an accepted answer. Correct-action probability measures the average policy probability assigned to all accepted actions. The pilot tracked both metrics for imitation learning, standard reinforcement learning, and curriculum learning.

**Ongoing research.** The benchmark is provisional. Some curriculum evaluation cases share source matches with training starts. The same direction of change was observed in checks that excluded those source matches. Benchmark scores describe performance on this cohort.

## Advanced Strategic Decision Benchmark

**Planned.** This benchmark is intended to test strategic and placement-sensitive decisions under uncertainty. The evaluation design and answer validation remain open. The project has yet to report validated scores.

## Reinforcement Learning from Scratch

**Baseline training and evaluations complete.** Standard PPO runs trained a learner policy without imitation initialization. The baseline reached 797 updates before work shifted to curriculum learning. The latest completed fixed-opponent evaluation used update 745 and averaged rank 3.673 over 1,000 matches against three Mortal-S42 opponents. Earlier imitation-trained policies provide separate reference points.

## Curriculum Learning

**Pilot training and evaluations complete.** Several curricula trained policies from scratch and were tracked against the same Basic Skill Benchmark. One continuation raised both aggregate benchmark metrics, while a separate continuation lowered both. The later continuation also finished slightly worse in its matched 100-game Mortal-S42 comparison.

**Ongoing research.** Comparisons against standard PPO account for cumulative learner decisions. Differences in episode scope, rewards, and evaluation checkpoints limit conclusions about sample efficiency and playing strength.

## Actor–Critic Evaluation

**Pilot diagnostics complete.** The actor was evaluated on legal-action choices. Critic estimates were compared with immediate settlement scores on a held-out evaluation cohort. The critic showed a positive association with settlement scores and substantial prediction error. Its training target is the expected return under the policy, so this diagnostic measures agreement with a different quantity.

## Self-play and Mortal-S42 Evaluation

**Evaluation runs complete.** Greedy self-play with the same policy in all four seats profiles how the agent plays. Fixed-opponent evaluation rotates one learner through all four seats against three Mortal-S42 agents. Reports summarize rank, final score, hand wins, deal-ins, and other behavior. The matched 100-game curriculum comparison and the 1,000-game standard and imitation evaluations use separate protocols and are reported separately.

## Mahjong Replay Viewer

**Viewer and offline exports verified.** The RiichiEnv-based viewer supports step-by-step inspection of draws, discards, calls, riichi, hands, score changes, and final standings. It can navigate by match, hand, and seat perspective. Offline galleries were verified for complete 100-game evaluation sets.

## Public Materials

This repository update contains the research overview, aggregate results, and pooled learning curves. Benchmark specifications, position-selection rules, curriculum schedules, training implementations, model weights, datasets, and internal experiment records remain with the research materials.
