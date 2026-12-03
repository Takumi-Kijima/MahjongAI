# Mahjong AI

An ongoing project exploring sample-efficient and computationally efficient approaches to developing a strong Riichi Mahjong agent through imitation learning, reinforcement learning, and curriculum learning.

The goal is to investigate how domain knowledge, model architecture, and the design of training experiences can improve learning efficiency under limited computational resources.

**Status:** Under development. The unified concrete-action policy and grouped policy distillation have passed preliminary training tests. A larger imitation-learning pilot is underway.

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

The policy evaluates a variable-length set of concrete legal actions rather than relying on a fixed 46-action output space.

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

*Current prototype architecture. The value head is intended for a PPO-style actor-critic implementation; the critic architecture may change for other reinforcement learning algorithms.*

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

#### Preliminary Implementation Results

- Environment: RiichiEnv 0.4.11, without engine modifications.
- Teacher replay audit: 25 matches.
- Original teacher decisions: 14,781.
- Unified teacher decisions: 14,582.
- Native action reconstruction audit: 9,324 decisions across 10 matches.
- Reconstructed action-set agreement: 9,324 / 9,324.
- Incorrect semantic additions in the sampled native audit: 0.
- Preliminary concrete-action policy training completed successfully.

These results validate the implementation on sampled cases, rather than establish exhaustive action-space correctness or competitive playing strength.

The current PD2 imitation-learning pilot uses 1,000 training matches and 128 validation matches. The test split remains unused.

### 2. Domain-aware Data Augmentation (Optional)

Mahjong contains structural symmetries that can potentially improve sample efficiency. For example, exchanging the character and circle suits preserves many relevant game properties. More general suit permutations and rank reflections require additional care because they may alter dora relationships or scoring patterns.

A preliminary implementation includes conditional suit permutations and rank reflections. Such transformations are not all exact game symmetries and may introduce label inconsistencies.

The initial large-scale training plan prioritizes collecting sufficient high-quality original data, without augmentation. Data augmentation will be investigated if data availability or sample efficiency becomes a limiting factor.

### 3. Reinforcement Learning

The pretrained policy will be further optimized through self-play. The objective is to improve expected final placement, rather than to maximize hand-level winning probability alone.

Both on-policy methods, such as Proximal Policy Optimization (PPO), and off-policy methods, such as Discrete Soft Actor-Critic (Discrete SAC), are under consideration. PPO serves as an initial baseline, while off-policy methods may offer advantages through experience reuse. No algorithm has been selected as definitively superior for this task.

#### Curriculum Learning

Some strategically important situations occur infrequently during regular gameplay. To increase exposure to such situations, training will include deliberately constructed game states in addition to standard self-play.

Examples include:

- Rare, high-value hands such as yakuman.
- Final-round decisions under specific score and placement conditions.
- Situations where declining a legal winning opportunity may improve final placement.
- Strategic calls to cancel Ippatsu (a bonus for winning within one uninterrupted turn after declaring Riichi) or alter the final draw.
- Situations where intentionally dealing into another player's hand may improve expected final placement.

For rare hands, reverse curriculum learning may be employed by starting from valid states close to completion and gradually moving toward earlier stages of hand development.

The objective is to improve learning efficiency by providing more opportunities to experience strategically important situations, without introducing artificial rewards for specific actions. Constructed states must be consistent with the game rules and the information available to the agent. Standard self-play will remain part of training to avoid excessive specialization.

## Evaluation

The planned evaluation focuses on both playing strength and learning efficiency:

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

The project is in its development and preliminary experimentation stage. Large-scale training, systematic ablation studies, and comprehensive performance evaluations are pending. No claims about competitive playing strength are made at this stage.

The repository focuses on source code, model architectures, training algorithms, and experimental findings. Trained model weights will not be publicly released to mitigate the risk of cheating in online mahjong. Third-party gameplay data and derived training datasets will not be redistributed through this repository.

## References

- Florensa et al. (2017). [Reverse Curriculum Generation for Reinforcement Learning](https://proceedings.mlr.press/v78/florensa17a.html).
- Schulman et al. (2017). [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347).
- Christodoulou (2019). [Soft Actor-Critic for Discrete Action Settings](https://arxiv.org/abs/1910.07207).
