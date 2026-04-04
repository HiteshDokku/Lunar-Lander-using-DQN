# 🛰️ Lunar Lander using Deep Q-Learning (DQN)

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)](#)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=for-the-badge&logo=tensorflow&logoColor=white)](#)
[![OpenAI Gym](https://img.shields.io/badge/OpenAI%20Gym-0.24.0-lightgrey?style=for-the-badge)](#)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-green.svg?style=for-the-badge)](#)

## 📘 Project Overview

This project implements a **Deep Q-Learning (DQN)** agent to solve the **Lunar Lander** environment (`LunarLander-v2`) from OpenAI Gym. The goal is to train an autonomous agent capable of safely landing a lunar module on a designated landing pad on the moon's surface using reinforcement learning techniques. 

By utilizing trial and error, the agent learns optimal control strategies (thrust direction and magnitude). A Deep Neural Network is used to approximate the Q-values, guiding the spacecraft's decisions across a continuous state space.

---

## 🚀 Tech Stack

- **Language:** Python
- **Deep Learning Framework:** TensorFlow / Keras
- **RL Environment:** OpenAI Gym (`gym==0.24.0`)
- **Scientific Computing:** NumPy
- **Visualization:** PIL, PyVirtualDisplay

---

## 🎯 Problem Definition

- **Goal:** Land the spacecraft smoothly and precisely between the flags (coordinates `(0,0)`) with zero crashes. The environment is considered "solved" when the agent achieves an average score of **200 points**.
- **Observation Space:** 8 continuous state variables:
  - $(x, y)$ coordinates
  - Linear velocities $(\dot{x}, \dot{y})$
  - Angle $\theta$ and angular velocity $\dot{\theta}$
  - Boolean indicators for left and right leg ground contact.
- **Action Space:** 4 discrete actions:
  - `0`: Do nothing
  - `1`: Fire right engine
  - `2`: Fire main engine
  - `3`: Fire left engine

### 🏆 Reward System
- **Positive:** Landing safely, moving slower, legs contacting the ground (+10 points per leg).
- **Negative:** Crashing (-100 points), moving away from the pad, tilting, firing the main engine (-0.3 points/frame), or firing side engines (-0.03 points/frame).

---

## 🧠 System Architecture & Algorithm

The agent is trained using **Deep Q-Learning**, an off-policy value-based method that marries classic Q-Learning with deep neural networks to handle continuous observation spaces. 

### Core Components
1. **Experience Replay Buffer:** Stores past experiences `(state, action, reward, next_state, done)` as named tuples. This breaks the correlation between consecutive experiences, allowing the network to learn from a randomized mini-batch of past interactions.
2. **Q-Network:** The primary neural network used to select actions based on current states.
3. **Target $\hat{Q}$-Network:** A secondary, periodically updated network used to generate stable target values ($y$) to calculate the Mean Squared Error (MSE) loss. It utilizes a **soft update** strategy to prevent training oscillations.
4. **$\epsilon$-Greedy Policy:** Balances *exploration* (taking random actions) and *exploitation* (taking the best-known action) by gradually decaying epsilon from `1.0` down to `0.01`.

### 🏗️ Neural Network Architecture
Both the Q-Network and the Target Network share the exact same architecture:
- **Input Layer:** Shape `(8,)` (Observation Space)
- **Hidden Layer 1:** 64 units, `ReLU` activation
- **Hidden Layer 2:** 64 units, `ReLU` activation
- **Output Layer:** 4 units (Action Space), `Linear` activation

---

## ⚙️ Hyperparameters

The following hyperparameter configuration was used to achieve successful convergence:

| Parameter | Value | Description |
| :--- | :--- | :--- |
| **Memory Size** | `100,000` | Maximum capacity of the Experience Replay buffer |
| **Gamma ($\gamma$)** | `0.995` | Discount factor for future rewards |
| **Alpha ($\alpha$)** | `1e-3` | Learning rate for the Adam Optimizer |
| **Update Frequency** | `4` | Perform a learning update every 4 time steps |
| **Max Episodes** | `2000` | Maximum number of training episodes |
| **Max Timesteps** | `1000` | Maximum steps per episode before forced termination |

---

## 📈 Training and Results

The training loop continuously evaluates the agent's performance. Every time the agent's moving average over the last 100 episodes hits **200.0 or higher**, the environment is considered solved. 

*Using the default parameters, the agent successfully solves the `LunarLander-v2` environment in approximately 400-500 episodes.*

Upon successfully solving the environment, the trained weights are saved to `lunar_lander_model.h5`.

---

## ⚖️ License
This project is licensed under the **Apache License 2.0**. See the [LICENSE](./LICENSE) file for more details.
