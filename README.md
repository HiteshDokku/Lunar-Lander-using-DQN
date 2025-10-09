# 🛰️ Lunar Lander using Deep Q-Learning (DQN)

## 📘 Project Overview
This project implements a **Deep Q-Learning (DQN)** agent to solve the **Lunar Lander** environment from OpenAI Gym.  
The goal is to train an autonomous agent capable of safely landing a lunar module on a designated landing pad using **reinforcement learning** techniques.

The agent learns optimal control strategies (thrust direction and magnitude) through trial and error, using a **neural network** to approximate Q-values and guide its decisions in continuous state space.

---

## 🎯 Problem Definition

- **Environment:** `LunarLander-v2` from `gymnasium` / `gym`  
- **Goal:** Land the spacecraft smoothly and precisely between the flags with **minimum fuel usage** and **no crash**  

**Observation Space:** 8 continuous state variables (position, velocity, angle, etc.)  
**Action Space:** 4 discrete actions:

1. Do nothing  
2. Fire left engine  
3. Fire main engine  
4. Fire right engine  

**Reward Function:**
- ✅ Positive reward for landing safely near the pad  
- ❌ Negative reward for crashing or going out of bounds  
- ⛽ Small penalties for firing engines to encourage fuel efficiency  

---

## 🧠 Reinforcement Learning Approach

The agent is trained using **Deep Q-Learning**, an off-policy **value-based** method that combines Q-Learning with deep neural networks.

**Algorithm Highlights:**
- 💾 **Replay Buffer:** Stores past experiences `(state, action, reward, next_state, done)` for sampling and training stability  
- 🎯 **Target Network:** A secondary network updated periodically to stabilize learning  
- 🎲 **Epsilon-Greedy Policy:** Balances exploration (random actions) and exploitation (best-known actions)  
- 🔄 **Experience Replay:** Random sampling from memory to break correlations between consecutive experiences  

**Q-Network Architecture:**
- **Input Layer:** 8 neurons (state space)  
- **Hidden Layers:** 2–3 fully connected layers (64–128 units each, ReLU activation)  
- **Output Layer:** 4 neurons (Q-value for each action)  

---

## 🧩 Project Structure
├── C3_W3_A1_Assignment.ipynb # Main Jupyter notebook
├── README.md # Project documentation
├── models/ # (Optional) Saved models and weights
├── results/ # (Optional) Plots and training logs
└── requirements.txt # (Optional) Dependencies list


---

## ⚙️ Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/lunar-lander-dqn.git
cd lunar-lander-dqn

🧑‍💻 Author

Hitesh Dokku
Machine Learning Enthusiast | Reinforcement Learning Researcher
📧 hitesh.dokku@gmail.com


