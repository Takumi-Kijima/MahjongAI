# Mahjong AI

An ongoing project exploring sample-efficient and computationally efficient approaches to developing a strong Riichi Mahjong agent through imitation learning, reinforcement learning, and curriculum learning.

The goal is to investigate how domain knowledge, model architecture, and the design of training experiences can improve learning efficiency under limited computational resources.

**Status:** Under development. Concrete PD2 imitation training and the official 1,000-hanchan pre-PPO evaluation are complete. Mixed self-play PPO has reached update 69. The evaluations to date have yet to establish a gain in playing strength.

## What Is Mahjong?

Riichi Mahjong (Japanese mahjong) is a four-player strategy game in which players draw and discard tiles to construct winning hands. Players can also claim certain tiles discarded by opponents. Winning hands earn points according to their composition and the circumstances of the win. A match consists of multiple hands, and players compete for the highest final placement.

Unlike chess and Go, mahjong involves both imperfect information and stochasticity. Players cannot observe their opponents' concealed hands or the order of the remaining tiles. They must make decisions based on their own hand, publicly available information, and beliefs about the hidden state of the game.

### Decision Quality and Uncertainty

Making the best possible decision does not guarantee a favorable outcome. Conversely, a poor decision may lead to a favorable outcome by chance. For example, a strategically sound discard may result in a loss, while a risky discard may happen to lead to a win. **The quality of a decision must therefore be distinguished from its realized outcome.**

An agent must learn to maximize expected long-term performance under uncertainty. Moreover, maximizing the probability of winning an individual hand does not necessarily maximize the probability of achieving a favorable final placement. The appropriate strategy depends on the current scores, remaining rounds, and opponents' behavior.

These properties make mahjong an interesting domain for studying decision-making under uncertainty, multi-agent learning, long-term credit assignment, and context-dependent risk management.

## Model Architecture

The current prototype combines a convolutional neural network (CNN) with a Transformer encoder. Rather than training separate policies for discarding, calling, declaring Riichi, and other actions, the model uses a shared state representation and a unified policy that scores legal action candidates.

The CNN extracts local patterns from numbered tiles, while the Transformer integrates tile information, action history, and global game context. Each legal action is evaluated using its embedding, the relevant contextual tile representation, and the global state representation. A legality mask excludes invalid or padded action candidates.

### Concrete Action Representation

The policy evaluates a variable-length set of concrete legal actions.

The action representation distinguishes:

- Hand discards (tedashi) and drawn-tile discards (tsumogiri).
- Red and non-red tile variants.
- Different tile combinations used in melds.
- Different types and tile selections of kan.
- Riichi declarations combined with their associated discards.

A single shared policy network evaluates these candidates. Sequential execution required by the simulator is handled separately from the policy representation.

```mermaid
flowchart TD
    A[Numbered Tile Features] --> B[Shared CNN]
    C[Honor Tile Features] --> D[Honor Tile Projection]
    E[Action History] --> F[Event Embedding]
    G[Scores and Game Context] --> H[Global Embedding]
    B --> I[Transformer Encoder]
    D --> I
    F --> I
    H --> I
    I --> J[Contextual Tile and Global Representations]
    K[Legal Action Candidates] --> L[Action Embedding]
    J --> M[Unified Policy Head]
    L --> M
    M --> N[Masked Action Distribution]
    J --> O[Value Head]
    O --> P[State Value]
```

*Current prototype architecture. PPO uses the value head as its critic.*

## Proposed Learning Framework

The proposed framework consists of two main phases: imitation learning to obtain an initial policy, followed by reinforcement learning to improve it. Curriculum learning is used to control the distribution of training experiences during reinforcement learning.

```mermaid
flowchart TD
    A[High-ranking Human Players] --> C[Expert Demonstrations]
    B[Strong Mahjong AI Agents] --> C
    C --> D[Data Selection and Preprocessing]
    subgraph IL[Phase 1: Imitation Learning]
        D --> E[Training Data]
        E -.-> F[Optional Data Augmentation]
        E --> G[Supervised Learning]
        F --> G
    end
    G --> H[Pretrained Policy]
    subgraph RL[Phase 2: Reinforcement Learning]
        I[Standard Self-play] --> L[Experience Collection]
        J[Curriculum Learning] --> L
        L --> M[Policy Optimization]
        M --> L
    end
    H --> L
    H --> M
    M --> N[Trained Policy]
    N --> O[Performance Evaluation]
```

