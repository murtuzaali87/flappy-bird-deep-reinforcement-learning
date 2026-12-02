# Flappy Bird AI using DQN

I built this project to learn and implement Deep Q-Networks (DQN) in Reinforcement Learning.

The idea is to train an agent to play Flappy Bird by interacting with the game and learning from rewards.

I used PyTorch to build the neural network and Gymnasium to create the Flappy Bird environment.

### What I implemented

- Deep Q-Network (DQN)
- Experience Replay
- Target Network
- Epsilon-Greedy Exploration
- Model Training and Saving

### Project Structure

- `agent.py` – Main training and testing logic
- `dqn.py` – Neural network model
- `experience_replay.py` – Stores and samples past experiences
- `game_flappy_bird.py` – Flappy Bird environment
- `parameters.yaml` – Hyperparameters used for training

### Technologies Used

- Python
- PyTorch
- Gymnasium
- Flappy Bird Gymnasium

### What I learned

While working on this project, I got practical experience with DQN and how different components like Experience Replay and Target Networks work together during training.

The model has been trained, and I'm exploring how these concepts work in an actual game environment.
