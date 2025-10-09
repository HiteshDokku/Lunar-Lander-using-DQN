<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lunar Lander DQN</title>
    <style>
        body { font-family: Arial, sans-serif; line-height: 1.6; padding: 20px; background-color: #f9f9f9; color: #333; }
        h1, h2, h3 { color: #2c3e50; }
        pre { background: #eee; padding: 10px; overflow-x: auto; }
        code { background: #eee; padding: 2px 4px; border-radius: 4px; }
        ul { margin: 0; padding-left: 20px; }
        li { margin-bottom: 5px; }
        a { color: #2980b9; text-decoration: none; }
        a:hover { text-decoration: underline; }
        .emoji { font-size: 1.2em; }
        .section { margin-bottom: 30px; }
    </style>
</head>
<body>

    <h1>🛰️ Lunar Lander using Deep Q-Learning (DQN)</h1>

    <div class="section">
        <h2>📘 Project Overview</h2>
        <p>
            This project implements a Deep Q-Learning (DQN) agent to solve the Lunar Lander environment from OpenAI Gym.
            The objective is to train an autonomous agent capable of safely landing a lunar module on a designated landing pad using reinforcement learning techniques.
        </p>
        <p>
            The agent learns optimal control strategies (thrust direction and magnitude) through trial and error, using a neural network to approximate Q-values and guide its decisions in continuous state space.
        </p>
    </div>

    <div class="section">
        <h2>🎯 Problem Definition</h2>
        <ul>
            <li><strong>Environment:</strong> LunarLander-v2 from <a href="https://gymnasium.farama.org/environments/box2d/lunar_lander/">gymnasium / gym</a></li>
            <li><strong>Goal:</strong> Land the spacecraft smoothly and precisely between the flags with minimum fuel usage and no crash.</li>
            <li><strong>Observation Space:</strong> 8 continuous state variables (position, velocity, angle, etc.)</li>
            <li><strong>Action Space:</strong> 4 discrete actions
                <ul>
                    <li>Do nothing</li>
                    <li>Fire left engine</li>
                    <li>Fire main engine</li>
                    <li>Fire right engine</li>
                </ul>
            </li>
            <li><strong>Reward Function:</strong>
                <ul>
                    <li>Positive reward for landing safely near the pad</li>
                    <li>Negative reward for crashing or going out of bounds</li>
                    <li>Small penalties for firing engines to encourage fuel efficiency</li>
                </ul>
            </li>
        </ul>
    </div>

    <div class="section">
        <h2>🧠 Reinforcement Learning Approach</h2>
        <p>The agent is trained using Deep Q-Learning, an off-policy value-based method that combines Q-Learning with deep neural networks.</p>
        <h3>Algorithm Highlights:</h3>
        <ul>
            <li><strong>Replay Buffer:</strong> Stores past experiences (state, action, reward, next_state, done) for sampling and training stability.</li>
            <li><strong>Target Network:</strong> A secondary network updated periodically to stabilize learning.</li>
            <li><strong>Epsilon-Greedy Policy:</strong> Balances exploration (random actions) and exploitation (best-known actions).</li>
            <li><strong>Experience Replay:</strong> Random sampling from memory to break correlations between consecutive experiences.</li>
        </ul>

        <h3>Q-Network:</h3>
        <ul>
            <li>Input Layer: 8 neurons (for state space)</li>
            <li>Hidden Layers: 2–3 fully connected layers (typically 64 or 128 units each, ReLU activation)</li>
            <li>Output Layer: 4 neurons (for each action’s Q-value)</li>
        </ul>
    </div>

    <div class="section">
        <h2>🧩 Project Structure</h2>
        <pre>
├── C3_W3_A1_Assignment.ipynb   # Main Jupyter notebook
├── README.md                   # Project documentation
├── models/                     # (Optional) Saved models and weights
├── results/                    # (Optional) Plots and training logs
└── requirements.txt            # (Optional) Dependencies list
        </pre>
    </div>

    <div class="section">
        <h2>⚙️ Setup Instructions</h2>
        <ol>
            <li>Clone the repository:
                <pre>git clone https://github.com/yourusername/lunar-lander-dqn.git
cd lunar-lander-dqn</pre>
            </li>
            <li>Create and activate a virtual environment:
                <pre>python -m venv venv
source venv/bin/activate     # For Linux/Mac
venv\Scripts\activate        # For Windows</pre>
            </li>
            <li>Install dependencies:
                <pre>pip install -r requirements.txt</pre>
                <p>If <code>requirements.txt</code> is not included, install manually:</p>
                <pre>pip install gymnasium box2d-py numpy torch matplotlib tqdm</pre>
            </li>
            <li>Run the notebook:
                <p>Launch Jupyter and open the provided notebook:</p>
                <pre>jupyter notebook Lunar Lander DQN.ipynb</pre>
            </li>
        </ol>
    </div>

    <div class="section">
        <h2>📊 Training and Evaluation</h2>
        <p>
            The notebook trains the DQN agent for a specified number of episodes (e.g., 500–1000). During training, it logs:
        </p>
        <ul>
            <li>Episode reward</li>
            <li>Epsilon (exploration rate)</li>
            <li>Loss values</li>
        </ul>
        <p>A reward plot is generated to visualize performance over time. The agent is tested post-training to demonstrate stable landings.</p>
    </div>

    <div class="section">
        <h2>📈 Results</h2>
        <p>
            The trained DQN agent successfully learns to land the spacecraft consistently within a target zone.
            Reward curves show steady improvement over episodes, converging once the agent masters the task.
            Optional: Models can be saved and reloaded for future evaluation.
        </p>
    </div>

    <div class="section">
        <h2>🧩 Key Concepts Demonstrated</h2>
        <ul>
            <li>Reinforcement learning fundamentals</li>
            <li>Deep Q-Learning algorithm</li>
            <li>Experience replay and target networks</li>
            <li>Exploration vs exploitation trade-off</li>
            <li>Neural network Q-function approximation</li>
            <li>Training stability and convergence analysis</li>
        </ul>
    </div>

    <div class="section">
        <h2>🔮 Possible Extensions</h2>
        <ul>
            <li>Implement Double DQN for better stability</li>
            <li>Add Dueling Networks for faster learning</li>
            <li>Try Prioritized Experience Replay (PER)</li>
            <li>Extend to Continuous Control (LunarLanderContinuous-v2) using DDPG or TD3</li>
        </ul>
    </div>

    <div class="section">
        <h2>🧑‍💻 Author</h2>
        <p>
            Hitesh Dokku<br>
            Machine Learning Enthusiast | Reinforcement Learning Researcher<br>
            📧 <a href="mailto:hitesh.dokku@gmail.com">hitesh.dokku@gmail.com</a>
        </p>
    </div>

</body>
</html>