### 1. Imitation Learning

Imitation learning is intended to provide a strong initialization for reinforcement learning, rather than to reproduce an expert policy perfectly.

Two potential sources of expert demonstrations are considered:

- **High-ranking human players:** Select gameplay data based on the player's rank at the time of each match, initially focusing on players ranked 8-dan or above on Tenhou. Only actions taken by eligible players are used as expert labels.
- **Strong mahjong AI agents:** Generate gameplay data through offline matches involving existing strong agents, such as Mortal. This avoids accidental human errors such as misclicks and may provide additional supervision through action-value estimates when available.

Data collection and model-based supervision are subject to the applicable data and model usage conditions. The effectiveness of these sources will be evaluated experimentally.

#### Grouped Policy Distillation

The current teacher is Mortal-S42. Its action-value estimates are converted into teacher probabilities using a masked softmax with temperature T = 2.0 (PD2).

When multiple concrete actions correspond to the same coarse teacher action, their student probabilities are summed before computing the KL divergence. This avoids imposing arbitrary probability assignments within an action group.

For Riichi declaration and discard, joint teacher probabilities are constructed from the declaration probability and the conditional discard distribution. Existing teacher estimates are reused whenever possible, with supplementary inference for necessary counterfactual decisions.

The CNN-Transformer policy is trained directly from random initialization. No intermediate student model or transfer-learning stage is required.

#### Imitation Learning Results

Concrete PD2 was trained from scratch on Mortal-S42 self-play in RiichiEnv 0.4.11. The model has **1,416,066 total parameters**, of which 1,415,937 were trainable during imitation. Training ran for **5 epochs** and **23,095 optimizer steps** at a teacher temperature of **2.0**. The Slurm job elapsed time was **25 min 15 s**. AdamW used a learning rate of 3e-4, weight decay of 0.01, and a batch size of 128.

| Split | Hanchan | Total decisions | Decisions with multiple legal actions |
| --- | ---: | ---: | ---: |
| Training | 1,000 | 619,906 | 591,130 |
| Validation | 128 | 81,791 | 78,046 |

Only decisions with multiple legal actions entered optimization. Checkpoint selection used validation KL on that subset.

| Epoch | Validation accuracy | Validation KL divergence | Greedy Q-regret |
| ---: | ---: | ---: | ---: |
| 0 | 29.87% | 0.885528 | 4.647883 |
| 1 | 80.66% | 0.115826 | 0.270078 |
| 2 | 84.03% | 0.086522 | 0.183585 |
| 3 | 85.28% | 0.072872 | 0.151448 |
| 4 | 86.34% | 0.065752 | 0.143150 |
| 5 | 87.17% | 0.062199 | 0.127294 |

Accuracy measures top-1 agreement after aggregating student probabilities into Mortal action groups. At epoch 5, selecting the top concrete action first and then mapping it to a teacher label gave 87.10% agreement. Greedy Q-regret uses Mortal's main Q-values and covers conditional riichi and kan choices only to the extent reflected by that head. Table values use the full validation split.

![Concrete PD2 validation accuracy, KL divergence, and greedy Q-regret at epochs 0 through 5](figures/concrete-pd2-learning-curves.png)

Each marker is a logged validation measurement. Epoch 0 is the untrained model.

**Final policy entropy.** The following epoch-5 measurements cover the 78,046 validation decisions with multiple legal actions.

| Distribution | Mean entropy (nats) |
| --- | ---: |
| Mortal teacher action groups | 1.072823 |
| Student probabilities aggregated into teacher action groups | 1.150483 |
| Student concrete actions | 1.163831 |

Mean normalized concrete-action entropy was 0.553284. Entropy was measured separately at the final checkpoint.

### 2. Domain-aware Data Augmentation (Optional)

Mahjong contains structural symmetries that can potentially improve sample efficiency. For example, exchanging the character and circle suits preserves many relevant game properties. More general suit permutations and rank reflections require additional care because they may alter dora relationships or scoring patterns.

A preliminary implementation includes conditional suit permutations and rank reflections. Such transformations are not all exact game symmetries and may introduce label inconsistencies.

The initial large-scale training plan prioritizes collecting sufficient high-quality original data, without augmentation. Data augmentation will be investigated if data availability or sample efficiency becomes a limiting factor.

