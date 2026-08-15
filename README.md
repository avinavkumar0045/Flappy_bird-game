# Flappy Bird Reinforcement Learning Agent

A small reinforcement learning project that trains a Deep Q-Network (DQN) agent to play Flappy Bird using `gymnasium`, `flappy-bird-gymnasium`, and PyTorch.

This project is built as a learning-focused implementation of core reinforcement learning ideas: environment interaction, epsilon-greedy exploration, experience replay, target network updates, and Q-value optimization.

![Flappy Bird RL Agent](image.png)

## Project Overview

The agent learns by repeatedly playing the Flappy Bird environment. During training, it stores experiences in replay memory and samples mini-batches to improve a neural network policy. The best model checkpoint is saved inside the `runs/` directory.

## Features

- Deep Q-Network implementation using PyTorch
- Flappy Bird environment through Gymnasium
- Epsilon-greedy action selection
- Experience replay buffer
- Target network synchronization
- Configurable hyperparameters using `parameters.yaml`
- Training and testing modes from the command line

## Project Structure

```text
.
|-- agent.py                # Main training/testing script
|-- dqn.py                  # Neural network model for Q-value prediction
|-- experience_replay.py    # Replay memory implementation
|-- game_flappy_bird.py     # Manual Flappy Bird environment test
|-- image.png               # Project preview image
|-- parameters.yaml         # Hyperparameters for the agent
|-- requirements.txt        # Python dependencies
`-- runs/                   # Saved model checkpoints and logs
```

## Requirements

- Python 3.11 or 3.12 recommended
- pip
- macOS, Linux, or Windows

PyTorch may not support the newest Python versions immediately, so using Python 3.11 or 3.12 is recommended.

## Setup

Clone the repository:

```bash
git clone <your-repository-url>
cd <repository-folder>
```

Create and activate a virtual environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## How To Train

Run the training command:

```bash
python agent.py flappybirdv0 --train
```

If you do not activate the virtual environment, run it directly with:

```bash
.venv/bin/python agent.py flappybirdv0 --train
```

For meaningful results, let the model train for a large number of episodes. A good starting range is around `13,000` episodes, and longer experiments can run up to `1,000,000` episodes depending on your system and how much training time you want to give it.

Training is manually stopped in this project. The loop runs continuously, so when you want to end training, press `Ctrl+C` in the terminal. The script prints the episode number, reward, average reward, epsilon value, replay memory size, and average loss during training.

## How To Test The Trained Agent

After training, run:

```bash
python agent.py flappybirdv0
```

This loads the saved model from:

```text
runs/flappybirdv0.pt
```

and opens the Flappy Bird environment in render mode.

## Hyperparameters

Training settings are stored in `parameters.yaml`.

Example:

```yaml
flappybirdv0:
  epsilon_init: 1
  epsilon_min: 0.05
  epsilon_decay: 0.9995
  replay_memory_size: 100000
  mini_batch_size: 64
  replay_start_size: 1000
  network_sync_rate: 1000
  alpha: 0.001
  gamma: 0.99
  reward_threshold: 1000
```

You can adjust these values to experiment with learning speed, exploration, memory size, and model updates.

## Notes

- If you see `ModuleNotFoundError: No module named 'gymnasium'`, make sure your virtual environment is activated.
- The saved model and logs are written to the `runs/` folder.
- Reinforcement learning training can take many episodes before performance improves.
- This is a compact educational project, not a production-grade RL framework.

## Tech Stack

- Python
- PyTorch
- Gymnasium
- flappy-bird-gymnasium
- PyYAML

## Author

Created as a small reinforcement learning project to explore DQN-based game playing with Flappy Bird.
