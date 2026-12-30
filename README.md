# Q-Learning Grid World Agent

A clean Python / NumPy implementation of tabular **Q-Learning** (model-free Reinforcement Learning) training an agent to navigate a 3×3 Grid World from `(0, 0)` to `(2, 2)` while avoiding obstacles.

## Highlights
- **Environment:** 3×3 discrete grid with start, goal (`+100`), obstacle/wall penalty (`-10`), and step penalty (`-1`) to encourage shortest-path convergence.
- **Training Configuration:** ε-greedy exploration (`ε = 0.3`), learning rate (`α = 0.3`), discount factor (`γ = 0.99`), trained over `10,000` episodes.
- **Output:** Learned Q-Table mapping every `(state, action)` pair to its expected cumulative reward.

## Usage
```bash
jupyter notebook qlearning.ipynb
```