### 3. Reinforcement Learning

The implemented PPO actor-critic initializes the actor from Concrete PD2 and zero-initializes the value head for a fresh PPO run. It samples actions in CPU rollouts and optimizes on GPU. Ordinary self-play trains on all four seats. Mixed self-play rotates a frozen Concrete PD2 policy through one seat and optimizes only the three learner trajectories. GAE is computed independently for each learner seat. A joint riichi-and-discard choice counts as one policy decision. External matches use greedy action selection.

Each player's round-level reward is their score change divided by 10,000, credited to their last decision of the round. The final decision also receives a placement bonus (uma) of +3, +1, −1, or −3 for first through fourth. With gamma set to 1, total reward equals the final point change plus the placement adjustment in points, divided by 10,000. The reward excludes oka and hand-specific shaping.

| PPO hyperparameter | Value |
| --- | ---: |
| Learning rate | 3e-5 |
| Clipping range | 0.1 |
| Entropy coefficient | 0.01 |
| Value loss coefficient | 0.5 |
| Discount (gamma) | 1.0 |
| GAE lambda | 0.99 |
| Optimization epochs per update | 2 |
| Minibatch size | 128 |
| Hanchan per update | 4 in pilots, 64 in longer runs |

#### Completed PPO Experiments

- The ordinary and mixed pilots each completed two updates on eight hanchan, verifying the training loop.
- Longer runs initially encountered CPU/GPU replay-consistency errors. Ordinary self-play completed nine updates on 576 hanchan before the tenth update stopped. Mixed self-play completed eight updates on 512 hanchan before its ninth update stopped.
- Disabling GPU TF32 and the multi-head attention fast path brought replay differences below the existing threshold in a full-size trial. Mixed training then continued through update 33 and update 69. The two continuation runs added 1,536 and 2,304 hanchan, respectively. They restored the actor, critic, optimizer, and update counter and seeded fresh random streams.

#### PPO Match Results

The table compares policies within each evaluation size using the same starting seed sequence, rotating learner seat, default Tenhou rules, and three Mortal-S42 opponents. The 100-hanchan comparison uses the first 100 seeds of the full baseline.

| Policy | Hanchan | Average rank | Average final score | Win rate | Deal-in rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| Concrete PD2 (pre-PPO) | 1,000 | 2.668 | 22,918.7 | 21.05% | 14.98% |
| Mixed PPO pilot, update 2 | 1,000 | 2.662 | 23,064.4 | 20.71% | 15.14% |
| Concrete PD2 (pre-PPO) | 100 | 2.42 | 26,395 | 23.33% | 10.69% |
| Mixed PPO, update 33 | 100 | 3.01 | 18,338 | 13.99% | 16.23% |
| Mixed PPO, update 69 | 100 | 3.28 | 13,265 | 10.22% | 20.06% |

At 1,000 hanchan, the pilot's average rank shifted from 2.668 to 2.662, while win rate fell and deal-in rate rose. These mixed changes leave a playing-strength gain unestablished. At 100 hanchan, both later checkpoints finished worse than the matched pre-PPO policy, with lower win rates and higher deal-in rates. The small shared seed subset limits the precision and generalizability of those results.

#### Future Curriculum Learning

The PPO results above use standard game starts. The following curricula are proposed experiments.

- **Rare Hands** — Start from valid states near yakuman or uncommon hands such as honroutou (All Terminals and Honors), then move the starting point earlier as the policy learns to complete them.
- **Level 0** — Start at decision points where the learner already has a legal win. Use the subsequent game return to learn when to accept or pass in context.
- **All-last** — Sample South 4 positions across score gaps and standings to train decisions that depend on final placement.
- **Push/Fold** — Sample positions facing attacks such as an opponent's riichi or a pon of dora tiles, and learn the risk of continuing the hand under different score and hand conditions.

Replay existing game records up to a selected decision to reconstruct a legal simulator state. Start PPO rollouts from that state and let the current policy choose the continuation. The recorded action supplies no imitation label in these rollouts. Vary turn number, scores, and discard histories by sampling or constructing compatible prefixes. Any randomized state must preserve tile counts, public history, turn order, and legal actions, with observations restricted to what each player can see.

