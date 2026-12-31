
# Reinforcement Learning Based Tic-Tac-Toe

## Project Overview

This project implements Tic-Tac-Toe using Python and
Reinforcement Learning (Q-Learning).

Two versions of the game are implemented:

- 4x4 Tic-Tac-Toe
- 6x6 Tic-Tac-Toe

The AI agent learns game strategies through repeated
training episodes and improves its decision-making
using rewards and penalties.

## Technologies Used

- Python
- Reinforcement Learning
- Q-Learning
- Pickle

## Features

- 4x4 Tic-Tac-Toe
- 6x6 Tic-Tac-Toe
- AI training through repeated episodes
- Q-table based decision making
- Human vs AI gameplay
- Saving and loading trained models
- Reward-based learning

## Reward System

| Game Result | Reward |
|-------------|--------|
| Win | +100 |
| Draw | +10 |
| Loss | -100 |
| Normal move | -1 |

The reward system encourages the AI to win using
fewer moves.

## Project Structure

RL-Tic-Tac-Toe/

- tic_tac_toe_4x4.py
- tic_tac_toe_6x6.py
- README.md

## Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd RL-Tic-Tac-Toe
```

No external Python packages are required.

## How to Run

### Run 4x4 Tic-Tac-Toe

```bash
python tic_tac_toe_4x4.py
```

### Run 6x6 Tic-Tac-Toe

```bash
python tic_tac_toe_6x6.py
```

The AI trains automatically if no saved model exists.

## Learning Approach

The AI uses a Q-table to store state-action values.

During training, it explores different moves and
updates its action values based on the final reward.

The goal is to learn strategies that lead to winning
games with fewer moves.

## Future Improvements

- Implement Deep Q-Learning (DQN)
- Improve training efficiency
- Add a graphical user interface
- Implement more advanced winning strategies
- Compare AI performance on different board sizes

## Author

Your Name
