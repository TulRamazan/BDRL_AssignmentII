# BDRL_AssignmentII

# Markov Decision Processes and Dynamic Programming for Stochastic Warehouse Robot Navigation

An educational project in **Google Colab (Python)** focused on modeling the stochastic navigation of a warehouse robot using Markov Decision Processes (MDP) and dynamic programming methods.

## Problem Overview

The warehouse environment is represented as a discrete grid (GridWorld) containing obstacles, loading/unloading zones, penalties for collisions, and stochastic transitions (e.g., slipping, deviating from the intended direction, or movement delays). The agent's goal is to find an optimal policy, $\pi^*(s)$, that maximizes the expected discounted return.

### MDP Formalization
Defined by the tuple $\langle \mathcal{S}, \mathcal{A}, \mathcal{P}, \mathcal{R}, \gamma \rangle$:
- $\mathcal{S}$ — the set of possible states (robot coordinates; may also include cargo status or battery level, if applicable).
- $\mathcal{A}$ — the set of actions (e.g., `UP`, `DOWN`, `LEFT`, `RIGHT`, `WAIT`).
- $\mathcal{P}(s' \mid s, a)$ — the state transition probabilities.
- $\mathcal{R}(s, a, s')$ — the reward/penalty function.
- $\gamma \in [0, 1)$ — the discount factor. Bellman optimality equation for the state-value function:

$$V^*(s) = \max_{a \in \mathcal{A}} \sum_{s' \in \mathcal{S}} \mathcal{P}(s' \mid s, a)\left[\mathcal{R}(s, a, s') + \gamma V^*(s')\right]$$

## Implemented Algorithms

- **Value Iteration** — updating $V(s)$ until convergence within a specified threshold $\theta$, followed by the extraction of a greedy policy.
- **Policy Iteration** — alternating between Policy Evaluation and Policy Improvement steps.
- **Comparison of Strategies** — evaluating convergence, number of iterations, final average return, and robustness to transition noise.
