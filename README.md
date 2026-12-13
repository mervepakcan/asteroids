# 🚀 Asteroids — Python Arcade Game

A classic Asteroids-inspired arcade game built with **Python and Pygame** as part of the [Boot.dev](https://www.boot.dev/) learning path.

This project was developed to practice object-oriented programming, game loops, vector mathematics, collision detection, and real-time game mechanics.

## 🎮 Features

- **Spaceship controls** — Rotate and move your spaceship around the screen.
- **Shooting system** — Fire projectiles in the direction your spaceship is facing.
- **Shooting cooldown** — Fire one shot every 0.3 seconds.
- **Asteroid spawning** — Asteroids appear from the edges of the screen and move across the game.
- **Collision detection** — Collisions are detected between the player, bullets, and asteroids.
- **Asteroid splitting** — Large asteroids split into two medium asteroids, medium asteroids split into two small asteroids, and small asteroids disappear when destroyed.
- **Increasing difficulty** — Smaller asteroids move faster and split in different directions.
- **Game over system** — The game ends when the spaceship collides with an asteroid.

## 🕹️ Controls

| Key | Action |
|---|---|
| `W` | Move forward |
| `S` | Move backward |
| `A` | Rotate left |
| `D` | Rotate right |
| `SPACE` | Shoot |

## 🛠️ Technologies

- **Python 3.13**
- **Pygame 2.6.1**
- **uv** — Python dependency and project management
- **Git & GitHub** — Version control

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/mervepakcan/asteroids.git
cd asteroids
```

### 2. Install dependencies and run the game

Make sure Python 3.13 and [uv](https://docs.astral.sh/uv/) are installed.

```bash
uv sync
uv run main.py
```

A game window will open. Use the keyboard controls to move, dodge asteroids, and shoot!

## 📁 Project Structure

```text
asteroids/
├── main.py           # Main game loop and collision handling
├── player.py         # Spaceship movement, rotation, and shooting
├── asteroid.py       # Asteroid behavior and splitting
├── asteroidfield.py  # Asteroid spawning
├── shot.py           # Bullet movement and rendering
├── circleshape.py    # Shared sprite base class
├── constants.py      # Game configuration
├── logger.py         # Game state and event logging
├── pyproject.toml    # Project dependencies
└── README.md         # Project documentation
```

## What I Learned

Building this project helped me strengthen my understanding of:

- **Object-oriented programming (OOP)** — Working with classes, objects, inheritance, and methods.
- **Game loops** — Updating and drawing game objects continuously.
- **Vector mathematics** — Using `pygame.Vector2` for positioning, direction, velocity, and rotation.
- **Collision detection** — Identifying when game objects overlap.
- **Time-based movement** — Using delta time (`dt`) for frame-independent movement.
- **Game state management** — Organizing objects with Pygame sprite groups.

## 📚 Acknowledgments

Built as a hands-on learning project through the [Boot.dev](https://www.boot.dev/) Backend Developer Career Path.

