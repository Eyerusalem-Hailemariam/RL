# Reinforcement Learning Projects

Three RL implementations: Q-Learning on CliffWalking and DQN variants for Atari Breakout.

---

## Projects

### 1. Q-Learning on CliffWalking (`Untitled17.ipynb`)
- **Algorithm**: Tabular Q-Learning
- **Environment**: CliffWalking-v1
- **Training**: 100K episodes (~3 min)
- **Result**: Optimal policy, mean reward -13.00

### 2. Vanilla DQN for Breakout (`Untitled4.ipynb`)
- **Algorithm**: DQN (Mnih et al., 2015)
- **Environment**: ALE/Breakout-v5
- **Training**: 750K steps (30-45 min on GPU)
- **Architecture**: 3 Conv + 2 FC layers

### 3. Double DQN for Breakout (`Untitled5.ipynb`)
- **Algorithm**: Double DQN (reduces overestimation)
- **Environment**: ALE/Breakout-v5
- **Training**: 750K steps (30-45 min on GPU)
- **Improvement**: Better stability vs Vanilla DQN

---

## Installation

```bash
# For Q-Learning
pip install gymnasium numpy matplotlib pyvirtualdisplay tqdm

# For DQN projects
pip install gymnasium ale-py opencv-python-headless torch \
            numpy matplotlib pyvirtualdisplay imageio huggingface-hub

# System dependencies (Linux)
sudo apt-get install -y xvfb ffmpeg
```

---

## Usage

Open any notebook and run all cells. Each notebook includes:
1. Dependency installation
2. Training loop
3. Evaluation & visualization
4. (Optional) HuggingFace Hub upload

---

## Results

| Project | Performance | Training Time |
|---------|-------------|---------------|
| Q-Learning | -13.00 (optimal) | ~3 min |
| Vanilla DQN | Good | 30-45 min (GPU) |
| Double DQN | Better | 30-45 min (GPU) |

---

## Key Techniques

**Q-Learning**: Epsilon-greedy, Q-table updates

**DQN**: Experience replay, target networks, frame stacking, CNN architecture

**Double DQN**: Decoupled action selection/evaluation (less overestimation)

---# RL
# RL