Evaluate a mixture of curriculum starts and ordinary self-play under the same match reward. An additional experiment could pretrain the critic on returns from policy rollouts before enabling actor updates, then compare it with the current zero-initialized value head.

## Evaluation

The evaluation framework focuses on both playing strength and learning efficiency:

| Metric | Purpose |
| --- | --- |
| Average final placement and placement distribution | Overall playing strength |
| Hand win rate and deal-in rate | Offensive and defensive performance |
| Riichi declaration rate and calling rate | Behavioral characteristics |
| Grouped KL divergence | Teacher distribution approximation |
| Teacher action-group agreement | Imitation learning performance |
| Expected and greedy teacher Q-regret | Teacher-relative decision quality |
| Performance against existing AI agents | Relative playing strength |
| Performance on selected game situations | Acquisition of rare strategic skills |
| Environment interactions and computational cost | Sample and computational efficiency |

Ablation studies will compare training with and without augmentation, imitation learning, and curriculum learning. Playing strength will be evaluated over repeated matches under consistent rules and opponent settings to account for stochastic outcomes.

### Evaluation Against Mortal-S42

The official pre-PPO baseline covers **1,000 hanchan** under RiichiEnv's default Tenhou rules. One Concrete PD2 agent used greedy concrete action selection and rotated seats across games. Three Mortal-S42 agents filled the other seats. Mortal statistics pool all 3,000 opponent seat-games.

| Metric | Concrete PD2 | Mortal-S42 |
| --- | ---: | ---: |
| Average rank | 2.668 | 2.444 |
| Average final score | 22,918.7 | 25,693.8 |
| First place | 20.40% (204) | 26.53% (796) |
| Second place | 23.10% (231) | 25.63% (769) |
| Third place | 25.80% (258) | 24.73% (742) |
| Fourth place | 30.70% (307) | 23.10% (693) |
| Win rate | 21.05% | 22.07% |
| Deal-in rate | 14.98% | 12.65% |
| Riichi rate | 17.55% | 19.11% |
| Open-hand rate | 28.11% | 29.75% |
| Average win points | 6,603.7 | 6,751.9 |
| Average deal-in points lost | 5,572.9 | 5,206.6 |
| Average winning turn | 11.84 | 11.87 |

| Win type | PD2 wins | PD2 share | PD2 mean points | Mortal wins | Mortal share | Mortal mean points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Riichi | 904 | 41.11% | 9,029.0 | 3,021 | 43.67% | 8,691.7 |
| Dama (closed, without riichi) | 307 | 13.96% | 5,662.2 | 781 | 11.29% | 6,526.2 |
| Open hand | 988 | 44.93% | 4,677.2 | 3,116 | 45.04% | 4,927.7 |

Win, deal-in, riichi, and open-hand rates use player-rounds. Win-type shares use win claims. Point averages use recorded win-event deltas, which can include honba and riichi deposits. Average deal-in loss is per claim paid as the direct discarder. The winning turn is the winner's own prior discards plus one.

Relative to the pooled Mortal seats, PD2 dealt in more often and lost more points per deal-in claim. All 1,000 learner discard traces and all 1,928 selected riichi discards passed verification.

## Future Work

- Large-scale collection and selection of high-quality expert data.
- Scaling grouped policy distillation from existing mahjong AI agents.
- Integration testing of concrete action execution.
- Evaluation of sample efficiency and computational efficiency.
- Comparison of unified and action-specific policy architectures.
- Comparison of on-policy and off-policy reinforcement learning methods.
- Evaluation of curriculum learning against standard self-play.
- Adaptive curriculum design based on identified weaknesses in the current policy.
- Investigation of policy adaptation to changes in game rules and scoring systems.

## Project Status and Responsible Release

The project has completed the initial imitation baseline and PPO experiments described above. Systematic ablations and held-out evaluations of later checkpoints remain future work.

The repository focuses on source code, model architectures, training algorithms, and experimental findings. Trained model weights will not be publicly released to mitigate the risk of cheating in online mahjong. Third-party gameplay data and derived training datasets will not be redistributed through this repository.

## References

- Florensa et al. (2017). [Reverse Curriculum Generation for Reinforcement Learning](https://proceedings.mlr.press/v78/florensa17a.html).
- Schulman et al. (2017). [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347).
- Christodoulou (2019). [Soft Actor-Critic for Discrete Action Settings](https://arxiv.org/abs/1910.07207).
