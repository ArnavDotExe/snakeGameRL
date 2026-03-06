# Snake Game RL (DQN)

A reinforcement learning project where a Deep Q-Network (DQN) learns to play Snake using PyTorch and Pygame.

![Snake RL Demo](image.png)

## Features

- Custom Snake environment in `pygame`
- DQN agent with experience replay
- Live score plotting during training
- Save best model weights to `model.pth`
- Save full training checkpoint to `checkpoint.pth`
- Resume training from checkpoint or warm-start from weights
- Greedy play mode for inference

## Project Structure

- `agent.py`: training loop, replay memory, checkpoint logic, CLI
- `game.py`: snake game environment and reward dynamics
- `model.py`: neural network and Q-learning trainer
- `helper.py`: live matplotlib plotting
- `image.png`: project/demo image used in this README

## Setup

1. Create and activate a virtual environment (Windows PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies from `requirements.txt`:

```powershell
pip install -r requirements.txt
```

Optional (minimum direct install):

```powershell
pip install numpy matplotlib pygame torch ipython
```

## Usage

### 1) Train from scratch

```powershell
python agent.py
```

### 2) Resume training from full checkpoint

```powershell
python agent.py --resume --checkpoint-path checkpoint.pth
```

### 3) Warm-start training from weights only

```powershell
python agent.py --resume --checkpoint-path model.pth
```

### 4) Play using a saved model

```powershell
python agent.py --play --model-path model.pth
```

## Notes

- `model.pth` stores model weights (best-score model).
- `checkpoint.pth` stores model + optimizer + counters for proper resume.
- Close the game window to stop training/play.

## Requirements

- Python 3.10+
- Windows/macOS/Linux
