# 🚀 Lunar Lander AI: Reinforcement Learning & Reward Shaping

An AI-powered rocket landing project using **Reinforcement Learning (RL)**, where an autonomous agent learns to land a rocket safely through trial and error.

This project explores how reward functions influence AI behaviour, demonstrates the concept of **Reward Hacking**, and investigates how better reward design can encourage the desired behaviour.

## 📌 Project Overview

The project uses the Lunar Lander simulation from Gymnasium. Instead of manually controlling the rocket, an AI agent observes its environment, selects actions, receives rewards, and gradually learns how to land.

The main objective is not only to train an AI to land successfully but also to understand how reward design affects its learning process.

## 🎯 Objectives

- Train an autonomous rocket-landing agent.
- Understand Reinforcement Learning and Proximal Policy Optimization (PPO).
- Experiment with custom reward functions.
- Demonstrate Reward Hacking through a deliberately flawed reward function.
- Investigate ways to improve reward design.
- Compare agent performance under different reward strategies.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development and execution environment |
| Gymnasium | Lunar Lander simulation |
| Box2D | Physics simulation |
| Stable-Baselines3 | PPO implementation |
| PyTorch | Neural network computations |
| NumPy | Numerical operations |
| Matplotlib | Visualization and comparison graphs |

## 🧠 How It Works

The AI follows a Reinforcement Learning cycle:

1. **Observation:** Receives eight numerical values describing the rocket's position, velocity, angle, rotation and landing-leg contact.
2. **Action:** Selects one of four possible actions.
3. **Reward:** Receives positive or negative feedback based on its behaviour.
4. **Learning:** PPO updates the neural network policy based on collected experience.

This process repeats across multiple episodes until the agent learns a better landing strategy.

## 🎮 Available Actions

The agent can perform four actions:

- Do nothing.
- Fire the left-side engine.
- Fire the main engine.
- Fire the right-side engine.

## 🧪 Experiments

### Experiment 1: Original PPO Agent

Train an agent using the built-in Lunar Lander reward function.

The objective is to learn a safe landing strategy without modifying the original reward system.

### Experiment 2: Reward Hacking

Introduce a custom reward rule:

**Give +1 reward for every frame the rocket remains upright and moves slowly.**

This creates a potential unintended behaviour: the agent may learn to hover instead of landing because remaining in the air can generate additional rewards.

This demonstrates **Reward Hacking** — exploiting a reward function without achieving the intended objective.

### Experiment 3: Improved Reward Design

Modify the reward strategy by:

- Removing the repeated hovering bonus.
- Adding a small penalty for every additional frame.
- Encouraging the agent to complete its landing task rather than unnecessarily waiting.

The objective is to investigate whether this reward design improves the agent's behaviour.

## 📊 Model Evaluation

All three agents are evaluated using the original Lunar Lander reward function.

Evaluation includes:

- Average reward over 10 episodes.
- Landing behaviour.
- Comparison of reward scores.
- Visual inspection of recorded videos.

The Lunar Lander benchmark considers an average reward of 200 or more as a solved environment.

## 📂 Project Structure

```text
Lunar-Lander-Reinforcement-Learning/
│
├── Lunar_Lander_Reward_Shaping.ipynb
│
├── README.md
│
├── requirements.txt
│
├── results/
│   └── comparison_graph.png
│
└── videos/
    ├── random_agent.mp4
    ├── original_agent.mp4
    └── reward_hacking_agent.mp4
```

## ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/Shrayashee-Saha/lunar-lander-reinforcement-learning/git
```

2. Open the notebook in Google Colab.

3. Install the required dependencies.

4. Run the notebook cells sequentially.

5. Train the three PPO models.

6. Evaluate the models and compare their results.

## 📚 Key Concepts Learned

- Reinforcement Learning
- Artificial Neural Networks
- Proximal Policy Optimization (PPO)
- Reward Functions
- Reward Shaping
- Reward Hacking
- Environment Simulation
- Model Training and Evaluation

## 🌱 Future Improvements

- Experiment with different reward functions.
- Compare different PPO hyperparameters.
- Investigate alternative reinforcement learning algorithms.
- Improve landing accuracy and consistency.
- Visualize training performance over time.

## 👩‍💻 Author

**Shrayashee Saha**

Computer Science and Engineering Student

## ⭐ Acknowledgements

- [Gymnasium](https://gymnasium.farama.org/)
- [Stable-Baselines3](https://stable-baselines3.readthedocs.io/)
- [Hugging Face Deep Reinforcement Learning Course](https://huggingface.co/learn/deep-rl-course/)

---

*Exploring how an AI learns, makes mistakes, and improves through reinforcement learning.* 🚀
